# frp (Performance & Optimization Fork)

This repository is a personal fork of [fatedier/frp](https://github.com/fatedier/frp) (based on `v0.71.1`) focused on performance optimizations, low-latency UDP tunneling, and protocol enhancements. It uses identical configuration syntax and options as upstream frp, so existing configuration files work directly.

Licensed under the [Apache License, Version 2.0](https://github.com/esreddy2/frp-performance-optimized/blob/main/LICENSE).

## Highlights & Enhancements

- **True Client IP Spoofing (Linux TPROXY):** Exposes authentic remote client IP and port addresses to backend services via Linux `IP_TRANSPARENT`. See [Transparent Proxying](Transparent-Proxying).
- **RFC 9221 QUIC Datagram Relay:** Relays UDP packets as independent, out-of-order QUIC datagrams, eliminating Head-of-Line blocking. See [QUIC Datagrams](QUIC-Datagrams).
- **Per-Packet PROXY Protocol:** UDP proxies support `transport.proxyProtocolMode = "per-packet"`.
- **Wire Protocol v2 with Hardware AEAD:** Control channels support ephemeral X25519 ECDH key agreement with HKDF-SHA256 transcript binding and hardware-accelerated AES-256-GCM / XChaCha20-Poly1305 AEAD framing. See [Wire Protocol v2](Wire-Protocol-v2).
- **Zero-Allocation Latency Optimizations:** `TCP_NODELAY` across client local dials and control connections; zero-allocation v2 message dispatch table.
- **Jitter-Immune Network Deadlines:** Quarter-window `IdleReadDeadline` refresh.
- **Non-Blocking UDP Pipelines:** 1024-packet drop-on-saturation buffers; synchronous socket closure on forwarder stop.
- **Two-Phase Server Plugin Pipeline:** `NewProxyResult` with immutable 128-bit `attempt_id` correlation and a 2048-entry non-blocking `CloseProxy` FIFO. See [Server Plugins](Server-Plugins).
- **Programmatic Embedding & System CA:** `ServiceOptions.OnFirstLoginSuccess` hook; `transport.tls.useSystemCa` supported on frpc transports.

## Documentation Guides

- [Transparent Proxying](Transparent-Proxying) — Kernel setup, policy routing, and client IP spoofing.
- [QUIC Datagrams](QUIC-Datagrams) — Unordered UDP forwarding, sizing bounds, and strict mode.
- [Wire Protocol v2](Wire-Protocol-v2) — Cryptographic architecture, X25519 key exchange, and AEAD framing.
- [Server Plugins](Server-Plugins) — Two-phase admission control, attempt IDs, and lifecycle webhooks.
- [Virtual Network (TUN)](Virtual-Network) — IP-level virtual networking over TUN interfaces.
- [SSH Tunnel Gateway](SSH-Tunnel-Gateway) — Connecting via standard SSH clients.
- [Deprecations & Migration Policy](Deprecations) — API and protocol lifecycle tracking.
- [Quick Start](Quick-Start) — Minimal server/client setup.

## Configuration Compatibility

This fork maintains full configuration compatibility with upstream `fatedier/frp` (v0.71.1). Existing `.toml`, `.ini`, `.yaml`, and `.json` configuration files can be used without modification.

## Concurrency & Reliability Hardening

| Area | Challenge in Upstream FRP | Solution in This Fork |
| :--- | :--- | :--- |
| **Deadlines** | Half-window (T/2) deadline refresh collapses under scheduler jitter or GC pauses. | Quarter-window (3/4 T) refresh mathematically guarantees jitter immunity. |
| **Worker Channels** | Full channels block UDP/SUDP read workers indefinitely. | Non-blocking drop-on-saturation 1024-packet buffers (RFC 768). |
| **Socket Teardown** | Ephemeral UDP sockets lingered until 30s read timeout on forwarder stop. | Synchronous socket closure immediately unblocks kernel reads and frees ports. |
| **Timer Heaps** | Unbounded `time.After` allocations under rapid connection churn. | Stopped timers (`timer.Stop()`) prevent timer struct accumulation in GC heaps. |
| **Buffer Safety** | Frame buffer pool aliasing with asynchronous or buffered writers. | Local MTU slice allocation eliminates use-after-free and memory corruption risks. |
