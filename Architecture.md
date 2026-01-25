# Architecture

This page explains how the core Rust library is organized and how telemetry flows through it.

## Core modules
- `src/config.rs`: schema-driven config, global limits, DataType/DataEndpoint enums.
- `src/telemetry_packet.rs`: TelemetryPacket and packet header/payload helpers.
- `src/serialize.rs`: wire format encoder/decoder, optional compression, and packet hashing.
- `src/router.rs`: Router, queues, local handlers, relay behavior, and LinkId support.
- `src/relay.rs`: relay helper for bridging multiple routers/links.
- `src/queue.rs`: bounded queue implementation used by router and relay.
- `src/c_api.rs`: C ABI surface and opaque types.
- `src/python_api.rs`: Python module glue (pyo3).

## Packet model
A TelemetryPacket consists of:
- DataType (schema-defined type)
- Endpoints (schema-defined destinations)
- Sender (DEVICE_IDENTIFIER)
- Timestamp (ms)
- Payload (bytes; optional compression at wire level)

Serialization happens in `src/serialize.rs`. The wire format uses a compact header with a bitmap and ULEB128 lengths, plus optional compression for sender and payload (feature `compression`).

## Router model
The router is the primary API for logging and receiving telemetry.

Key concepts:
- RouterMode::Sink: only dispatch to local endpoints.
- RouterMode::Relay: dispatch locally and re-broadcast when remote endpoints exist.
- LinkId: tags ingress/egress links so relay code can avoid echoing back on the same link.
- Deduplication: a recent-id cache drops duplicate packets to prevent loops.
- Queues: RX and TX queues are bounded and can grow up to configured limits.

Router flow:
1) You log or inject a packet into the router.
2) Router dispatches to local handlers (per endpoint).
3) If in relay mode, the router forwards to the transmit function for remote delivery.

## Schema generation
The telemetry schema is stored in `telemetry_config.json` and expanded via the `define_telemetry_schema!` macro in `src/config.rs`. At build time, `build.rs` parses the schema and generates:
- `C-Headers/sedsprintf.h` (C enums and API definitions)
- `python-files/sedsprintf_rs/sedsprintf_rs.pyi` (Python enums and type hints)

Any system using this library should share the exact same schema to avoid undefined behavior in decoding.
