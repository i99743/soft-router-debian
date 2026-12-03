**Платформа:** Proxmox VE • **ОС:** Debian 13 (Trixie, netinst CLI) • **Стек:** `ifupdown` + `sysctl` + `nftables` + `Unbound` + `Kea DHCPv4` •

---

## Архитектура виртуальной машины (Proxmox VE)

| Компонент | Параметры и назначение |
| :--- | :--- |
| **Вычислительные ресурсы** | 2 vCPU (тип `host`), 2048 МБ RAM (без ballooning), диск 8 ГБ (`virtio-scsi`, Discard, SSD emulation), машина `q35`. |
| **WAN-интерфейс** | Мост `vmbr0` (VirtIO, `Firewall=0`). |
| **LAN-интерфейс** | Мост `vmbr1` (VirtIO, `Firewall=0`). Создаем в настройках Хоста |
| **Базовое ПО** | Минимальная установка Debian 13 (только `SSH server` и `standard system utilities`). |

---

`Log in as root, install sudo, unbound, dnsutils, kea-dhcp4-server, add user to sudo group, exit root session (re-login required):`

```bash
su -
apt update && apt install sudo unbound bind9-dnsutils kea-dhcp4-server
usermod -aG sudo <username>
exit
```
## 2. Настройка сети и системного резолвера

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
Prevent `dhcpcd` from overwriting `/etc/resolv.conf` by adding `nohook resolv.conf` to `/etc/dhcpcd.conf`:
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







```bash
```
