**Platform:** Proxmox VE • **OS:** Debian 13 (Trixie, netinst CLI) • **Stack:** `ifupdown` + `sysctl` + `nftables` + `Unbound` + `Kea DHCPv4`

---

## 1. Virtual Machine Architecture (Proxmox VE)

| Component | Parameters & Purpose |
| :--- | :--- |
| **Compute Resources** | 2 vCPU (`host` type), 2048 MB RAM (ballooning disabled), 8 GB disk (`virtio-scsi`, Discard, SSD emulation), `q35` machine. |
| **WAN Interface** | Bridge `vmbr0` (VirtIO, `Firewall=0`). |
| **LAN Interface** | Bridge `vmbr1` (VirtIO, `Firewall=0`). Created in the Proxmox host network settings. |
| **Base Software** | Minimal Debian 13 installation (`SSH server` and `standard system utilities` only). |

---

Log in as root, install `sudo`, `unbound`, `bind9-dnsutils`, and `kea-dhcp4-server`, add your user to the `sudo` group, and exit the root session (re-login required):

```bash
su -
apt update && apt install sudo unbound bind9-dnsutils kea-dhcp4-server
usermod -aG sudo <username>
exit
```

## 2. Network & System Resolver Configuration

> **Note:** In the examples below, `192.168.2.0/24` is used for the LAN subnet. You can replace it with any private subnet (e.g., `10.0.0.0/24` or `172.16.0.0/24`), just make sure to keep the same subnet across `nftables`, `Unbound`, and `Kea DHCPv4` configurations later.

Create a backup of the network configuration file:
```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
```

### Option A - WAN DHCP

Edit `/etc/network/interfaces`:
```bash
sudo nano /etc/network/interfaces
```

```text
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug ens18
iface ens18 inet dhcp

auto ens19
iface ens19 inet static
    address 192.168.2.1/24
```

Prevent `dhcpcd` from overwriting `/etc/resolv.conf` by adding `nohook resolv.conf` to the end of `/etc/dhcpcd.conf`:
```bash
sudo nano /etc/dhcpcd.conf
```

```text
nohook resolv.conf
```

Set the router's local DNS server in `/etc/resolv.conf`:
```bash
sudo nano /etc/resolv.conf
```

```text
nameserver 127.0.0.1
```

Restart networking to apply changes:
```bash
sudo systemctl restart networking
```


### Option B - WAN Static
```bash
source /etc/network/interfaces.d/*
auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 192.168.1.252/24
    gateway 192.168.1.1
    dns-nameservers 192.168.1.1

auto ens19
iface ens19 inet static
    address 192.168.2.1/24
```

`Stop and disable the ifup@ens18.service (dhcpcd) background daemon that was holding the primary DHCP address over the static IP.`
```bash
sudo systemctl disable --now ifup@ens18.service
```
`Set the router's local DNS server in /etc/resolv.conf: nameserver 127.0.0.1.`
```bash
sudo nano /etc/resolv.conf
```
```bash
nameserver 127.0.0.1
```
### Option B - WAN Static

## 3. Kernel Routing & IPv6 Disable

Create `/etc/sysctl.d/99-router.conf` to enable IPv4 packet forwarding and disable IPv6 at the kernel level (prevents `fe80::` link-local generation and RA/DHCPv6 leaks outside the IPv4 firewall).

> **Note:** Keep the `99-` prefix and `.conf` extension — `sysctl` loads files alphabetically, so `99-` ensures your settings load last and override any system defaults.

```bash
sudo nano /etc/sysctl.d/99-router.conf
```

```text
net.ipv4.ip_forward = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```

Apply the kernel parameters:
```bash
sudo sysctl --system
```

## 4. Firewall, NAT & FastTrack (`nftables`)

Create a backup of the default `nftables` configuration:
```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.bak
```

Open `/etc/nftables.conf`, remove all existing content, and paste the following configuration (modeled after a strict MikroTik `defconf` perimeter):
```bash
sudo nano /etc/nftables.conf
```

```text
#!/usr/sbin/nft -f

flush ruleset

define WAN = ens18
define LAN = ens19

table inet filter {
    flowtable f {
        hook ingress priority filter
        devices = { $WAN, $LAN }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        iif "lo" accept
        ct state invalid drop
        ct state established,related accept

        iifname $LAN accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;

        ct state invalid drop
        ct state established,related ip protocol { tcp, udp } flow offload @f
        ct state established,related accept

        iifname $LAN oifname $WAN accept
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;

        oifname $WAN masquerade
    }
}
```

Validate the configuration syntax (no output means there are no errors):
```bash
sudo nft -c -f /etc/nftables.conf
```

Enable and start the `nftables` service:
```bash
sudo systemctl enable --now nftables
```

**How it works:**
* All incoming WAN ports (`ens18`), including SSH and ICMP, are dropped by default; router management is allowed only from the LAN (`ens19`) or the Proxmox console.
* Established TCP/UDP flows are hardware/software offloaded via `flowtable` (the Linux equivalent of MikroTik FastTrack).

## 5. Encrypted DNS Resolver (`Unbound` + DNS-over-TLS)

Create `/etc/unbound/unbound.conf.d/router.conf`:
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

forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
```

> **Note:** This configuration uses **Quad9** (`9.9.9.9`, `149.112.112.112`) by default. If you prefer a different upstream DNS provider, replace the `forward-addr` lines with:
> * **Google Public DNS:**
>   `forward-addr: 8.8.8.8@853#dns.google`
>   `forward-addr: 8.8.4.4@853#dns.google`
> * **Cloudflare DNS:**
>   `forward-addr: 1.1.1.1@853#cloudflare-dns.com`
>   `forward-addr: 1.0.0.1@853#cloudflare-dns.com`

Validate the `Unbound` configuration:
```bash
sudo unbound-checkconf
```

Restart and enable the `unbound` service to apply changes:
```bash
sudo systemctl enable unbound
sudo systemctl restart unbound
```

**How it works:**
* All LAN DNS queries are cached locally and forwarded upstream over encrypted TLS (port `853`) with DNSSEC validation (`ad` flag).

## 6. DHCP Server (`Kea DHCPv4`) & Boot Race Protection

Create a backup of the default `Kea DHCPv4` configuration:
```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
```

Open `/etc/kea/kea-dhcp4.conf`, remove all existing content, and paste the following configuration:
```bash
sudo nano /etc/kea/kea-dhcp4.conf
```

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ens19" ],
      "service-sockets-require-all": true,
      "service-sockets-max-retries": 10,
      "service-sockets-retry-wait-time": 2000
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.2.0/24",
        "pools": [
          {
            "pool": "192.168.2.100 - 192.168.2.250"
          }
        ],
        "option-data": [
          {
            "name": "routers",
            "data": "192.168.2.1"
          },
          {
            "name": "domain-name-servers",
            "data": "192.168.2.1"
          }
        ]
      }
    ]
  }
}
```

Validate the `Kea` configuration syntax (must be run as the `_kea` user):
```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Enable and restart the `kea-dhcp4-server` service:
```bash
sudo systemctl enable kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
```

**How it works:**
* The IP range `192.168.2.2 – 192.168.2.99` is reserved outside the DHCP pool for static server assignments.
* On a cold boot, `Kea` waits for `ens19` to come up (up to 10 retries at 2-second intervals) before binding sockets, preventing startup race conditions.

## 7. Configuration File Map & Diagnostics

### Key Configuration Files

| File Path | Purpose |
| :--- | :--- |
| `/etc/network/interfaces` (`.bak`) | Network interfaces configuration: WAN (`ens18`, DHCP or static) and LAN (`ens19`, `192.168.2.1/24`) |
| `/etc/dhcpcd.conf` | Prevents `dhcpcd` from overwriting `/etc/resolv.conf` (`nohook resolv.conf`, used with WAN DHCP) |
| `/etc/resolv.conf` | Local DNS resolver configuration for the router itself (`127.0.0.1`) |
| `/etc/sysctl.d/99-router.conf` | IPv4 packet forwarding and kernel-level IPv6 disable |
| `/etc/nftables.conf` (`.bak`) | Firewall rules, NAT (`masquerade`), and FastTrack (`flowtable`) |
| `/etc/unbound/unbound.conf.d/router.conf` | Local caching DNS resolver with DNS-over-TLS (`Quad9` by default) |
| `/etc/kea/kea-dhcp4.conf` (`.bak`) | DHCPv4 address pool and boot-race interface wait settings |
| `/var/lib/kea/kea-leases4.csv` | Active DHCPv4 client lease database |

### Verification Commands

| Command | Expected Result |
| :--- | :--- |
| `ip -br addr` | `ens18`: WAN IP (DHCP or static), `ens19`: `192.168.2.1/24`, no IPv6 addresses |
| `sudo nft list ruleset` | Loaded `inet filter` (with `flowtable f`) and `ip nat` tables |
| `dig @127.0.0.1 debian.org` | `NOERROR` status and `ad` flag (DNSSEC validated via upstream DoT) |
| `cat /var/lib/kea/kea-leases4.csv` | Active client lease entries in the `192.168.2.100–250` range |

> **Tip (Switching from Static WAN to Direct ISP Cable / DHCP):** If you initially configured **Option B (WAN Static)** and later connect the ISP cable directly, replace the `ens18` block in `/etc/network/interfaces` with `allow-hotplug ens18` and `iface ens18 inet dhcp`, add `nohook resolv.conf` to `/etc/dhcpcd.conf`, and run `sudo systemctl restart networking`. The router will automatically obtain an ISP address (including CGNAT `100.64.0.0/10`) while keeping NAT, firewall, and DoT intact.
