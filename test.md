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
# enter as root user # install sudo # add user to sudo group # exit root session (re-login required)
Log in as root, install `sudo`, and grant privileges to your user (re-login required afterward):
```bash
su -
apt update && apt install sudo
usermod -aG sudo <username>
exit
```
## 1. Настройка сети и системного резолвера

* Остановлен и отключен фоновый демон `ifup@ens18.service` (`dhcpcd`), удерживавший первичный DHCP-адрес поверх статики:
  ```bash
  sudo systemctl disable --now ifup@ens18.service
  ```
  Проверка статуса службы:
  ```bash
  sudo systemctl status ifup@ens18.service
  ```

* В файле `/etc/network/interfaces` (бэкап: `/etc/network/interfaces.bak`) зафиксированы оба интерфейса:
  ```text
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

* В `/etc/resolv.conf` указан локальный DNS-сервер роутера: `nameserver 127.0.0.1`.

---
