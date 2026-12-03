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

`Log in as root, install sudo, add user to sudo group, exit root session (re-login required):`

```bash
su -
apt update && apt install sudo
usermod -aG sudo <username>
exit
```
## 2. Настройка сети и системного резолвера

`backup interfaces`
```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
```
```bash
sudo nano /etc/network/interfaces
```

### Option A - WAN DHCP
```bash
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

allow-hotplug ens18
iface ens18 inet dhcp

auto ens19
iface ens19 inet static
    address 192.168.2.1/24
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







```bash
```
