# Per-user MasterDNS profiles

Open **DNS Tunnel Manager → 27** on a VPS with healthy Parallel DNS and MasterDNS using AES-256-GCM. Choose the profile your app supports:

| Profile | Client settings |
| --- | --- |
| MasterDNS-only (SOCKS5) | Use MasterDNS in SOCKS5 mode. There is no SSH login. The shared MasterDNS profile must also use SOCKS5. |
| MasterDNS + SSH (TCP) | Use an app that supports MasterDNS in TCP mode with SSH. Verify the SSH host key and use an existing panel SSH username and password. The profile name does not create or restrict an SSH login. |

1. Choose **Create profile**, select the mode, and enter a name such as `alice`. Names use 1–24 lowercase letters, digits and internal hyphens. Both modes can use the same name. Enter **Days active** (1–3650), or leave it blank for no expiry. Press `y` to confirm, or Enter to cancel at the confirmation prompt.
2. Choose **Show and export client settings** and select the mode in an interactive terminal. Copy the displayed domain, protocol, encryption method and key into the app, or import the saved root-only TOML. Share the key or TOML only with that user. SSH credentials are not exported.
3. Choose **Delete profile** and select the mode to revoke just that profile. This does not delete any SSH login. Recreating the profile issues a new tunnel key.

With `m.example.org` as the MasterDNS domain, `alice` uses `alice.md-accounts.m.example.org` for SOCKS5 and `ssh-over-masterdns-account-alice.md-accounts.m.example.org` for SSH. Both use DNS over UDP/53. The existing delegation covers these subdomains; no new Cloudflare records are needed. For a standalone MasterDNS TCP client, connect your SSH client to the local listener (`LISTEN_IP` and `LISTEN_PORT` in the TOML), not to the DNS port. A SOCKS5-only app cannot use the SSH profile.

Each profile has its own backend process, loopback port and tunnel key. Creation and deletion briefly restart the shared DNS frontend but do not restart the other tunnel backends. Remove per-user profiles before changing the parent MasterDNS domain. Revoking a profile does not affect the shared profile or the other per-user profiles.

**List profiles** shows the expiry in UTC, or `Never` for profiles without a deadline. The panel watchdog checks every three minutes and stops and disables only the expired backend. An expired profile also cannot start again or be exported. Its files are kept until you delete the profile; expiring it does not restart the shared frontend or change an SSH login. Existing profiles without an expiry keep working unchanged.

The CLI is `dajohn-dns-tunnel masterdns-account list`, `dajohn-dns-tunnel masterdns-account create <name> [socks|ssh] [days]`, or `dajohn-dns-tunnel masterdns-account <export|delete> <name> [socks|ssh]`. Omit the mode for SOCKS5, but include it before a day count. To check and stop due profiles immediately, run `dajohn-dns-tunnel masterdns-account expire-due`. Encrypted backups include profile files; Parallel restores require those files and the service template to match the live VPS so an older backup does not revive a revoked profile.
