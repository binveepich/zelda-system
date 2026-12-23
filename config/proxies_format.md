# `config/proxies` — Text Format & AutoProtocol Specification

Line-delimited plain-text pool (`#` starts a comment line). One proxy entry per non-empty line.

## Supported Entry Forms
1. `host:port`
2. `user:pass@host:port` (documentation form only)
3. `host:port@user:pass` (documentation form only)
4. `host:port:user:pass`
5. `user:pass:host:port`
6. Explicit scheme prefix: `http`, `https`, `socks4`, `socks5`, `socks5h`

## AutoProtocol Probing
When a line omits an explicit scheme, [`utils/proxy_manager`](../utils/proxy_manager.md) probes in deterministic order:
`socks5` → `http` → `socks4`.

## State Separation
Health telemetry, latency, failure counters, and resolved protocol live in `data/proxy_state.json`, keeping the editable pool file clean.
