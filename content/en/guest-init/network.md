---
title: "Static networking (OpenBSD)"
weight: 15
---

# Static networking (OpenBSD) {#network}

Since v0.3.0, guest-init applies Nova's `network_data.json` on OpenBSD 7.9 and
8.0. It is on by default (`--network auto`); `--network off` disables it.
Only OpenBSD applies it. The step still runs elsewhere: see
[other systems](#other-systems).

{{< callout type="warning" >}}
Tried on an OpenStack cloud with OpenBSD 8.0 amd64, but static addresses,
routes, MTU, VLAN and rollback only from a hand-written config-drive document.
A real static subnet without DHCP, and IPv6 or SLAAC on a cloud, are not
tested. CI runs the tests in an OpenBSD 7.9 VM against a fake kernel. See
[what was tried]({{< relref "_index.md#tried-on-openstack" >}}).
{{< /callout >}}

## Other systems {#other-systems}

Linux, Windows and the rest read and check `network_data.json` too, and never
change the network. A valid document makes the step succeed; one with static
addresses also logs that static networking is not supported. VLANs are not
created either, and for a VLAN on DHCP or SLAAC nothing says so.

A document that cannot be read or fetched, or that the parser refuses (one with
a bond link, for instance), differs by version:

- **v0.3.0**: the step fails, at every boot, and `guest-init run` exits 1. The
  other steps still run. `--network off` avoids it.
- **v0.3.1**, which carries the fix of
  [guest-init#31](https://github.com/cloud-boot/guest-init/pull/31): the error is
  logged and the step succeeds.

## What is applied {#applied}

- Static IPv4 and IPv6 addresses, DHCP and SLAAC, MTU, extra routes, VLANs and
  DNS servers.
- The files OpenBSD reads itself at boot: `/etc/hostname.<if>`, `/etc/mygate`
  and the `nameserver` lines of `/etc/resolv.conf`.
- The running system, by asking the kernel directly (ioctls and the routing
  socket). `ifconfig`, `route` and `netstart` are not run. Where
  autoconfiguration is turned off, the step first waits (30 s at most) for
  `dhcpleased` or `slaacd` to withdraw its address, then adds the static ones.

## When it runs {#when}

- It is the first step, and runs once per instance id. An instance that an older
  guest-init already set up is left alone on upgrade.
- When the files already describe the document (the usual DHCP image), nothing
  is written and nothing is run.
- A subnet without DHCP needs the **config drive**: the metadata service is not
  reachable before the network is up.

## Refusal and failure {#failure}

- The whole document is checked first. A MAC address that matches no interface,
  or several, or an existing `/etc/hostname.<lladdr>` for one of them, refuses
  everything. Interfaces the document does not name are left alone.
- Addresses, autoconfiguration flags and routes are verified, and watched for a
  few seconds. On failure the previous files and the previous running state are
  put back. Backups of the replaced files stay in the `network.backup/`
  directory of the instance, under `--state-dir`.
- A failure does not stop the other steps and is retried at the next boot.

The read-back after a restore does not compare multicast or non-static routes,
or leases, and does not await IPv6 duplicate address detection. A restore
removes every IPv6 link-local address that was not there before, including one
added by hand while the step was running.

## Unsupported releases {#unsupported}

On an OpenBSD release other than 7.9 and 8.0, nothing is written or changed, and
the other steps run.

| The document asks for | Result |
| --- | --- |
| DHCP or SLAAC only | A log line names the release; the step succeeds and is done. |
| also an MTU or DNS servers | A warning names them. The step is not done: they are applied at the first boot on a supported release. |
| static addresses, routes or VLANs | The step fails, and is applied once the system runs a supported release. |

## Files are rewritten {#files}

`/etc/hostname.<if>` of an interface the document names is rewritten whole when
it does not already describe the document: lines written by hand are dropped.
An address set by hand stays on the running interface and is gone at the next
reboot.

The file contents are printed again from parsed values. No string of the
document is copied, because `netstart` evaluates these files as root.

## Limits {#limits}

- Bonds are refused.
- There is no DHCPv6 client: `ipv6_dhcp` and `dhcpv6-stateful` networks get
  `inet6 autoconf` and a warning.
- One default route per family (the first). OpenBSD ignores `/etc/mygate` for a
  family that also uses autoconfiguration.
- A gateway must be inside its network's prefix, or IPv6 link-local: a `/32`
  address with an off-link gateway is refused.
- Static routes of DHCP and SLAAC networks are ignored.
- A static IPv6 link-local address is refused: the kernel assigns it.
- An IPv6 link-local DNS server is left out with a warning (it needs an
  interface), and the rest of the document is applied, even if no DNS server
  remains.
- A link-local address whose bytes 2-3 are not zero is refused: the kernel keeps
  the interface index there.
