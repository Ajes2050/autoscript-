# ITZDAJOHN VPN — HyperDNS Protocol Integration

> **Status: Management & Staging Integration Complete — Native Server Daemon MISSING (Fail-Closed)**
>
> This integration does **NOT** substitute SlowDNS/DNSTT, Slipstream, MasterDNS,
> CottenDNS, or `IzumiRain/HyperDNS` (SmartDNS/SNI proxy). Until an authorized,
> verified HyperDNS Tunnel server daemon binary or source code is supplied and
> tested end-to-end against the original HyperDNS Android APK, the server
> lifecycle actions (`install`, `start`, `restart`, `update`) remain fail-closed
> and panel version stays at `v5.6.75`.

---

## 1. Investigation & Missing Dependency Report

### Workspace Audit
Searched `/root`, `/root/coder`, `/root/omni-apk`, and `/root/research` for:
- `hyperdns`, `hyper-dns`, `server_public_key_hex`, `fec_group_k`, `active_polls`, `edns_payload`
- Original HyperDNS Tunnel Android APK
- Omni VPN HyperDNS build
- Compatible HyperDNS server daemon or source code

**Result:** None exist in the workspace. (The APKs present under `/root` are unrelated `omni-nin-phone-*` builds, and `/root/coder` contains `part1.sh`–`part9.sh`, `dajohn-dns-tunnel`, DNSTT, Slipstream, MasterDNS, CottenDNS, and Squid.)

### Public Web Investigation
- `IzumiRain/HyperDNS` (GitHub) is a standalone **SmartDNS + transparent SNI proxy** written in Go (`0 client software required`, no VPN tunnel, no public-key handshake, no FEC, no active polling, no EDNS tunnel framing). It is **NOT** compatible with the HyperDNS Tunnel protocol described in the brief.
- No public GitHub/GitLab/Google Play source for a HyperDNS Tunnel VPN server daemon matching `server_public_key_hex`, `paths`, `fec_group_k`, `active_polls`, `edns_payload`, JSON handshake returning tunnel handle/IP/gateway/MTU, username/password + optional PSK was found.

### What Must Be Supplied to Complete End-to-End Activation
1. Original **HyperDNS Tunnel Android APK** (to independently verify handshake schema, key curve X25519 vs Ed25519, PSK length, weighted resolver serialization, FEC bounds, `active_polls` range, and EDNS payload range).
2. Authorized **HyperDNS Tunnel Linux server binary** (`amd64` / `arm64`) or source code, plus its verified SHA-256 digest and CLI arguments / config schema.
3. **Omni VPN HyperDNS config format** specification (once published).

---

## 2. Architecture & Existing System Preservation

- **Embedded helper:** `/usr/local/bin/dajohn-hyperdns` (added to `part3.sh` right after `dajohn-squid` using the same `EOF_*` heredoc pattern).
- **Main menu entry:** **`[12] 🛰  HyperDNS Server Manager`** (next available main menu option after `[11] 🧬 Modern Protocols`).
- **Existing menu options preserved:** `[1]`–`[11]`, `[70] Squid Proxy Manager`, and all existing submenus remain untouched.
- **Conditional lifecycle hooks (no-ops when HyperDNS is not installed/configured):**
  - `dajohn-backup`: conditionally includes `/etc/systemd/system/dajohn-hyperdns.service`, `/usr/local/bin/hyperdns-server`, and `/etc/logrotate.d/dajohn-hyperdns`; excludes `.hyperdns.lock` and `.hd.*` temp files.
  - `dajohn-status`: adds a concise `HyperDNS` service line and redacted `[ HYPERDNS (OPTIONAL / DAEMON PENDING) ]` diagnostics section.
  - `dajohn-update`: includes `dajohn-hyperdns` in `capture_service_states` (skipped when the unit does not exist).
  - `dajohn-uninstall`: runs `/usr/local/bin/dajohn-hyperdns uninstall --yes` if managed (preserving backups) and removes `/usr/local/bin/dajohn-hyperdns`.
- **Untouched files/subsystems:** `part1.sh`, `part2.sh`, `part4.sh`–`part9.sh`, `falcon-pack/builder.go`, `publish-repo/`, existing `dnsdist` parallel routes, SlowDNS/DNSTT, Slipstream, MasterDNS, CottenDNS, Xray, Hysteria2, WireGuard, OpenSSH/Dropbear, Squid, Fail2ban/CrowdSec, and existing user databases.

### DNS Port-53 & `dnsdist` Coexistence Design
- Existing loopback ports used by `part5.sh` parallel `dnsdist` mode:
  - `15301`: DNSTT / SlowDNS
  - `15302`: Slipstream
  - `15303`: MasterDNS
  - `15304`: Slipstream + SSH profile
  - `15305`: Slipstream + SOCKS5 auth profile
  - `15306`: CottenDNS
- **Reserved HyperDNS loopback port:** `15307` (`127.0.0.1:15307`).
- `dajohn-hyperdns zone set <domain>` validates FQDN syntax, rejects exact or nested overlap with `NS_DOMAIN`, `slipstream`, `masterdns`, `cottendns`, and `/etc/dajohn-dns-parallel.conf`, checks UDP/53 listeners, and writes a **non-destructive staging snippet** to `/etc/dajohn/hyperdns/dnsdist-hyperdns.conf.snippet`:
  ```lua
  newServer({address="127.0.0.1:15307", pool="hyperdns"}):setUp()
  addAction(QNameSuffixRule("hdns.example.com."), PoolAction("hyperdns"))
  ```
- It never blindly binds port 53 and never mutates `/etc/dajohn-dns-parallel.conf` or restarts `dajohn-dns-frontend.service`.

---

## 3. Files Created / Modified

- **Modified:**
  - `part3.sh` — embedded `dajohn-hyperdns`, added main menu `[12]`, added conditional hooks in `dajohn-backup`, `dajohn-status`, `dajohn-update`, and `dajohn-uninstall`.
  - `CHANGELOG.md` — documented HyperDNS staging integration (clearly marked daemon pending).
- **Added:**
  - `tests/hyperdns_offline.sh` — 12 offline test groups verifying syntax, fail-closed guards, supply-chain rejection, keypair generation & perms, zone overlap checks, resolver presets/weights, FEC/active_polls/EDNS validation, user CRUD & active auth-sync manifest, profile export & redaction, backup/restore path-traversal protection, diagnostics, independent uninstall, and menu rendering.
  - `HYPERDNS-INTEGRATION.md` — this report.
- **Backup created before editing:**
  - `hardening-backups/hyperdns-integration-20261230-082511/` (`part3.sh`, `CHANGELOG.md`).

---

## 4. Installation & Upgrade Instructions

### Staging Configuration Now (Safe Without Daemon)
On a VPS after deploying the updated `part3.sh` (or extracting `dajohn-hyperdns` to `/usr/local/bin/dajohn-hyperdns`):
```bash
dajohn-hyperdns init-config
dajohn-hyperdns zone set hdns.example.com
dajohn-hyperdns resolvers 4 "10.159.83.25:53*3,10.159.83.26:53*3,8.8.8.8:53*1,208.67.222.222:53*2,10.238.56.108:53*2"
dajohn-hyperdns fec 0
dajohn-hyperdns polls 2
dajohn-hyperdns edns 1232
dajohn-hyperdns menu
```
*(No daemon is installed or started; `install`, `start`, and `restart` exit code `2` with a clear missing-dependency message.)*

### Installing an Authorized HyperDNS Binary Later
Once you obtain the legitimate HyperDNS Tunnel server binary and its trusted SHA-256 checksum:
```bash
dajohn-hyperdns install --binary /path/to/hyperdns-server --sha256 <64-hex-sha256>
```
1. Inspect the binary's real `--help` / documentation and populate `/etc/dajohn/hyperdns/daemon.env` (`HYPERDNS_EXEC_ARGS=...`). Do **not** guess flags.
2. Verify key algorithm (X25519 vs Ed25519); if the server expects a different keypair format, import it via `dajohn-hyperdns key import`.
3. Install the unit from `/etc/dajohn/hyperdns/dajohn-hyperdns.service.template` to `/etc/systemd/system/dajohn-hyperdns.service`, wire the auth-sync adapter, and apply the `dnsdist` snippet if using parallel DNS mode.
4. Test end-to-end with the **original HyperDNS Android APK** before flipping `DAEMON_VERIFIED=yes` / `DAEMON_PROTOCOL_VERIFIED=yes` in `/etc/dajohn/hyperdns/state.conf`.

### Upgrading
```bash
dajohn-hyperdns backup create preupgrade
dajohn-hyperdns update --binary /path/to/new-hyperdns-server --sha256 <64-hex-sha256>
```

### Distribution / Installation Command
Because the native HyperDNS server daemon is missing and `publish-repo` was intentionally **not** overwritten or pushed, no new public release tag was published. Use the existing project distribution flow only after integrating and live-testing the verified native binary.

---

## 5. Example Generated Client Profile

### Plain Text Output
```text
========================================
          ITZDAJOHN VPN
       HYPERDNS CLIENT PROFILE
========================================

Protocol       : HyperDNS
Zone Domain    : hdns.example.com
Server Pub Key : <64-hex-provisional-public-key>
Username       : user1
Password       : <account-password>
Optional PSK   : None

Resolver Paths :
10.159.83.25:53
10.159.83.26:53
8.8.8.8:53
208.67.222.222:53
10.238.56.108:53

Resolver Weights:
10.159.83.25:53*3
10.159.83.26:53*3
8.8.8.8:53*1
208.67.222.222:53*2
10.238.56.108:53*2

FEC Group K    : 0
Active Polls   : 2
EDNS Payload   : 1232

Created Date   : 2026-12-30
Expiry Date    : 2027-01-29
Account Status : active

Note: Native server daemon is NOT installed/verified in this workspace.
      Schema fields (server_public_key_hex, paths, fec_group_k,
      active_polls, edns_payload) await verification against the
      original HyperDNS APK. Server private key is NEVER exported.

========================================
       POWERED BY ITZDAJOHN VPN
========================================
```

### JSON Export (`chmod 0600`, private key excluded)
```json
{
  "_schema_status": "partial-pending-apk-verification",
  "protocol": "hyperdns",
  "zone_domain": "hdns.example.com",
  "username": "user1",
  "created_date": "2026-12-30",
  "expiry_date": "2027-01-29",
  "account_status": "active",
  "resolver_weights": [
    "10.159.83.25:53*3",
    "10.159.83.26:53*3",
    "8.8.8.8:53*1",
    "208.67.222.222:53*2",
    "10.238.56.108:53*2"
  ],
  "native_config_reported": {
    "server_public_key_hex": "<64-hex-provisional-public-key>",
    "paths": [
      "10.159.83.25:53",
      "10.159.83.25:53",
      "10.159.83.25:53",
      "10.159.83.26:53",
      "10.159.83.26:53",
      "10.159.83.26:53",
      "8.8.8.8:53",
      "208.67.222.222:53",
      "208.67.222.222:53",
      "10.238.56.108:53",
      "10.238.56.108:53"
    ],
    "fec_group_k": 0,
    "active_polls": 2,
    "edns_payload": 1232
  }
}
```
> **Omni VPN export:** Intentionally returns exit code `2` with an explicit notice until the Omni VPN HyperDNS schema is available and verified.

---

## 6. Parameter Verification Notes

| Parameter | Default | Implemented Validation | Notes |
| --- | --- | --- | --- |
| `server_public_key_hex` | Generated X25519 | Exact 64 hex chars | Curve is **provisional** pending APK/daemon verification. |
| `paths` | Preset 1 (Carrier + Public) | 1–32 entries, max 64 expanded lanes, IPv4/IPv6/host + port 1–65535 | Carrier `10.x.x.x` resolvers are client-side only. |
| Weights (`*w`) | Preset 4 example | Integer `1..16` | Expansion to repeated `paths` entries is provisional pending APK verification. |
| `fec_group_k` | `0` (disabled) | Integer `0..64` | Rejects unsupported `auto` mode. Higher K increases parity overhead for loss recovery vs throughput. |
| `active_polls` | `2` | Integer `1..16` | Warns above `6` for traffic/battery/throttling overhead. |
| `edns_payload` | `1232` | Integer `512..4096` (presets: 512, 1024, 1232, 1400, 1472, 2048, 4096) | Warns above `1472` (fragmentation risk). Not VPN tunnel MTU. |

---

## 7. Security Audit Report

- **No hardcoded credentials or private keys:** Keys generated via `openssl genpkey -algorithm X25519`; passwords generated via `openssl rand -base64`.
- **No plaintext passwords stored or passed on argv:** Passwords hashed via `openssl passwd -6 -stdin` (salted SHA-512). Optional PSK and profile-export credentials are passed via environment variables to Python, never CLI argv.
- **Strict file permissions:** Private keys (`server.key.pem`, `server.key.hex`), `users.json`, `auth-sync.json`, `state.conf`, `config.conf`, `daemon.env`, backups, checksums, and exported profiles are all `0600`; directories are `0700`.
- **Supply-chain safety:** Auto-download is disabled. `install`/`update` require an explicit local binary path, 64-hex SHA-256 match, symlink refusal, and ELF magic verification.
- **Input validation & injection defense:** Strict regex/IP/domain/date/basename validation; no `eval`; safe `awk` key=value parser (never `source`s untrusted config files); Python JSON handlers avoid string interpolation.
- **Backup/restore safety:** Strict basename validation (rejects `..` and arbitrary paths), mandatory SHA-256 sidecar check, `tar -tzf` entry validation, symlink/hardlink rejection, pre-restore safety backup, and atomic file replacement (`mktemp` + `mv -Tf`).
- **Concurrency & locking:** `flock`-backed `.hyperdns.lock` with symlink check.
- **Credential redaction:** `hd_redact_text` strips passwords, PSKs, private keys, and auth headers in logs and `--redact` diagnostics.
- **Private key non-leakage:** Verified by automated tests that `server.key.hex` never appears in text profiles, JSON exports, or diagnostics.
- **Hardened systemd template:** Includes `NoNewPrivileges=true`, `PrivateTmp=true`, `ProtectSystem=strict`, `ProtectHome=true`, `ReadWritePaths=/etc/dajohn/hyperdns`, `UMask=0077`, `MemoryMax=512M`, `CPUQuota=150%`, `LimitNOFILE=65535`.
- **Known limitation:** Authentication rate limiting, live session kicks, device limits, and bandwidth limits cannot be enforced until the genuine HyperDNS server daemon/adapter is integrated.

---

## 8. Test Report

### Automated Offline Tests Run
- `bash -n /root/coder/part3.sh` and extracted helpers (`dajohn-hyperdns`, `dajohn-status`, `dajohn-backup`, `dajohn-restore`, `dajohn-update`, `dajohn-uninstall`, `menu`): **PASS**
- `bash /root/coder/tests/hyperdns_offline.sh`: **12 / 12 test groups PASS**
  1. Syntax checks on `part3.sh` and all extracted helpers
  2. Main menu option `[12]` and conditional lifecycle hooks
  3. Missing native daemon fails closed (`install`/`start`/`restart` exit `2`, honest status)
  4. Supply-chain guard rejects non-ELF and mismatched SHA-256 binaries
  5. Provisional X25519 key generation, `0600` permissions, and preservation
  6. Zone validation, overlap detection (exact & nested), and non-destructive `dnsdist` snippet
  7. Resolver presets 1–4, weighted paths, FEC (`auto` rejected), `active_polls`, and EDNS bounds
  8. User CRUD, hashed credentials, and active `auth-sync.json` enforcement (suspend/enable/expire/delete)
  9. Client profile text/JSON export, weighted expansion (`3+3+1+2+2 = 11`), zero private-key/password leak, Omni refusal
  10. Backup, SHA-256 check, path-traversal protection, and restore round-trip
  11. Diagnostics redaction and independent uninstall (preserves backups and unrelated DNS configs)
  12. Interactive menu rendering (all 29 options + `0`) and clean exit
- Regression tests:
  - `bash /root/coder/tests/squid_proxy_offline.sh`: **19 / 19 test groups PASS**
  - `bash /root/coder/tests/release_security.sh`: **PASS** (`SUMMARY release security tests: PASS`)

### Not Tested / Blocked (Honest Disclosure)
- Live HyperDNS server installation, start, restart, reboot persistence, and `systemd` runtime enforcement (**blocked: missing genuine HyperDNS daemon**).
- End-to-end connection with the original **HyperDNS Android APK** (**blocked: APK and daemon unavailable**).
- **Omni VPN HyperDNS** compatibility (**blocked: Omni format/build unavailable**).
- Live public DNS NS delegation, real-world `dnsdist` cutover on UDP/53, FEC/packet-loss recovery, and throughput benchmarks (**blocked: missing daemon and isolated offline environment**).
- `ShellCheck` (not installed in this environment).
