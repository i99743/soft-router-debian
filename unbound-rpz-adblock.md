# DNS Ad-Blocking with Unbound & RPZ (Response Policy Zones)

**Platform:** Proxmox VE • **OS:** Debian 13 (Trixie, netinst CLI) • **Stack:** `Unbound` + `DNS-over-TLS` + `RPZ` + `systemd timer`

---

> **Note:** This guide is an add-on to the **Debian 13 Soft Router** setup. In the examples below, `192.168.2.0/24` (router IP `192.168.2.1`) is used as the LAN subnet, and **HaGeZi Multi PRO** is used as the RPZ blocklist source. You can replace the subnet with your own local network and substitute any compatible RPZ feed URL.

Install `curl` before starting (required to download RPZ blocklist updates):
```bash
sudo apt update && sudo apt install curl
```
## 1. Configure `Unbound` with RPZ

Create a backup of your existing `Unbound` router configuration:
```bash
sudo cp /etc/unbound/unbound.conf.d/router.conf /etc/unbound/unbound.conf.d/router.conf.bak
```

Open `/etc/unbound/unbound.conf.d/router.conf`, remove all existing content, and paste the updated configuration with RPZ support:
```bash
sudo nano /etc/unbound/unbound.conf.d/router.conf
```

```text
server:
    interface: 127.0.0.1
    interface: 192.168.2.1
    port: 53

    do-ip4: yes
    do-ip6: no
    do-udp: yes
    do-tcp: yes

    access-control: 127.0.0.0/8 allow
    access-control: 192.168.2.0/24 allow
    access-control: 0.0.0.0/0 refuse

    hide-identity: yes
    hide-version: yes
    prefetch: yes
    qname-minimisation: yes
    tls-cert-bundle: /etc/ssl/certs/ca-certificates.crt

    module-config: "respip validator iterator"

rpz:
    name: "rpz.local"
    zonefile: "/etc/unbound/rpz.zone"
    rpz-action-override: nxdomain
    rpz-log: yes
    rpz-log-name: "rpz-adblock"

forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
```

> **Note:** As in the base router guide, **Quad9** (`9.9.9.9`, `149.112.112.112`) is used by default. You can replace the `forward-addr` lines with **Google Public DNS** (`8.8.8.8@853#dns.google`, `8.8.4.4@853#dns.google`) or **Cloudflare DNS** (`1.1.1.1@853#cloudflare-dns.com`, `1.0.0.1@853#cloudflare-dns.com`).

**Key RPZ parameters:**
* `module-config: "respip validator iterator"` — enables the Response Policy module alongside DNSSEC validation.
* `rpz-action-override: nxdomain` — forces `Unbound` to reply with `NXDOMAIN` (domain does not exist) for any blocked domain.
* `rpz-log: yes` (`rpz-log-name: "rpz-adblock"`) — logs blocked requests to `systemd` journal (`journalctl -u unbound`) for monitoring and troubleshooting.
