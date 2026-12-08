# MasterDNS-only accounts

Use **DNS Tunnel Manager → 27** on a VPS with healthy Parallel DNS and a working MasterDNS SOCKS5 profile using AES-256-GCM. There is no SSH login and no change to the existing shared MasterDNS profile.

1. Choose **Create account** and enter a name such as `alice`. Names use 1–24 lowercase letters, digits and internal hyphens.
2. Choose **Show and export client settings** in an interactive terminal. Copy the displayed domain, protocol, encryption method and key into the app, or import the saved root-only TOML. Share the key or TOML only with that user.
3. Choose **Delete account** to stop its backend and revoke access with that profile. Recreating the same name issues a new key.

With `m.example.org` as the MasterDNS domain, `alice` uses `alice.md-accounts.m.example.org`. The existing delegation covers these subdomains, so there is no new Cloudflare record per user. The app still uses MasterDNS in SOCKS5 mode on UDP/53.

Each account has one backend process, a separate loopback port and a separate tunnel key. Create and delete briefly restart the shared DNS frontend; they do not restart the existing tunnel backends. Remove accounts before changing their parent MasterDNS domain.

Only distribute per-user profiles if you need per-user revocation. Deleting an account does not invalidate the original shared key or other accounts. Encrypted panel backups include the account files. Parallel restores require the account files and unit template to match the live VPS, so restoring an old backup does not silently reinstate a deleted account.
