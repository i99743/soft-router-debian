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

## Option A 
`backup interfaces`
```bash
sudo cp /etc/network/interfaces /etc/network/interfaces.bak
```
