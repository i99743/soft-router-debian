# Debian 13 Virtual Router on Proxmox VE

Minimalist, high-performance virtual router built on **Debian 13 (Trixie)** inside **Proxmox VE**, featuring strict firewall rules (`nftables` + FastTrack), encrypted DNS-over-TLS (`Unbound`), reliable DHCP (`Kea DHCPv4`), and optional DNS-level ad blocking (`RPZ`).

## Tech Stack

* **Hypervisor:** Proxmox VE (`q35`, `VirtIO`, `host` CPU)
* **OS:** Debian 13 (Trixie, minimal netinst CLI)
* **Networking:** `ifupdown` + `sysctl` (IPv4 forwarding, kernel-level IPv6 disabled)
* **Firewall & NAT:** `nftables` (strict MikroTik `defconf`-style perimeter + `flowtable` FastTrack)
* **DNS Resolver:** `Unbound` (local caching + DNS-over-TLS + DNSSEC)
* **DHCP Server:** `Kea DHCPv4` (with boot-race socket retry protection)
* **Ad-Blocking (Add-on):** `Unbound` RPZ (`HaGeZi Multi PRO`) + `ETag` updater + `systemd` timer

## Guides

1. **[Base Router Setup (`01-base-router.md`)](01-base-router.md)** — VM creation, WAN/LAN networking (DHCP or Static), kernel routing, `nftables` firewall with FastTrack, `Unbound` DoT, and `Kea DHCPv4`.
2. **[DNS Ad-Blocking Add-on (`02-unbound-rpz-adblock.md`)](02-unbound-rpz-adblock.md)** — Adding native DNS-level ad and tracker blocking via Response Policy Zones (RPZ) with automated `ETag`-based daily updates.
