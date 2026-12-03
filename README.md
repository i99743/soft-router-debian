# Итоговый отчет по настройке программного роутера на Debian 13

**Платформа:** Proxmox VE (VM 107) • **ОС:** Debian 13 (Trixie, netinst CLI) • **Стек:** `ifupdown` + `sysctl` + `nftables` + `Unbound` (DoT Quad9) + `Kea DHCPv4` • **Версия:** 2.0 (проверен холодный старт)

---

## 1. Архитектура виртуальной машины (Proxmox VE)

| Компонент | Параметры и назначение |
| :--- | :--- |
| **Вычислительные ресурсы** | 2 vCPU (тип `host`, включен AES-NI), 2048 МБ RAM (без ballooning), диск 8 ГБ (`virtio-scsi`, Discard, SSD emulation), машина `q35`. |
| **WAN-интерфейс (`ens18`)** | Мост `vmbr0` (VirtIO, `Firewall=0`), статический IP `192.168.1.252/24`, шлюз `192.168.1.1`. |
| **LAN-интерфейс (`ens19`)** | Изолированный мост `vmbrouter` (VirtIO, `Firewall=0`), статический IP `192.168.2.1/24`. |
| **Базовое ПО** | Минимальная установка Debian 13 (только `SSH server` и `standard system utilities`) + установлен пакет `sudo`. |

---

## 2. Настройка сети и системного резолвера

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

## 3. Маршрутизация ядра и блокировка IPv6

Создан файл `/etc/sysctl.d/99-router.conf` и применен командой `sysctl --system`:

```ini
net.ipv4.ip_forward = 1
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```

Включен транзитный форвардинг IPv4 между интерфейсами и полностью отключен стек IPv6 на уровне ядра (включая генерацию `fe80::` и прием RA/DHCPv6 от провайдера).

---

## 4. Фаервол, NAT и FastTrack (nftables)

Конфигурация `/etc/nftables.conf` (бэкап: `/etc/nftables.conf.bak`) построена по строгому периметру MikroTik `defconf` для работы в DMZ:

```nft
#!/usr/sbin/nft -f

flush ruleset

define WAN = ens18
define LAN = ens19

table inet filter {
    flowtable f {
        hook ingress priority filter
        devices = { WAN, LAN }
    }

    chain input {
        type filter hook input priority filter; policy drop;

        iif "lo" accept
        ct state invalid drop
        ct state established,related accept

        iifname \$LAN accept
    }

    chain forward {
        type filter hook forward priority filter; policy drop;

        ct state invalid drop
        ct state established,related ip protocol { tcp, udp } flow offload @f
        ct state established,related accept

        iifname LAN oifname WAN accept
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}

table ip nat {
    chain postrouting {
        type nat hook postrouting priority srcnat; policy accept;

        oifname \$WAN masquerade
    }
}
```

* Снаружи (`ens18`) закрыты все порты, включая SSH и ICMP; управление доступно только из локальной сети `192.168.2.0/24` или через консоль Proxmox.
* Установленные потоки TCP/UDP ускоряются через `flowtable` (аналог MikroTik FastTrack). Служба добавлена в автозагрузку (`systemctl enable --now nftables`).

---

## 5. Шифрованный DNS-резолвер (Unbound + DNS-over-TLS Quad9)

```bash
sudo apt install unbound dnsutils
```

Установлены пакеты `unbound` и `bind9-dnsutils`. Создан файл `/etc/unbound/unbound.conf.d/router.conf`:

```yaml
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

Все DNS-запросы локальной сети кэшируются локально и передаются в Quad9 по шифрованному TLS (порт 853) с проверкой DNSSEC (флаг `ad`) и блокировкой вредоносных доменов.

---

## 6. DHCP-сервер (Kea DHCPv4) и защита от гонки при загрузке

```bash
sudo apt install kea-dhcp4-server
```

Установлен пакет `kea-dhcp4-server`. В `/etc/kea/kea-dhcp4.conf` (бэкап: `/etc/kea/kea-dhcp4.conf.bak`) добавлены параметры ожидания готовности интерфейса `ens19` при холодном старте системы:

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

* Диапазон `192.168.2.2 – 192.168.2.99` оставлен свободным под статическую адресацию серверов.
* При перезагрузке ВМ Kea автоматически ожидает перехода `ens19` в состояние `UP` (до 10 попыток с интервалом 2 секунды) и корректно выдает аренды (подтверждено тестом холодного ребута).

---

## 7. Карта всех файлов и команды диагностики

| Путь к файлу | Назначение |
| :--- | :--- |
| `/etc/network/interfaces` (`.bak`) | Статические IP-адреса WAN (`ens18`) и LAN (`ens19`) |
| `/etc/resolv.conf` | Локальный DNS самого роутера (`127.0.0.1`) |
| `/etc/sysctl.d/99-router.conf` | Маршрутизация IPv4 и отключение IPv6 в ядре |
| `/etc/nftables.conf` (`.bak`) | Фаервол, NAT (`masquerade`) и FastTrack (`flowtable`) |
| `/etc/unbound/unbound.conf.d/router.conf` | Конфигурация DNS-over-TLS на Quad9 |
| `/etc/kea/kea-dhcp4.conf` (`.bak`) | Пул DHCP и параметры ожидания интерфейса при старте |
| `/var/lib/kea/kea-leases4.csv` | Актуальная таблица выданных IP-адресов клиентам |

| Команда проверки | Ожидаемый результат |
| :--- | :--- |
| `ip -br addr` | `ens18`: `192.168.1.252/24`, `ens19`: `192.168.2.1/24`, без IPv6 |
| `sudo nft list ruleset` | Таблицы `inet filter` (с `flowtable f`) и `ip nat` |
| `dig @127.0.0.1 debian.org` | Статус `NOERROR` и флаг `ad` (DNSSEC через Quad9) |
| `cat /var/lib/kea/kea-leases4.csv` | Записи об активных арендах клиентов (`192.168.2.100+`) |

> **Переход на прямой кабель провайдера (без провайдерского роутера):**
> В `/etc/network/interfaces` заменить блок `ens18` на `iface ens18 inet dhcp` и выполнить `systemctl restart networking`. Роутер автоматически получит адрес от провайдера (включая CGNAT `100.64.0.0/10`), а правила фаервола, NAT и DoT продолжат работать без изменений.
