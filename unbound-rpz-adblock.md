# Технический отчет: Настройка DNS-блокировщика рекламы (Unbound + RPZ HaGeZi)

**Система:** Debian 13 (Trixie) на Proxmox VE • **Стек:** Unbound + DNS-over-TLS (Quad9) + RPZ (HaGeZi Multi PRO) + systemd timer • **Дата:** 05.03.2026 • **Статус:** Проверено, работает, автообновление активно

---

## 1. Архитектура решения

На шлюзе локальной сети (`192.168.2.1`) развернут локальный кэширующий DNS-резолвер **Unbound**, выполняющий двойную функцию:

1. **Фильтрация рекламы, трекеров и телеметрии на уровне DNS** с помощью механизма **Response Policy Zones (RPZ)** и списка *HaGeZi Multi PRO* (~520 тыс. доменов). Заблокированные домены возвращают статус `NXDOMAIN` (домен не существует).
2. **Шифрование исходящих DNS-запросов (DNS-over-TLS, порт 853)** до серверов **Quad9** (`9.9.9.9` / `149.112.112.112`) с проверкой подлинности сертификата и поддержкой DNSSEC.

---

## 2. Базовая настройка Unbound и пакетов

Установлены необходимые пакеты:

```bash
sudo apt update && sudo apt install -y unbound dnsutils curl
```

Системный резолвер самого роутера в `/etc/resolv.conf` переведен на локальный адрес `127.0.0.1`.

---

## 3. Конфигурация Unbound с поддержкой RPZ

Основной конфиг маршрутизатора создан в `/etc/unbound/unbound.conf.d/router.conf`. Для работы RPZ в секцию `server:` добавлен модуль `respip` (строго первым в цепочке `module-config`), а домен зеркала обновлений добавлен в исключения (`transparent`), чтобы роутер не мог заблокировать сам себя при скачивании списков:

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
    edns-buffer-size: 1232
    tls-cert-bundle: /etc/ssl/certs/ca-certificates.crt

    # Включение механизма RPZ (модуль respip обязателен перед validator)
    module-config: "respip validator iterator"

    # Белый список для зеркала списков блокировки
    local-zone: "hagezi-mirror.dnsbunker.org" transparent

remote-control:
    control-enable: yes

# Зона блокировки рекламы HaGeZi Multi PRO (RPZ)
rpz:
    name: "rpz.hagezi"
    zonefile: "/etc/unbound/rpz-pro.zone"
    rpz-action-override: nxdomain

# Шифрованный апстрим Quad9 (DNS-over-TLS)
forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
```

Однократно сгенерированы локальные TLS-ключи управления командой `sudo unbound-control-setup`, после чего запущена и включена в автозагрузку служба `unbound`.

---

## 4. Скрипт автообновления списков блокировки

Для безопасного обновления базы без лишнего трафика и риска падения DNS создан скрипт `/usr/local/bin/update-unbound-blocklist.sh` (права `chmod +x`).

**Ключевые особенности скрипта:**
* Использует HTTP-заголовок `ETag` (`curl --etag-compare` / `--etag-save`): если список на сервере не менялся, сервер возвращает код `304`, и файл не перезаписывается.
* Проверяет скачанный файл на минимальный размер (защита от пустых ответов и HTML-страниц с ошибками).
* Делает резервную копию текущей рабочей зоны (`rpz-pro.zone.bak`).
* Валидирует новую конфигурацию через `unbound-checkconf`: при любой синтаксической ошибке в списке автоматически откатывает старый файл.
* Применяет обновленный список на лету без сброса кэша через `unbound-control auth_zone_reload rpz.hagezi`.

```bash
#!/bin/bash
set -euo pipefail

URL="https://hagezi-mirror.dnsbunker.org/dns-blocklists/rpz/pro.txt"
ZONE_FILE="/etc/unbound/rpz-pro.zone"
TMP_FILE="/tmp/rpz-pro.zone.tmp"
ETAG_FILE="/var/lib/unbound/rpz-pro.etag"
LOG_TAG="unbound-rpz"

mkdir -p /var/lib/unbound

HTTP_CODE=$(curl -sSL -w "%{http_code}" --connect-timeout 15 --max-time 60 \
    --etag-save "${ETAG_FILE}.tmp" \
    --etag-compare "$ETAG_FILE" \
    -o "$TMP_FILE" "$URL" || echo "000")

if [ "$HTTP_CODE" = "304" ]; then
    rm -f "$TMP_FILE" "${ETAG_FILE}.tmp"
    logger -t "$LOG_TAG" "Список актуальный (304 Not Modified), обновление не требуется."
    exit 0
fi

if [ "$HTTP_CODE" != "200" ]; then
    rm -f "$TMP_FILE" "${ETAG_FILE}.tmp"
    logger -t "$LOG_TAG" "Ошибка загрузки списка: HTTP $HTTP_CODE"
    exit 1
fi

FILE_SIZE=$(stat -c%s "$TMP_FILE")
if [ "$FILE_SIZE" -lt 100000 ]; then
    rm -f "$TMP_FILE" "${ETAG_FILE}.tmp"
    logger -t "$LOG_TAG" "Ошибка: скачанный файл слишком мал ($FILE_SIZE байт), прервано."
    exit 1
fi

[ -f "$ZONE_FILE" ] && cp -f "$ZONE_FILE" "${ZONE_FILE}.bak"
mv -f "$TMP_FILE" "$ZONE_FILE"
chown unbound:unbound "$ZONE_FILE"
chmod 644 "$ZONE_FILE"
mv -f "${ETAG_FILE}.tmp" "$ETAG_FILE"

if ! unbound-checkconf >/dev/null 2>&1; then
    logger -t "$LOG_TAG" "КРИТИЧЕСКАЯ ОШИБКА в новой зоне! Откат к резервной копии."
    [ -f "${ZONE_FILE}.bak" ] && cp -f "${ZONE_FILE}.bak" "$ZONE_FILE"
    chown unbound:unbound "$ZONE_FILE"
    exit 1
fi

if systemctl is-active --quiet unbound; then
    unbound-control auth_zone_reload rpz.hagezi >/dev/null
    logger -t "$LOG_TAG" "Список HaGeZi PRO успешно обновлен и перезагружен ($FILE_SIZE байт)."
else
    logger -t "$LOG_TAG" "Список обновлен на диске, служба unbound не запущена."
fi
```

---

## 5. Планировщик обновлений (systemd timer)

Вместо классического `cron` настроены юниты `systemd`, обеспечивающие запуск через 5 минут после загрузки роутера и далее каждые 6 часов.

**Файл `/etc/systemd/system/unbound-blocklist.service`:**

```ini
[Unit]
Description=Update Unbound HaGeZi RPZ Blocklist
After=network-online.target unbound.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/update-unbound-blocklist.sh
```

**Файл `/etc/systemd/system/unbound-blocklist.timer`:**

```ini
[Unit]
Description=Run Unbound RPZ Blocklist update every 6 hours

[Timer]
OnBootSec=5min
OnUnitActiveSec=6h
Persistent=true

[Install]
WantedBy=timers.target
```

Таймер активирован командой `sudo systemctl enable --now unbound-blocklist.timer`.

---

## 6. Памятка по обслуживанию и диагностике

### Карта файлов

| Путь | Назначение |
| :--- | :--- |
| `/etc/unbound/unbound.conf.d/router.conf` | Основной конфиг Unbound (RPZ + DoT Quad9) |
| `/etc/unbound/rpz-pro.zone` | Активный файл зоны блокировки рекламы (~20 МБ) |
| `/etc/unbound/rpz-pro.zone.bak` | Автоматический бэкап предыдущей версии зоны |
| `/usr/local/bin/update-unbound-blocklist.sh` | Скрипт скачивания, проверки и перезагрузки списков |
| `/var/lib/unbound/rpz-pro.etag` | Сохраненный ETag для проверки наличия обновлений |
| `/etc/systemd/system/unbound-blocklist.*` | Юнит и таймер автообновления (каждые 6 часов) |

### Полезные команды

* **Проверить блокировку рекламы** (должен вернуться статус `NXDOMAIN`):
  ```bash
  dig @127.0.0.1 doubleclick.cn
  ```
* **Проверить резолв обычного сайта с DNSSEC** (статус `NOERROR` и флаг `ad`):
  ```bash
  dig @127.0.0.1 debian.org
  ```
* **Запустить обновление списков вручную:**
  ```bash
  sudo systemctl start unbound-blocklist.service
  ```
* **Посмотреть журнал обновлений:**
  ```bash
  journalctl -t unbound-rpz -n 20
  ```
* **Проверить расписание таймера:**
  ```bash
  systemctl list-timers unbound-blocklist.timer
  ```
* **Проверить корректность конфига Unbound:**
  ```bash
  sudo unbound-checkconf
  ```

### Как добавить сайт в белый список (исключение)

Если нужный сайт перестал открываться из-за блокировки в списке HaGeZi, добавьте его домен в секцию `server:` файла `/etc/unbound/unbound.conf.d/router.conf` по аналогии с зеркалом:

```yaml
local-zone: "example.com" transparent
```

После сохранения выполните `sudo unbound-checkconf && sudo systemctl reload unbound`.

> **Важное примечание по клиентским устройствам:**
> Чтобы блокировка рекламы работала на всех устройствах в сети, убедитесь, что в браузерах (Chrome, Firefox, Edge) и в настройках Android/iOS отключен встроенный **DNS-over-HTTPS (DoH / «Безопасный DNS» / «Частный DNS»)** — иначе устройства будут отправлять запросы напрямую в интернет в обход локального роутера (`192.168.2.1`).
