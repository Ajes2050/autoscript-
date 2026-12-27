# ITZDAJOHN — Optional Squid HTTP Proxy Manager

Added in **v5.6.75**, the Squid HTTP Proxy Manager (`dajohn-squid`) is a **strictly optional**, standalone, fail-closed component designed for low-resource VPS servers and compatible Omni VPN SSH proxy connections.

## 1. Optional Installation & Upgrade Behavior

During initial ITZDAJOHN installation, the setup asks:

```text
Install Squid HTTP Proxy? [y/N]
```

- **Default:** `No` (pressing Enter, running non-interactively, or timing out skips Squid).
- Skipping Squid does **not** affect OpenSSH, Dropbear, Stunnel, Nginx, Xray, Hysteria2, WireGuard, DNS tunnels, or any other VPN protocol.
- The Squid Proxy Manager remains accessible anytime from **Menu → `[1] SSH & Tunnels` → `[70] Squid Proxy Manager`** (or by running `dajohn-squid`).
- **Updates** (`dajohn-update` and `DAJOHN_UPDATE_MODE=1`) always preserve `/etc/dajohn/squid/state.conf`. Squid is **never** automatically reinstalled after being skipped or uninstalled by an administrator.
- When absent, diagnostics display `Not installed (optional)` and no Squid background tasks run.
- Existing Squid installations are detected, backed up before modification, and managed idempotently.

## 2. Port Management

- Default listening port: `3128`
- Supported presets: `3128`, `3129`, `8080`, `8888`
- Multiple simultaneous listening ports and dual-stack IPv4/IPv6 bind modes (`dual`, `ipv4`, `ipv6`)
- Manage via **Menu `[70]` → `[6]`** or CLI:
  - `dajohn-squid ports list`
  - `dajohn-squid ports add 8080`
  - `dajohn-squid ports edit 3128 3129`
  - `dajohn-squid ports remove 8080`
  - `dajohn-squid ports bind ipv4|ipv6|dual`
- Occupied ports and ports reserved by OpenSSH, Dropbear, Stunnel, Nginx, WS-Proxy, Xray, Hysteria2, or BadVPN are automatically detected and reported with the occupying process. Existing services are **never** stopped to free a port.

## 3. Authentication & Security Restrictions

Three fail-closed access modes are supported (`dajohn-squid auth mode <mode>`):

| Mode | Policy | Best For |
| --- | --- | --- |
| `auth` | Username & password (`basic_ncsa_auth`) | Mobile clients with changing public IPs |
| `ip` | Authorized client IP / CIDR only | Fixed-IP clients or jump hosts |
| `combined` | Both authorized IP/CIDR **and** username/password | Highest restriction |

Security defaults enforced on every generated config:

- **Deny by default:** `http_access deny all` is always the final rule. Never exposes an open public proxy.
- **Cloud metadata blocked unconditionally:** `169.254.0.0/16`, `100.100.100.200/32`, `fd00:ec2::254/128`.
- **Private networks blocked by default:** `0.0.0.0/8`, `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`, `fe80::/10`.
- **Loopback restricted:** only approved SSH/Stunnel destination ports (`22`, `109`, `143`, `447`, `777` or dynamically discovered equivalents) when `ALLOW_LOOPBACK_SSH=yes`. Internal APIs (e.g. Xray API `10085`, BadVPN `7300`) are blocked.
- **Destination allowlist:** defaults to the VPS's own IP/domain plus discovered SSH/Stunnel loopback ports.
- **Credential protection:** passwords are accepted via hidden prompt or stdin pipe (never CLI arguments), hashed with bcrypt (`htpasswd -niB`) or SHA-512 (`openssl passwd -6 -stdin`), stored in `0640 root:proxy`, and redacted in logs and support reports.
- **Plain HTTP Basic warning:** standard HTTP Basic proxy auth encodes credentials in Base64 **without encryption**. Enable encrypted proxy transport (`dajohn-squid tls enable`) over untrusted Wi-Fi or mobile networks.

## 4. Performance & Low-Memory Optimization

Squid is tuned for SSH tunneling (not web caching) with automatic RAM-tier profiles:

| VPS RAM | `cache_mem` | `max_filedescriptors` | `maxconn` / IP | Cache |
| --- | --- | --- | --- | --- |
| 512 MB | 4 MB | 1024 | 24 | disabled (`cache deny all`) |
| 768 MB | 6 MB | 1536 | 32 | disabled |
| 1 GB | 8 MB | 2048 | 48 | disabled |
| 2 GB | 16 MB | 4096 | 64 | disabled |
| > 2 GB | 32 MB | 4096 | 96 | disabled |

Log rotation is installed at `/etc/logrotate.d/dajohn-squid` (`daily`, `rotate 7`, `maxsize 10M`, compressed). No global kernel or sysctl settings are changed by the Squid module.

## 5. Firewall Integration

- Only manages rules when UFW is installed and active; **never** disables UFW or flushes iptables/nftables.
- Tracks Squid-owned rules in `/etc/dajohn/squid/ufw_rules.list` so port edits and uninstallation remove **only** Squid-owned rules.
- Supports both IPv4 and IPv6 UFW rules without duplicates.
- Note: external cloud firewalls / security groups (AWS, Oracle, GCP, Hetzner, Vultr, DigitalOcean) may also need the chosen TCP port(s) allowed.

## 6. Omni VPN SSH Proxy Compatibility

Run `dajohn-squid omni` (or **Menu `[70]` → `[16]`**) to view live settings discovered from your server.

| Omni VPN Variant | Server Transport Required | Notes |
| --- | --- | --- |
| **SSH-Proxy** | Squid HTTP `CONNECT` (`3128`) → OpenSSH (`22`) or Dropbear (`109`/`143`) | Standard HTTP tunnel. |
| **SSH-Proxy-Payload** | Squid HTTP `CONNECT` (`3128`) + custom HTTP payload → SSH/Dropbear | HTTP request framing only. |
| **SSH-TLS-Proxy** | Squid HTTP `CONNECT` (`3128`) → Stunnel SSH (`447`) or Dropbear TLS (`777`) | Target must be in allowed destination ports. |
| **SSH-TLS-Proxy-Payload** | TLS/SNI on Stunnel (`447`/`777`) or Nginx (`443`) + Squid HTTP `CONNECT` | Squid alone does not provide TLS wrapping or WebSocket termination. |

Example `CONNECT` payload (replace `<VPS_IP>` and target port as needed):

```text
CONNECT <VPS_IP>:109 HTTP/1.1[crlf]Host: <VPS_IP>:109[crlf]Proxy-Connection: Keep-Alive[crlf][crlf]
```

> A successful local test on the VPS does not guarantee reachability from every mobile network or ISP.

## 7. Backup, Restore, Repair & Uninstall

- **Atomic updates & rollback:** Every change validates with `squid -k parse` first, writes a timestamped backup in `/etc/dajohn/squid/backups/`, and rolls back automatically if validation or restart fails.
- **Panel backup/restore:** `/etc/dajohn/squid` is included automatically with `/etc/dajohn`; `/etc/squid` and `/etc/logrotate.d/dajohn-squid` are included when present.
- **Diagnostics:** Integrated into `dajohn-status` and redacted support reports (`dajohn-status --report`).
- **Built-in test utility:** `dajohn-squid test [--user <name>] [--target <host:port>]` verifies TCP reachability, unauthenticated rejection (`407`/`403`), metadata blocking (`403`), authenticated HTTP `CONNECT` (`200`), upstream SSH banner, TLS cert verification, and reports exact response times.
- **Independent uninstall:** `dajohn-squid uninstall` (or option `[17]`) confirms, offers backup, stops/disables Squid, removes only Squid-owned UFW rules, preserves backups and shared dependencies, and marks Squid as removed so updates never reinstall it.
