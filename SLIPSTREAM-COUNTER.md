# Slipstream tunnel counter

ITZDAJOHN v5.6.49 shows **Active tunnels** when Slipstream supplies a fresh count of established QUIC connections. One APK tunnel counts as one even if it opens several TCP streams. This does not identify individual phones or people. An APK that opens two tunnels counts twice.

The signed panel update does not include or replace the Slipstream server binary. A server without this telemetry still shows **Open TCP streams**, which counts individual established streams to the local proxy.

## Rust source patch

[`slipstream-quic-tunnels.patch`](slipstream-quic-tunnels.patch) targets `nightowlnerd/slipstream-rust` `v0.1.1` at commit `1a5fed71142e0994d05a06fe753330f58d459239`. In a clean checkout at that commit, run `git apply --check /path/to/slipstream-quic-tunnels.patch` before applying the patch. The patch emits only an aggregate count; it does not change the wire protocol or require APK changes.

Build and test a candidate for your server architecture before deploying it. Keep the current binary for rollback, verify the candidate checksum and manager compatibility, and schedule a Slipstream-only restart. Installing the panel update alone does not enable the new tunnel count on an unpatched server.
