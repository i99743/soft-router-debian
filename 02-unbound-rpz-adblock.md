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

Open `/etc/unbound/unbound.conf.d/router.conf`, remove all existing content, and paste the updated configuration with RPZ support (do not restart `unbound` yet — the zone file will be downloaded in the next step):
```bash
sudo nano /etc/unbound/unbound.conf.d/router.conf
```

```text
server:
    interface: 127.0.0.1
    interface: 192.168.2.1
    port: 53
    module-config: "respip validator iterator"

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
    local-zone: "hagezi-mirror.dnsbunker.org" transparent

forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net

rpz:
    name: "rpz.hagezi"
    zonefile: "/etc/unbound/rpz-pro.zone"
    rpz-action-override: nxdomain
```

> **Note:** As in the base router guide, **Quad9** (`9.9.9.9`, `149.112.112.112`) is used by default. You can replace the `forward-addr` lines with **Google Public DNS** (`8.8.8.8@853#dns.google`, `8.8.4.4@853#dns.google`) or **Cloudflare DNS** (`1.1.1.1@853#cloudflare-dns.com`, `1.0.0.1@853#cloudflare-dns.com`).

**Key parameters explained:**
* `module-config: "respip validator iterator"` — activates the Response Policy module alongside DNSSEC validation.
* `local-zone: "hagezi-mirror.dnsbunker.org" transparent` — prevents the blocklist mirror domain from ever blocking itself during updates (adjust if you use a different feed domain).
* `rpz-action-override: nxdomain` — returns `NXDOMAIN` (domain does not exist) for blocked domains.
* **Optional logging:** `rpz-log: yes` is disabled by default to avoid flooding system logs, but you can add it under `rpz:` if you need to inspect blocked queries in `journalctl -u unbound`.

## 2. RPZ Update Script & Initial Zone Download

Create the update script `/usr/local/bin/update-unbound-blocklist.sh`:
```bash
sudo nano /usr/local/bin/update-unbound-blocklist.sh
```

```bash
#!/usr/bin/env bash
set -euo pipefail

LIST_URL="https://hagezi-mirror.dnsbunker.org/rpz/pro.txt"
TARGET_FILE="/etc/unbound/rpz-pro.zone"
ETAG_FILE="/var/lib/unbound/rpz-pro.etag"
TMP_FILE="/tmp/rpz-pro.zone.tmp"
TMP_ETAG="/tmp/rpz-pro.etag.tmp"

cleanup() {
    rm -f "$TMP_FILE" "$TMP_ETAG"
}
trap cleanup EXIT

mkdir -p /var/lib/unbound

HTTP_CODE=$(curl -fsSL \
    --connect-timeout 15 \
    --max-time 120 \
    -A "Unbound-RPZ-Updater/1.0" \
    --etag-compare "$ETAG_FILE" \
    --etag-save "$TMP_ETAG" \
    -w "%{http_code}" \
    "$LIST_URL" -o "$TMP_FILE")

if [ "$HTTP_CODE" -eq 304 ]; then
    echo "Blocklist not modified (304)."
    exit 0
fi

if [ ! -s "$TMP_FILE" ]; then
    echo "Downloaded blocklist is empty, aborting."
    exit 1
fi

if [ -f "$TARGET_FILE" ]; then
    cp -a "$TARGET_FILE" "${TARGET_FILE}.bak"
fi

mv "$TMP_FILE" "$TARGET_FILE"
chown unbound:unbound "$TARGET_FILE"
chmod 644 "$TARGET_FILE"

if ! unbound-checkconf; then
    echo "Unbound config check failed! Restoring previous blocklist."
    if [ -f "${TARGET_FILE}.bak" ]; then
        mv "${TARGET_FILE}.bak" "$TARGET_FILE"
    else
        rm -f "$TARGET_FILE"
    fi
    exit 1
fi

unbound-control auth_zone_reload rpz.hagezi
mv "$TMP_ETAG" "$ETAG_FILE"
echo "RPZ blocklist updated successfully."
```

Make the script executable:
```bash
sudo chmod 755 /usr/local/bin/update-unbound-blocklist.sh
```

Validate the script syntax (no output means there are no syntax errors):
```bash
bash -n /usr/local/bin/update-unbound-blocklist.sh
```

Run the script manually for the first time to download the RPZ zone file:
```bash
sudo /usr/local/bin/update-unbound-blocklist.sh
```

> **Note:** On this very first run, `unbound-control` will print an error (`error: no auth-zone <zone_name>`, e.g., `rpz.hagezi`) because the running `Unbound` daemon hasn't loaded the updated `router.conf` yet. This is completely normal — the zone file is already downloaded and validated, and restarting `Unbound` in the next step will load it.

Restart `Unbound` to apply the new configuration and load the RPZ zone:
```bash
sudo systemctl restart unbound
```

**How the script protects your DNS:**
* **Conditional downloads (`ETag` / HTTP 304):** Uses `--etag-compare` so `curl` only downloads the list when the upstream mirror actually updates (preventing rate-limiting/throttling).
* **Syntax validation & auto-rollback:** Runs `unbound-checkconf` before reloading; if the downloaded file is corrupted or malformed, it automatically restores `rpz-pro.zone.bak`.
* **Zero-downtime reload:** Uses `unbound-control auth_zone_reload rpz.hagezi` to hot-reload the blocklist on subsequent updates without flushing your DNS cache.

## 3. Verification & Testing

Before enabling automatic updates, verify that `Unbound` is actively blocking ad domains and resolving legitimate ones:

1. **Test a blocked domain** *(if you use a custom blocklist, replace `stats.g.doubleclick.net` with any domain present in your zone file)*:
   ```bash
   dig @127.0.0.1 stats.g.doubleclick.net
   ```
   **Expected result:** `status: NXDOMAIN` and `ANSWER: 0` (the domain is blocked locally).

2. **Test a legitimate domain:**
   ```bash
   dig @127.0.0.1 debian.org
   ```
   **Expected result:** `status: NOERROR` with the `ad` flag (DNSSEC validated via upstream DoT).

3. **Browser test (optional):**
   Connect a client device to your LAN (`192.168.2.0/24`) — or temporarily point your workstation's DNS server to `192.168.2.1` — and open any ad-heavy website or ad-block test page in a browser (make sure **Secure DNS / DNS-over-HTTPS** is disabled in browser settings so queries go through the router).

---

## 4. Automated Daily Updates (`systemd` Timer)

Once you have verified that filtering works as expected, set up a `systemd` service and timer to keep the blocklist updated automatically.

Create the service unit `/etc/systemd/system/update-unbound-blocklist.service`:
```bash
sudo nano /etc/systemd/system/update-unbound-blocklist.service
```

```ini
[Unit]
Description=Update Unbound RPZ AdBlock List
After=network-online.target unbound.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/update-unbound-blocklist.sh
```

Create the timer unit `/etc/systemd/system/update-unbound-blocklist.timer`:
```bash
sudo nano /etc/systemd/system/update-unbound-blocklist.timer
```

```ini
[Unit]
Description=Daily update for Unbound RPZ AdBlock List

[Timer]
OnCalendar=daily
RandomizedDelaySec=1h
Persistent=true

[Install]
WantedBy=timers.target
```

Reload `systemd` and `enable` the timer:
```bash
sudo systemctl daemon-reload
```
```bash
sudo systemctl enable --now update-unbound-blocklist.timer
```

**How the schedule works:**
* `OnCalendar=daily` — schedules the update check once every 24 hours (at midnight).
* `RandomizedDelaySec=1h` — adds a random delay of up to 60 minutes (`00:00–01:00`) so your router doesn't hit the upstream mirror at the exact same second as other clients.
* `Persistent=true` — if the router was powered off during a scheduled run, the update will execute automatically right after the next boot.

## 5. Configuration File Map & Diagnostics

### Key Configuration Files

| File Path | Purpose |
| :--- | :--- |
| `/etc/unbound/unbound.conf.d/router.conf` (`.bak`) | `Unbound` configuration with DoT (`Quad9` by default) and RPZ zone (`rpz.hagezi`) |
| `/etc/unbound/rpz-pro.zone` (`.bak`) | Local RPZ blocklist zone file (`HaGeZi Multi PRO`) |
| `/var/lib/unbound/rpz-pro.etag` | Stores the HTTP `ETag` hash to skip redundant downloads (`304 Not Modified`) |
| `/usr/local/bin/update-unbound-blocklist.sh` | Automated RPZ download, validation, rollback, and hot-reload script |
| `/etc/systemd/system/update-unbound-blocklist.service` | `systemd` oneshot service that executes the update script |
| `/etc/systemd/system/update-unbound-blocklist.timer` | Daily `systemd` timer with randomized delay (`00:00–01:00`) and persistence |

### Verification & Diagnostic Commands

| Command | Expected Result |
| :--- | :--- |
| `sudo systemd-analyze verify update-unbound-blocklist.service update-unbound-blocklist.timer` | No output (confirms valid `systemd` unit syntax) |
| `systemctl list-timers update-unbound-blocklist.timer` | Shows `update-unbound-blocklist.timer` active with `NEXT` and `LAST` run times |
| `journalctl -u update-unbound-blocklist.service -n 20` | Displays update logs (`Blocklist not modified (304)` or `RPZ blocklist updated successfully`) |
| `wc -l /etc/unbound/rpz-pro.zone` | Confirms the zone file is populated (~896,000+ lines for HaGeZi Multi PRO) |
| `dig @127.0.0.1 stats.g.doubleclick.net` | Returns `status: NXDOMAIN` *(replace with a domain from your own list if using a custom feed)* |
| `dig @127.0.0.1 debian.org` | Returns `status: NOERROR` with `ad` flag (DNSSEC validated) |

