# Slipstream dashboard status

ITZDAJOHN v5.6.50 shows **Slipstream: Running** when it detects at least one established QUIC tunnel. It does not show a count of tunnels, streams, or phones.

Without fresh QUIC telemetry, the dashboard uses established TCP connections to the local proxy to detect activity. This fallback cannot detect an idle tunnel with no open streams. The signed panel update does not include or replace the Slipstream server binary.

## Rust source patch

[`slipstream-quic-tunnels.patch`](slipstream-quic-tunnels.patch) targets `nightowlnerd/slipstream-rust` `v0.1.1` at commit `1a5fed71142e0994d05a06fe753330f58d459239`. In a clean checkout at that commit, run `git apply --check /path/to/slipstream-quic-tunnels.patch` before applying the patch. The patch emits only an aggregate count; it does not change the wire protocol or require APK changes.

Build and test a candidate for your server architecture before deploying it. Keep the current binary for rollback, verify the candidate checksum and manager compatibility, and schedule a Slipstream-only restart. Installing the panel update alone does not add QUIC telemetry to an unpatched server.
