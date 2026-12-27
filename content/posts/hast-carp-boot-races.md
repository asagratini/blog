+++
title = 'When CARP, HAST and Spanning Tree meet at boot'
date = 2026-12-05T12:00:00+01:00
draft = false
tags = ['freebsd', 'carp', 'hast', 'networking', 'high-availability']
summary = 'How a 30-second spanning-tree delay made both of my FreeBSD routers MASTER, and the hastd bug I found along the way.'
ShowToc = true
+++

*Updated on December 5, 2026: the first version of this post ended with `carpsync`, an rc script that waited for CARP to settle at boot. It's gone. More reboot testing turned up three real problems in the boot and shutdown sequence, one of which quietly threw away data on every failback. The section on [shutdown and boot](#shutdown-and-boot-revisited) is new, and so are the takeaways.*

*Updated again on December 9, 2026: automatic failback is gone too, and a switch reboot showed that a short link outage must not be treated as a failover. Both are covered in the same section.*

*Updated on December 27, 2026: PostgreSQL no longer runs on the routers. It moved to a separate pair of FreeBSD servers, which replicate with ZFS instead of HAST ([more on that here](/posts/freebsd-services-pair/)). The routers' HAST now carries the NAS, on a resource of its own over a gmirror ([here](/posts/nas-gmirror-hast/)), and `shared` will be retired. The boot and shutdown lessons below are unchanged; the PostgreSQL logs they quote are from when it still lived on the routers.*

My home network runs on two FreeBSD routers, `altair` and `rigel`, set up as a highly available pair. It's more than a home network strictly needs, but it doubles as a lab, and it has taught me more about failure modes than any textbook. This post is about some of them: a race at boot time between CARP, HAST and the switches' spanning tree, what happens around a reboot once that race is fixed, and a FreeBSD bug I ran into while chasing it all.

## The setup

The two routers share their duties with two FreeBSD building blocks:

- **CARP** (Common Address Redundancy Protocol) gives each network a virtual IP address. One router is MASTER and holds it; the other is BACKUP, ready to take over if the master stops sending advertisements.
- **HAST** (Highly Available Storage) replicates a block device between the two routers over a dedicated link. One side is primary, where the filesystem is mounted and services such as PostgreSQL run; the other is secondary, receiving every write.

The rule that holds it together: the CARP master must also be the HAST primary, and there must only ever be one of each. A script called `carpcontrol`, triggered by `devd` when CARP changes state, switches HAST's role and starts or stops the services that live on it, much like the failover example in the FreeBSD Handbook.

Each router connects to a UniFi USW-Aggregation switch with an LACP lagg of two 10G links, and the switches run Rapid Spanning Tree (RSTP), as most managed switches do by default.

## The symptom

Every so often, after rebooting one of the routers, I'd find both of them MASTER, both holding the virtual IPs, and, worse, both HAST nodes primary: a split brain, with two copies of the data diverging.

Rebooting a router is precisely the moment a highly available pair is meant to handle gracefully, so this was the opposite of what I'd built it for.

## What was actually happening

The culprit was spanning tree. When a switch port comes up, a classic STP or RSTP port that isn't configured as an edge port goes through the listening and learning states before it forwards traffic. With default timers, that's up to about 30 seconds: twice the 15-second forward delay.

During those 30 seconds:

1. The rebooting router's links are up, but the switch isn't forwarding its frames yet.
2. CARP starts, hears no advertisements from its peer, since they're being dropped by the switch, and concludes it's alone on the network.
3. It promotes itself to MASTER, and the `devd` script dutifully switches HAST to primary.
4. When the port finally starts forwarding, there are two masters and two primaries.

Nothing was wrong with CARP or HAST themselves: both did exactly what they were designed to do with the information they had. They just had the wrong information, for half a minute.

## The fix: edge ports

The ports facing the routers connect to hosts, not to other switches, so there's no loop for spanning tree to protect against there. Configuring them as edge ports (Cisco calls it PortFast) lets them forward immediately when the link comes up, while spanning tree keeps protecting the links between switches.

With that in place, CARP hears its peer from the first second after boot. Then the rebooting router comes up as BACKUP and HAST stays secondary, which is how it should be. Or so I thought: more on that below.

Disabling spanning tree on those ports would work too, but edge ports keep some protection in case someone ever plugs a switch where a router used to be.

## Shutdown and boot, revisited

The first version of this post ended with `carpsync`, an rc script that started HAST as secondary at boot, waited for CARP to stay unchanged for 15 seconds, and then ran `carpcontrol` once. On shutdown it switched to BACKUP. It was meant as insurance. In practice it was a second script driving `carpcontrol` at boot and shutdown, alongside `devd`, and the real problems were elsewhere. So I removed it and tested reboots without it, logs open on both routers. Three things came out of that.

### devd runs one action at a time

After a reboot, `carpcontrol MASTER` started about two minutes late, so late that I ran it by hand. CARP had changed state on time; the event was simply waiting in line. `devd` handles events one after another and waits for each action to finish. Ahead of the CARP event sat my IPv6 address hook, which waits for duplicate address detection and then retries a dynamic DNS update with `sleep 30` between attempts. The logs gave it away: every `carpcontrol` run started in the same second the previous hook finished.

The hook now runs in the background:

```
action "/opt/golang/bin/ipv6update $subsystem $address &";
```

It also returns straight away for IPv4 addresses, which it never needed:

```sh
case "$2" in *:*) ;; *) exit 0 ;; esac
```

Anything slow in `devd.conf` delays every event queued behind it, including your failover.

### Hand over before hastd stops

`carpsync`'s shutdown half did something useful: it handed the master role over before the router went away. Without it, `rc.shutdown` stopped `hastd` underneath a mounted primary, and the next boot started with `fsck`.

FreeBSD already has a hook in the right place, with no extra rc script needed. `/etc/rc.d/local` has `KEYWORD: shutdown`, sources `/etc/rc.shutdown.local`, and comes after `hastd` in `rcorder`, so at shutdown it runs *before* `hastd` is stopped:

```sh
#!/bin/sh
# Hand CARP and HAST over cleanly before rc.shutdown stops hastd
/sbin/sysctl net.inet.carp.demotion=240 > /dev/null
/usr/bin/lockf -k /var/run/carpcontrol.lock /usr/local/sbin/carpcontrol BACKUP force
```

Demoting CARP makes the peer preempt. Then the same `BACKUP` path that runs on any failover stops PostgreSQL, unmounts the filesystem and switches HAST to secondary. `force` tells it not to wait for CARP to settle, for reasons covered [below](#a-link-blip-is-not-a-failover). The file is sourced, not executed, so it must never `exit`.

Stopping PostgreSQL, unmounting and switching roles can take longer than the default `rcshutdown_timeout` of 90 seconds. My first test was cut off at 89. `rc.conf` now gives it room:

```sh
rcshutdown_timeout="300"
```

### Never fail back onto stale data

This was the serious one, and it had probably been happening for as long as the pair has existed.

`altair` was the preferred router: a lower `advskew` (1 against 10), and `net.inet.carp.preempt=1`, so it always took the master role back when it returned. To see what that did to the data, I rebooted `altair` twice and checked PostgreSQL's own startup log on both routers. On startup, PostgreSQL logs when its data was last shut down, so you can see whose data each router actually opened:

| Reboot | Shutdown (`altair` → `rigel`) | Boot (`rigel` → `altair`) |
|---|---|---|
| 1st | `rigel` starts on data "shut down at 11:04:43" ✅ | `altair` starts on the **11:04:43** data, although `rigel` ran until 11:05:44 ❌ |
| 2nd | `rigel` starts on data "shut down at 11:06:00" ✅ | `altair` starts on the **11:06:00** data, although `rigel` ran until 11:07:00 ❌ |

The shutdown handover was clean both times. The failback threw away every write `rigel` had taken while `altair` was away. The returning router preempted CARP within seconds and promoted HAST to primary on its own, stale, local disk. The resync that followed then copied that stale data over `rigel`'s.

HAST can bring a returning node up to date, but only if that node rejoins as **secondary** first. Mikolaj Golub put it plainly on freebsd-fs back in 2010: *"ServerA, before setting to primary again, should be set to secondary to synchronize all changes … only after this be switched to primary, otherwise you will have split-brain."* The Handbook's failover example, which `carpcontrol` descends from, doesn't cover what happens when the old primary returns. It says itself that it "does not handle all the possible scenarios".

The fix is not to fail back automatically, which is standard practice for clusters with replicated storage:

- **Both routers now have the same `advskew`.** A CARP backup only preempts a master that is strictly worse, and a tie never preempts. A router that comes back stays BACKUP and its HAST resource goes to secondary. The current primary then connects to it and syncs whatever changed. Failover still works, because demotion, on shutdown or on link loss, makes the departing master worse than its peer.
- **Failback is manual.** Whichever router is master stays master until it's rebooted, or until I move the role by hand. Once HAST on the master is in sync, I demote the *current* master and remove the demotion after the other router has taken over:

  ```sh
  hastctl list shared | grep dirty        # on the master: wait for 0 (0B)
  sysctl net.inet.carp.demotion=240       # on the current master
  sysctl net.inet.carp.demotion=-240      # same router, once the other is MASTER
  ```

  `status: complete` on its own is not enough: it stayed `complete` through an eight-hour full resync. `dirty:` is the field that counts down to zero.

For a few days a cron job did that automatically: every five minutes it checked for `dirty: 0` and handed the role back. It didn't last. With HAST's default `keepdirty 64`, a busy primary almost never reports exactly 0, so once it waited more than six hours for a moment that qualified. Worse, one of its handovers left the filesystem needing an `fsck` before it would mount. Failback is a decision, not an event, so it's back to being one: a router that comes back stays a synced secondary, and I move the master role when it suits me.

<!-- TODO: replace this comment with the PostgreSQL "database system was shut down at" line from the first manual failback, showing altair starting on the data rigel had just shut down -->

### A link blip is not a failover

Rebooting the switch the routers hang off took both of `altair`'s links down for a few seconds. When the links came back, CARP did what it always does after an outage: the vhids went through INIT and BACKUP, and became MASTER again about three seconds later, once `altair` heard no other router. `rigel` was powered off at the time, so `altair` was alone and nothing should have changed.

`devd` reports every one of those state changes, though, and `carpcontrol` acted on the BACKUP event: it stopped the services, PPPoE included, and then hung while switching HAST to secondary. A three-second transition had torn down the only working router, and the network stayed down until I rebooted it.

Two changes fix it. A `BACKUP` event now waits for CARP to settle, and does nothing if the router is MASTER again by then:

```sh
BACKUP)
	# A lone router passes through BACKUP for ~3s after any link outage;
	# act only if still BACKUP once CARP has settled. "force" skips it (shutdown).
	if [ "$2" != "force" ]; then
		sleep 5
		if still_master; then
			logger -p $log -t $name "Back to CARP MASTER, skipping BACKUP teardown."
			exit 0
		fi
	fi
```

The shutdown hook passes `force`, because a router that is going away must hand over right away. And the `MASTER` path no longer assumes it starts from a secondary: if HAST is already primary and the filesystem already mounted, it keeps both and only makes sure the services are running.

The same pattern shows up at boot and shutdown: CARP emits a devd event for every transition, including INIT to BACKUP, and `carpcontrol` has to treat each one as a hint to check the current state rather than as an order.

### Three smaller traps

- **CARP demotion adds up, and it's capped.** Writing to `net.inet.carp.demotion` adds to the current value rather than replacing it, and the advertised skew is capped at 240. A demotion of 240 left over from an earlier test silently blocked a handover: both routers sat at the cap, and ties don't preempt. Check that `sysctl net.inet.carp.demotion` reads 0 before testing anything.
- **PF rules and addresses that don't exist yet.** At boot the master has no global IPv6 address on one interface, so a rule written as `to $unifi_net` expanded to nothing. `pfctl` rejected the whole ruleset, and the router ran with **no** PF rules until something reloaded them. Macros are plain text substitution, so wrapping the macro in parentheses makes the address dynamic. The rule then loads, and it updates by itself when the address appears:

  ```
  pass in quick on $unifi_if inet6 from <inbound> to ($unifi_net) keep state
  ```

- **`service pf restart` flushes every state, HAST's included.** My IPv6 and DHCP hooks restarted PF whenever an address changed, and on FreeBSD the `start` half of a restart runs `pfctl -F all`. HAST's connection lost its state, its next packet wasn't a SYN, and the default-deny rule dropped it, so the pair disconnected shortly after every address change. `service pf reload` only loads the new rules and keeps existing states, which is all those hooks needed. The dedicated sync link is now also passed without state, so a flush can't cut it whatever causes one:

  ```
  pass quick on $sync_if from $sync_net to $sync_net no state
  ```

## The bug I found along the way

While testing all of this, with plenty of reboots, I noticed something else: sometimes the pair came up degraded, with the primary working normally but no replication to the secondary at all. Everything looked fine, unless you checked `hastctl status` and saw the secondary wasn't receiving anything.

It turned out to be a regression in `hastd`: when the two nodes started, the secondary's worker process could hang forever waiting to read the socket type from its peer, leaving the pair permanently degraded. That's exactly the kind of silent failure that's dangerous in production: everything works, until the day you need the secondary.

It's tracked in bug 292322, "hastd failing to g_attach device on FreeBSD 15.0", and the fix shipped as FreeBSD-EN-26:26.hastd, an Errata Notice that also fixes `hastctl` commands failing on empty responses, and uninitialized padding that could leak small amounts of data into HAST metadata and network messages. It's corrected in 15.1-RELEASE-p5, 14.5-RELEASE-p2 and 14.4-RELEASE-p11, so if you run HAST, a quick `freebsd-version -ku` is worth it.

## Making sure the next person doesn't hit it

The spanning-tree interaction wasn't mentioned anywhere in the Handbook's CARP or HAST sections, and it's easy to miss, since everything works once the network has settled. So I submitted a small patch adding a warning to the CARP section, with a cross-reference from the HAST section: PR 300522.

## Takeaways

- **High availability is mostly about boot, shutdown and failure timing.** The steady state is easy; the interesting bugs live in the seconds around a reboot.
- **Check every layer in the path.** CARP and HAST were configured correctly; the first problem was two layers down, in the switch.
- **Ports facing hosts should be edge ports,** especially for anything that elects a master by listening for its peer: CARP, VRRP, keepalived, and friends.
- **`devd` actions run one after another.** Keep them fast, or put the slow ones in the background.
- **Never fail back automatically onto replicated storage.** Rejoin as secondary, sync, then hand over deliberately, by hand.
- **A state change is a hint, not an order.** CARP reports every transition, including the few seconds of BACKUP after a link outage. Check that the state has settled before tearing anything down.
- **Reload PF, don't restart it.** A restart flushes every connection's state, including the ones your cluster depends on.
- **Check the data with the application's own evidence.** One grep for PostgreSQL's "database system was shut down at" showed what hours of `hastd` logs couldn't.
- **Removing a script can be the fix.** `carpsync` added a moving part and didn't touch the problems that mattered, and the automatic failback job made things worse.
- **Report what you find.** A bug noticed on a home network turned into an Errata Notice that protects everyone running HAST.

## References

- [FreeBSD Handbook: HAST](https://docs-archive.freebsd.org/doc/11.4-RELEASE/usr/local/share/doc/freebsd/handbook/disks-hast.html)
- [freebsd-fs: "HAST and CARP" (Mikolaj Golub, July 2010)](https://lists.freebsd.org/pipermail/freebsd-fs/2010-July/008825.html)
- [carp(4)](https://man.freebsd.org/cgi/man.cgi?query=carp)
