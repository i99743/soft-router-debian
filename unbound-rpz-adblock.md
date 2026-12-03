# DNS Ad-Blocking with Unbound & RPZ (Response Policy Zones)

**Platform:** Proxmox VE (or any Debian host) • **OS:** Debian 13 (Trixie) • **Stack:** `Unbound` + `DNS-over-TLS` + `RPZ` + `systemd timer`

---

> **Note:** In the examples below, `192.168.2.0/24` (router IP `192.168.2.1`) is used as the LAN subnet, and **HaGeZi Multi PRO** is used as the RPZ blocklist source. You can replace the subnet with your own local network and substitute any compatible RPZ feed URL.

Install `curl` before starting (required to download RPZ blocklist updates):
```bash
sudo apt update && sudo apt install curl
```

## 1. Architecture & Request Flow

This guide extends a base `Unbound` setup (such as a Debian 13 soft router or any standalone Debian 13 DNS server) with native DNS-level ad and tracker blocking via **Response Policy Zones (RPZ)**:

1. A LAN client sends a DNS query to the router (`192.168.2.1:53`).
2. `Unbound` checks the query against the local RPZ zone file (`/etc/unbound/rpz.zone`):
   * **Match found (ad/tracker domain):** `Unbound` immediately returns `NXDOMAIN` (domain does not exist) without making any external network requests.
   * **No match:** `Unbound` checks its local cache or forwards the query upstream over encrypted DNS-over-TLS (port `853`).
3. A `systemd` timer automatically downloads and validates updated RPZ blocklists every 24 hours and reloads `Unbound` without dropping active connections.
