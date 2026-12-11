# Per-user Slipstream profiles

Open **DNS Tunnel Manager → 28** on a VPS with healthy Parallel DNS and a working, delegated plain Slipstream domain. Create profiles independently for the same account name, using 1–24 lowercase letters, digits and internal hyphens.

| Profile | Client settings |
| --- | --- |
| Plain Slipstream | Use plain Slipstream mode. There is no login; anyone who knows the hostname can use it. |
| Slipstream + SSH | Use a client that supports SSH over Slipstream. Verify the SSH host key and use your existing panel SSH username and password. The profile is not restricted to one SSH username. |
| Slipstream + SOCKS5 | Use a client that supports SOCKS5 username/password authentication over Slipstream. Each profile gets its own generated password and loopback proxy. This mode needs the panel's Xray binary. |

1. **Create profile** with the mode your app supports. You can create all three modes for the same name and set their lifetimes independently. At **Days active**, enter `1–3650`, or press Enter for no expiry. Press `y` to confirm creation or deletion, or Enter to cancel at the confirmation prompt.
2. Choose **Show and export client settings** for that name and mode in an interactive terminal. Copy the displayed **Tunnel domain** into the app or share the saved root-only file securely. All modes use DNS on UDP/53. Both outputs include the public Slipstream TLS certificate, not the private key. The SOCKS5 profile also shows its dedicated username and password.
3. **Delete profile** to revoke that endpoint without changing other profiles or deleting any SSH login. Recreating it issues a fresh hostname and, for SOCKS5, a fresh password. `Running` in the profile list means the backend is running, not that a phone is connected.

The panel generates short names such as `k7q2mx4a.0.slip.example.org` under your existing plain Slipstream delegation. Slipstream's handshake needs the full tunnel hostname to be at most 33 characters, so the parent domain must be at most 22 characters. The account name does not affect that length. No per-user Cloudflare record is needed. Option 26 is only for shared profiles, which need their own delegated hostnames. You do not need to configure option 26 before using option 28. Remove per-user profiles before changing the plain Slipstream domain.

If an older profile is marked `Recreate`, its hostname is too long to connect. Delete and recreate it, then import the new hostname and certificate along with the new password for SOCKS5. This does not change the other profiles.

**List profiles** shows each expiry in UTC, or `Never` if none is set. The watchdog checks every three minutes and stops only the expired profile and its dedicated SOCKS5 proxy, if it has one. Expired profiles cannot be started or exported, and their files stay in place until you delete them. Expiry does not restart the DNS frontend or change any SSH login. Existing profiles without an expiry remain unchanged.

Creation and deletion briefly restart the shared DNS frontend, not the other tunnel backends. Keep UDP ports `15500–15563` blocked from external access, especially with the C Slipstream server, which has no loopback bind flag. Do not expose the dedicated SOCKS5 TCP ports (`15600–15663`) publicly.

The CLI is `dajohn-dns-tunnel slipstream-account list`, `dajohn-dns-tunnel slipstream-account create <plain|ssh|socks> <name> [days]`, or `dajohn-dns-tunnel slipstream-account <export|delete> <plain|ssh|socks> <name>`. To stop due profiles immediately, run `dajohn-dns-tunnel slipstream-account expire-due`. Account files are included in encrypted backups. Parallel restores require the account files and templates to match the live VPS so a deleted profile is not revived by an older backup.
