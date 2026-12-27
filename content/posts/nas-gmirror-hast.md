+++
title = 'Moving a NAS onto HAST: gmirror underneath, CARP on top'
date = 2027-01-24T12:00:00+01:00
draft = false
tags = ['freebsd', 'hast', 'gmirror', 'nfs', 'high-availability']
summary = 'My NAS lived on one router and went down with it. Now it follows whichever router is CARP MASTER, and NFS clients stay mounted across a failover. Why HAST and NFSv3, how the migration kept a way back, and what a weekend of copying and syncing taught me about my disks.'
ShowToc = true
+++

My two FreeBSD routers, `rigel` and `altair`, already share their network
duties as a CARP pair, with HAST replicating a disk between them (the story
of getting that right is in [When CARP, HAST and Spanning Tree meet at
boot](/posts/hast-carp-boot-races/)). The NAS, though, wasn't part of it. It
lived on a ZFS mirror in `rigel`, served NFS, Samba, DLNA and Transmission
from there, and went down whenever `rigel` did. `altair` only had a nightly
`rsync` copy on its own pool.

This post is about moving the NAS onto the pair, so it's served by whichever
router is MASTER, and about the migration itself, done over two evenings
with the old data kept intact until the very end.

## What it had to do

One requirement shaped everything: **NFS clients must stay mounted across a
failover.** Several machines mount the NAS, and a failover that leaves each
of them with stale file handles is barely better than an outage.

### Why HAST, and not ZFS replication

The obvious idea was to keep ZFS and replicate the pool from the MASTER to
the BACKUP with `zfs send`, as my [services
pair](/posts/freebsd-services-pair/) does. For NFS, that breaks the
requirement. An NFS file handle identifies the file system it belongs to,
and a received copy is a different file system, even with identical
contents. After a failover, every client's handles point at a file system
the new server doesn't have.

HAST replicates **blocks**. Both routers hold the very same UFS file system,
so a handle issued by one is valid on the other.

### Why NFSv3

NFSv4 servers keep state about their clients: opens, locks, delegations. On
FreeBSD, a server recovers that state with a grace period after it reboots,
using a stable-storage file, `/var/db/nfs-stablerestart`, that lives on the
server's own disk. A failover isn't a reboot of the same server, and the
other router's file knows nothing about these clients.

NFSv3 has no such state for file access, so the clients carry on against
whichever router answers. The server side is a matter of not enabling NFSv4:
with `nfsv4_server_enable="NO"`, FreeBSD's `mountd` startup script limits
the server to version 3.

## The layout

Each router has two identical 4 TB disks for the NAS. Stacked from the
bottom:

```
UFS (SU+J)            /srv/nas, mounted by carpcontrol on the MASTER only
  /dev/hast/nas       HAST resource "nas", replicated to the other router
    /dev/mirror/nas   gmirror of the two local disks
```

Every router now has two local copies plus the other router's: a dead disk
means a degraded mirror and an email, not a failover, and the rebuild runs
locally instead of over the sync link.

HAST needs both sides' providers to be the same size, which with identical
disks came for free. That's true of any two standard "4 TB" drives, by the
way: drive makers size them with the IDEMA LBA formula, so every one of them
has exactly 7,814,037,168 sectors. The trap is enterprise sizes like 3.84
TB, which are about 160 GB smaller.

## Following the MASTER

`carpcontrol`, the script `devd` runs on every CARP transition, already
switched the existing HAST resource and its services. The NAS needed two new
lists:

```sh
hastresources="nas shared"
hastservices="mountd nfsd samba_server minidlna transmission"
```

On MASTER, it makes each resource primary, mounts it, and starts the
services in `hastservices` only once the mount has succeeded. On BACKUP, it
stops them first, then unmounts and switches the resource to secondary. The
services are disabled in `rc.conf`, so nothing else starts them, except for
`rpcbind`, which NFSv3 needs on both routers at all times.

Clients find the NAS by name, and `nas` now resolves to the router's CARP
address on each network, so nothing on the clients changes when the MASTER
does.

### The configuration management trap

One thing that wasn't obvious: my Ansible handlers restarted these services
with `state: restarted`. Ansible's FreeBSD backend turns that into `service
<name> onerestart`, which ignores `_enable="NO"` and **starts** a service
that wasn't running. On the BACKUP, any change to `smb4.conf` or
Transmission's settings would have started that service on a router without
the NAS mounted. The handlers now restart a service only if it's already
running:

```yaml
- name: Restart transmission
  ansible.builtin.shell: if service transmission onestatus > /dev/null; then service transmission onerestart; fi
  changed_when: true
```

## The migration

The plan was to never be without a copy of the data:

1. On each router, **detach one disk** from the old ZFS mirror. The pool
   keeps running on the other disk, untouched.
2. Build the gmirror and the HAST resource on the freed disks. `altair`
   stays in HAST's `init` role, so `rigel` writes only locally.
3. **Copy** the data with `rsync` from the old pool to the new file system,
   at local disk speed.
4. Start the NAS services on the new storage, remount the clients, and only
   then make `altair` secondary and let HAST synchronize.
5. Once HAST is in sync, destroy the old pools and add their disks to the
   mirrors.

Until step 5, going back was a few minutes' work: stop the services, mount
the old pool again, start them. Step 5 was the only irreversible one.

### Name disks by what they are

The plan's table said which disk was which, worked out from device names.
The pools, it turned out, referenced their disks through `diskid` labels,
and the disk I detached from each mirror wasn't the one the table assumed.
The copy didn't care, but the last step would have: it would have cleared
the labels on the **new** mirror's disk instead of the old pool's.

`gstat` gave it away (the disk being written wasn't the one the plan
expected), and `geom disk list` mapped serial numbers to devices. The
destructive commands then named disks by serial, so they couldn't hit the
wrong one:

```sh
zpool destroy nas
zpool labelclear -f /dev/diskid/DISK-<serial>
gmirror insert nas /dev/diskid/DISK-<serial>
```

### The clients, while the NAS was down

Stopping `nfsd` doesn't fail the clients: their mounts are **hard**, so I/O
blocks until the server returns. That's what you want for a short outage,
and not for several hours, because every cron job that touches the mount
hangs and the next one piles up behind it.

So the clients unmounted for the duration. With the server unreachable,
plain `umount -f` hung too; FreeBSD's `umount -N` exists exactly for this,
skipping the path lookup that blocks. On Linux, `umount -l` does the same
job.

One client remounts the NAS from a cron job when it finds no NFS mount.
`mount_nfs` retries forever by default, so each run left one more mount
attempt waiting, all of which would have succeeded at once when the server
came back. Killing them before starting the services avoided a stack of
identical mounts.

## What the disks had to say

The copy of about 1.4 TB took a little over seven hours, from late afternoon
to around midnight. Small files were part of it, but `gstat` showed the real
limit: the new disk at almost 100% busy while writing only around 35 MB/s,
at about 14 ms per write. Most likely its fast write cache was full, and the
disk simply couldn't write faster.

HAST's synchronization behaved in a few ways that are by design, and worth
knowing before you sit and watch one:

- **It synchronized 1.5 TB, not 4 TB.** hastd tracks which extents are
  dirty, and the copy had written about 1.5 TB of them, so that's what had
  to go across. `Synchronization started. 1.5TB to go.` in the log said so
  up front.
- **`dirty` counts down on the primary only.** `hastctl list` on the
  secondary shows 0 throughout; the primary's figure is the amount left to
  send, so two samples a few minutes apart give the rate and the time left.
- **`status: complete` doesn't mean synchronized.** It means both nodes are
  connected. The sync is finished when the primary's `dirty` reaches 0.

It ran at 37 to 45 MB/s and finished in the early evening, after about
twelve hours.

The last step, rebuilding the mirrors with the old pools' disks, showed
the difference between the two routers' drives. The kernel log has both
ends of it:

```
GEOM_MIRROR: Device nas: rebuilding provider nda1.
GEOM_MIRROR: Device nas: rebuilding provider nda1 finished.
```

On `rigel`, a full 4 TB onto an NVMe drive took 5 hours 20 minutes, about
205 MB/s. On `altair`, the same rebuild onto a SATA SSD took about 22
hours, between roughly 15 and 50 MB/s. SMART was clean there, with no
errors or retries in the kernel log: the drive is simply slow at long
writes once its cache is full.

I had first blamed the missing **TRIM**: `zpool destroy` and `labelclear`
don't trim, so the drive's firmware still considers every block of the old
pool in use. But `rigel`'s disk was in exactly the same state and rebuilt
four times faster, so that's at most a small part of it. TRIMming a disk
before it starts a new job is still good practice; it just isn't what made
this one slow.

## Watching it

A degraded mirror has to reach me without my looking. FreeBSD's periodic
system already has a check for it, `daily_status_gmirror_enable`, and the
daily report now goes to root's mail with only warnings in it, so a mail
means something:

```sh
daily_output="root"
daily_show_success="NO"
daily_show_info="NO"
daily_status_gmirror_enable="YES"
```

My own monitoring checks the NAS file system's usage on whichever router is
MASTER, and node_exporter reports it for the dashboards from the same place.

## The failover test

With both mirrors complete and HAST in sync, I started a 5 GB `dd` onto
the NAS from an NFS client and demoted `rigel` while it ran:

```sh
sysctl net.inet.carp.demotion=240
```

The `dd` paused for two or three seconds and carried on to the end, with no
errors and no remount. `altair`'s `carp.log` shows the whole handover:

```
15:48:04 Switching to MASTER provider for Carp
15:48:04 Switching to primary provider for nas shared.
15:48:28 Role for HAST resources nas shared switched to primary.
15:48:28 Mounting disks.
15:48:28 Starting mountd
15:48:28 Starting nfsd
15:48:28 Starting samba_server
15:48:29 Starting minidlna
15:48:29 Starting transmission
15:48:29 Starting mpd5
15:48:29 altair successfully moved to Carp MASTER
```

From CARP's transition to the last service, it took 25 seconds, and 24 of
them went into switching the two HAST resources to primary. Mounting and
starting everything took about a second. The client saw much less than 25
seconds of it, most likely because its own write cache absorbed the gap:
with a hard mount, it simply waited for the server to come back, which is
exactly the point.

<!-- TODO: confirm that \\nas and DLNA answered from altair after the handover -->

The 24 seconds in HAST's role switch are the one part worth a closer look
later.

## Takeaways

- **For NFS, replicate blocks, not files.** File handles survive a failover
  only if both servers have the same file system.
- **NFSv3 for failover between two servers.** NFSv4's recovery assumes the
  same server comes back.
- **gmirror under HAST** turns a disk failure into a local rebuild, not a
  failover.
- **Keep the old copy until the new one has been tested,** and make the
  destructive step the last one.
- **Name disks by serial** in anything destructive.
- **`onerestart` starts stopped services.** Configuration management
  handlers on a BACKUP need to check first.
- **Know what HAST's numbers mean:** `dirty` on the primary, `complete` for
  the connection.
- **Know your drives' sustained write speed,** not their datasheet's: a
  full 4 TB rebuild took 5 hours on one router and 22 on the other.

## References

- [hast(8)](https://man.freebsd.org/cgi/man.cgi?query=hast) and
  [hast.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=hast.conf)
- [gmirror(8)](https://man.freebsd.org/cgi/man.cgi?query=gmirror)
- [umount(8)](https://man.freebsd.org/cgi/man.cgi?query=umount), for `-N`
- [mount_nfs(8)](https://man.freebsd.org/cgi/man.cgi?query=mount_nfs), for
  `retrycnt`
- [trim(8)](https://man.freebsd.org/cgi/man.cgi?query=trim)
