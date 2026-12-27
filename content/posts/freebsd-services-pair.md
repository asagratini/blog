+++
title = 'A FreeBSD services pair: CARP, ZFS replication instead of HAST, and netgraph'
date = 2027-01-17T12:00:00+01:00
draft = false
tags = ['freebsd', 'carp', 'zfs', 'netgraph', 'high-availability']
summary = 'Replacing a Debian keepalived and DRBD pair with FreeBSD: why the services replicate with ZFS every five minutes instead of synchronously, how failover takes about a second, and the traps along the way.'
ShowToc = true
+++

Next to my two FreeBSD routers there's a second pair of machines, `antares`
and `hadar`, that runs the services: PostgreSQL, HashiCorp Vault,
Vaultwarden, and the receivers that deploy my Ansible repository. Until
December, they ran Debian, with keepalived for the virtual IPs and DRBD for
a replicated volume, a setup I described in [From Heartbeat to
keepalived](/posts/heartbeat-to-keepalived/).

Everything on them was by then available as a FreeBSD package, so I
reinstalled both with FreeBSD 15.2. While I was at it, PostgreSQL moved over
from the routers, where it had lived on HAST, so the routers now only route,
and keep the NAS.

This post is about the design that came out of it, which deliberately
differs from the routers' in one important way, and the handful of things
that bit me.

## The same CARP, different storage

Failover works like on the routers. Both hosts share one CARP address on the
servers' network, and when CARP changes state, `devd` runs a script called
`carpcontrol`: on MASTER it starts the services, on BACKUP it stops them, in
reverse order.

```sh
startservices="postgresql vault vaultwarden"
stopservices="vaultwarden vault postgresql"
```

Both hosts have the same `advskew`, so neither is preferred: whichever is
MASTER stays MASTER until it fails. That's the lesson from the routers,
where automatic failback once [threw away
data](/posts/hast-carp-boot-races/#never-fail-back-onto-stale-data).

The storage is where the two pairs part ways.

### Why not HAST?

On the routers, HAST replicates a block device synchronously: a write
returns only once both sides have it, so a failover loses nothing. The price
is everything around it: a dedicated disk, UFS on top, and a careful
choreography at boot and shutdown so that only one side is ever primary,
which took several rounds of reboot testing to get right.

For these services, I chose to trade a small window of data for a much
simpler design. Each service keeps its data in its own **ZFS dataset**, and
every five minutes a small wrapper around **syncoid** sends a fresh snapshot
of each dataset from the MASTER to the BACKUP:

```
1-56/5 * * * * root /usr/bin/lockf -t 0 /var/run/zfsrepl.lock /opt/golang/bin/zfsrepl
```

`lockf -t 0` makes sure a slow run is never overlapped by the next one; it
simply skips. The datasets are small (PostgreSQL's has a 10 GB quota), so an
incremental send takes seconds.

The trade-off is explicit: an unplanned failover can lose up to five minutes
of writes. For a home network's password manager, secrets store and
monitoring database, that's a fair price for not needing HAST's
choreography. If it weren't, HAST would still be there.

### Seeding the replicas

The first full send was the only one that needed a hand. The BACKUP already
had the dataset, created and mounted by the playbook, and the automation
couldn't unmount it on its own, so I did that once, by hand. Since then,
syncoid receives with `--recvoptions=u`, so the replica is never mounted on
the BACKUP at all. Nothing there should be using it anyway.

## About a second to fail over

In the failover test, PostgreSQL, Vault and Vaultwarden were running on the
other host about a second after the handover. There's nothing to mount and
nothing to promote: the data is already local, and the services just start.

One detail in `carpcontrol` was worth getting right: it uses `onestart`, not
`onerestart`, for PostgreSQL. The services are disabled in `rc.conf`, since
only `carpcontrol` may start them, which is why the `one` prefix is needed
at all. But `onerestart` failed on the new hosts: the restart path of the
`postgresql` rc script expects a `postmaster.opts` file, which the server
only writes once it has run from that data directory, and the new one never
had.

## A CARP address exists on both hosts

A small FreeBSD detail turned out to be handy. A CARP address is configured
on the interface of **both** hosts, MASTER and BACKUP; the BACKUP simply
doesn't answer for it. So a daemon can bind to the virtual IP on both hosts,
and starts fine on either:

```sh
memcached_flags="-l ::1 -l 127.0.0.1 -l 10.0.1.11"
```

memcached runs on both hosts all the time, and clients reach whichever one
is MASTER. No start or stop in the failover script, no special case.

## Networking: netgraph, for now

Each host has four Intel i226 ports and works as a small switch too, with a
native VLAN and several tagged ones on every port, exactly like the box
described in [A FreeBSD switch with VLANs](/posts/freebsd-switch-vlans/). On
FreeBSD 15, the natural way to build that is a single `vlanfilter` bridge
with the host's address on a VLAN interface on top.

It didn't work here. The host's own address answered, but the CARP address
on the same VLAN interface never did: ARP resolved, and then unicast traffic
was flooded by the bridge instead of being delivered. It's [bug
296106](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=296106). As the
analysis in the report explains, when `if_bridge` decides whether a frame is
addressed to the host, it only checks CARP addresses on the bridge itself,
not on its VLAN interfaces. A patch is under review, and it fixed the
problem on these hosts in my tests.

Until it ships, both hosts use the netgraph version of my switch script,
which builds the same switch from `ng_vlan` and `ng_bridge`, with each host
address on an `ng_eiface`, where CARP works normally:

```sh
netgraph_enable="YES"
netgraph_ifaces="igc0 igc1 igc2 igc3"
netgraph_nativevlan="200"
netgraph_taggedvlan="1 2 3 6 201 202 203"
netgraph_vlanifs="unifi:1:10.0.1.5/26 ansible:1:"
netgraph_carp="unifi:11:10.0.1.11/32"
```

An entry with no address, like `ansible:1:`, creates an interface for a jail
instead of the host. That's the next trap.

## A VNET jail that couldn't restart

Each host runs the deployment receiver in a **VNET jail**, with its own
network stack and the `ansible` interface from the line above handed to it.
Starting it worked. Restarting it didn't:

```
jail: ansible: interface ansible does not exist
```

When a VNET jail stops, its network stack doesn't disappear at once: it
lingers for a while as a dying jail, still holding the interfaces that were
moved into it. The new jail asked for `ansible`, and the host didn't have it
back yet. The fix is to take the interface back explicitly before the jail
goes away:

```
exec.prestop = "/sbin/ifconfig ansible -vnet ${name}";
```

## Moving PostgreSQL off the routers

The database move was the part I had planned most and worried about least,
and it took about an hour: stop the clients, `pg_dumpall` on the routers,
restore on the new MASTER, check, point the clients at the new address. The
dump was 171 MB, so the restore was quick.

A few things changed on the way:

- **One password per role.** Each client now has its own role and password,
  stored in Vault and rendered into the host's secrets file, so one leaked
  script doesn't open every database.
- **A short `pg_hba.conf`:** password authentication with `scram-sha-256`
  from the servers' network only, and trust for connections from the host
  itself.
- **Clients use a name**, which resolves to the CARP address, so a future
  move is a DNS change.

## Takeaways

- **Pick the replication for the data, not for symmetry.** Synchronous HAST
  is right where losing a write is unacceptable; asynchronous ZFS
  replication is simpler everywhere else. Write the trade-off down.
- **Equal `advskew` and no automatic failback.** The node that's MASTER
  stays MASTER.
- **Keep replicas unmounted** (`--recvoptions=u`) on the side that only
  receives.
- **Start services with `onestart`** from failover scripts; `onerestart`
  assumes a previous run.
- **Bind to the CARP address on both nodes.** It exists everywhere; only the
  MASTER answers.
- **VNET jails need their interfaces back** before they stop, or the next
  start fails.
- **When something that should work doesn't, look for the bug report.** Bug
  296106 already had a reproduction and an analysis; adding a test on real
  hardware helped get a patch.

## References

- [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp)
- [syncoid (sanoid project)](https://github.com/jimsalterjrs/sanoid)
- [jail.conf(5)](https://man.freebsd.org/cgi/man.cgi?query=jail.conf)
- [Bug 296106: CARP IP not responding on top of
  bridge](https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=296106)
