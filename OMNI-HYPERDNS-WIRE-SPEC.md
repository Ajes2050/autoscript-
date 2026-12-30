# Omni-HyperDNS v1 (`omni-hyperdns-v1`) — Wire Protocol Specification for OmniVPN

> **Important:** This is ITZDAJOHN's custom, open, working DNS-tunnel protocol
> built specifically for **OmniVPN** and **ITZDAJOHN VPN**. It reuses the exact
> `ClientConfig` JSON field names (`server_public_key_hex`, `psk_hex`, `username`,
> `password`, `paths` `<resolver_ip>:53|<zone_domain>`, `fec_group_k`,
> `active_polls`, `idle_polls`, `intercept_local_dns`, `edns_payload`), **but is
> NOT wire-compatible with the unmodified third-party `HyperDNS Tunnel.apk`.**

Reference implementation (server + client + E2E test): [omni-hyperdns/](omni-hyperdns/)

## 1. DNS Transport Layer

- **Queries:** RFC 1035 single-question (`QDCOUNT=1`), `RD=1`, `QTYPE=TXT (16)` or `NULL (10)`, optional EDNS0 `OPT (41)` pseudo-record (`512..65535`, default `1232`).
- **QNAME Encoding:** Lowercase RFC 4648 base32 **without padding** (`a-z2-7`), split into ≤63-char labels, suffixed with `.<zone_domain>`.
- **Responses:**
  - `TXT (16)`: standard base64 encoded payload split into ≤255-byte character strings.
  - `NULL (10)`: raw binary payload bytes.
  - Non-matching zone / bad magic / wrong version: `RCODE=5 (REFUSED)`.
- **Fragmentation Envelope (`TypeFrag = 0x04`):**
  When raw message length exceeds safe single-QNAME capacity (`min(110, floor((250 - len(zone) - 5) * 5 / 8) - 8)`):
  ```
  [magic: "OH" (2B)][ver: 0x01 (1B)][type: 0x04 (1B)][msg_id: uint16 BE][idx: uint8][total: uint8][chunk...]
  ```
  Intermediate fragments return `[magic "OH"][0x01][0x04][0x01]`. The final fragment triggers message handling and returns the real response.

## 2. Cryptographic Layer

- **Key Exchange:** X25519 (RFC 7748). Server has static 32-byte key (`server_public_key_hex`). Client generates a **fresh ephemeral X25519 keypair per handshake** for forward secrecy.
- **Shared Secret:** `shared = X25519(client_eph_priv, server_static_pub)` (32 bytes).
- **KDF:** HKDF-SHA256 → 32-byte ChaCha20-Poly1305 keys:
  - Handshake key: `salt = client_eph_pub (32B)`, `info = "omni-hyperdns-v1-hs-auth"`
  - Client → Server key: `salt = conn_id (8B)`, `info = "omni-hyperdns-v1-session-c2s"`
  - Server → Client key: `salt = conn_id (8B)`, `info = "omni-hyperdns-v1-session-s2c"`
- **Cipher:** `ChaCha20-Poly1305` (RFC 8439, 12-byte nonce, 16-byte tag).
- **Session Data Nonce (12 bytes):** `[direction (1B: 0x01 C2S / 0x02 S2C)][lane_id (1B: 0..71)][0x00, 0x00 (2B)][seq: uint64 BE (8B)]`.
- **Replay Protection:** Sliding 64-packet bitmap window per `(session, lane)`.

## 3. Message Formats

### `ClientHello` (`type = 0x01`)
```
[ "OH" (2B) ][ 0x01 (1B) ][ 0x01 (1B) ][ client_eph_pub (32B) ][ nonce (12B) ][ AEAD(hs_key, nonce, aad=raw[0:36], json_req) ]
```
Plaintext JSON:
```json
{"username":"user1","password":"...","psk_hex":"","fec_group_k":0,"edns_payload":1232,"active_polls":2}
```
*(Omit `username` to authenticate with global server `psk_hex` only.)*

### `ServerHello` (`type = 0x02`)
```
[ "OH" (2B) ][ 0x01 (1B) ][ 0x02 (1B) ][ nonce (12B) ][ AEAD(hs_key, nonce, aad=raw[0:4], json_resp) ]
```
Success JSON:
```json
{
  "ok": true,
  "conn_id": "16-hex-chars",
  "assigned_ip": "10.244.0.2",
  "gateway_ip": "10.244.0.1",
  "mtu": 1280,
  "edns_payload": 1232,
  "lanes": 72,
  "best_qname_codec": "Base32",
  "best_rdata_codec": "TxtBase64"
}
```
Failure JSON: `{"ok": false, "error": "..."}`

### `Data` / `Poll` (`type = 0x03`, 22-byte header)
```
[ "OH" (2B) ][ 0x01 (1B) ][ 0x03 (1B) ][ conn_id (8B) ][ lane_id (1B: 0..71) ][ flags (1B) ][ seq (8B BE) ][ AEAD(dir_key, nonce, aad=raw[0:22], payload) ]
```
Flags: `bit0=COMPRESSED`, `bit1=XOR_FEC_PARITY`, `bit2=DATAGRAM`, `bit3=POLL`.

## 4. Account Auth & Live Enforcement

- User passwords are verified with **Argon2id** (`$argon2id$v=19$m=65536,t=2,p=1$...`), constant-time compare.
- Optional per-user PSK verified by SHA-256 fingerprint, constant-time compare.
- `users.json` reloads automatically on mtime change; expired or suspended users are rejected at handshake **and** evicted from active sessions without restarting the server.
- Failed handshakes are rate-limited per source IP (20/min).

## 5. XOR FEC Helpers

Given `K` zero-padded shards, `parity[i] = shard_0[i] ^ ... ^ shard_{K-1}[i]`. Any single dropped shard is recovered via `XOR` of the remaining `K-1` shards and `parity`.
