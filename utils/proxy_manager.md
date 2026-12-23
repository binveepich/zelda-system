# `utils/proxy_manager` — Architecture Specification

> **Subsystem**: Shared Utilities & Persistence | **Scale**: Large (Core Subsystem) | **Baseline**: `Build b421` | **Mode**: `PURE-ARCHITECTURE` (0 executable code)

## 1. Purpose & Responsibility
 Proxy storage, universal 6-format line parser, lazy bounded-parallel AutoProtocol probing, and fail-closed aiohttp/curl_cffi proxy isolation.  File ownership: - `config/proxies.txt`: human-editable source of truth (1 proxy per line + # comments) - `data/proxy_state.json`: runtime metadata (status, last_check, latency_ms, detected_protocol, detected_at, enabled, assigned_to, legacy_id_aliases)

## 2. Design Invariants & Contracts
- Parses 6 proxy text formats (`host:port`, `user:pass@host:port`, `host:port@user:pass`, `host:port:user:pass`, `user:pass:host:port`, `protocol://...`) with `#` comments.
- `AutoProtocol` probes schemes in order `socks5 -> http -> socks4` when omitted.
- Decouples runtime health telemetry (`data/proxy_state.json`) from editable `config/proxies.txt`.

## 3. Key Constants & Thresholds
| Constant | Spec Value |
| :--- | :--- |
| `DEFAULT_PROXY_TYPE` | `'socks5'` |
| `AUTO_PROTOCOL` | `'auto'` |
| `AUTO_PROTOCOL_TIMEOUT_SECONDS` | `2.8` |
| `AUTO_PROTOCOL_CONCURRENCY` | `10` |

## 4. Public Interface Contract (Declarative Signatures)
### Class `ProxyConfigurationError`
Raised when an account proxy is configured but cannot be safely initialized.

### Module-Level Functions
| Signature | Role |
| :--- | :--- |
| `make_proxy_id(host, port, username, password, protocol)` | Return deterministic `px_<8-hex>` ID for a normalized proxy entry. |
| `parse_proxy_line(line)` | Parse a single proxy line in any of the 6 universal formats.  Supported formats: 1. `host:port` 2. `user:pass@host:port` 3. `host:port@user:pass` 4. `user:pass:host:port` 5. `host:port:user:pass` 6. `protocol://...` (`http`, `https`, `socks4`, `socks5`, `socks5h`) with `host:port`, `user:pass@host:p |
| `format_proxy_line(proxy_dict)` | Serialize a proxy dict back to a clean canonical line for `config/proxies.txt`. |
| `load_proxy_state()` | Load runtime proxy metadata & protocol cache from `data/proxy_state.json`. |
| `save_proxy_state(state_data)` | Atomically persist runtime proxy metadata to `data/proxy_state.json`. |
| `load_proxies()` | Load proxies from `config/proxies.txt` overlaid with `data/proxy_state.json`. |
| `save_proxies(proxies)` | Persist proxy lines to `config/proxies.txt` and metadata to `data/proxy_state.json`. |
| `load_accounts()` | — |
| `save_accounts(accounts)` | — |
| `build_proxy_url(proxy_dict, include_auth)` | — |
| `get_proxy_auth(proxy_dict)` | — |
| `get_proxy_by_id(proxy_id)` | — |
| `protocol_is_resolved(proxy_dict)` | True when `proxy_dict` has a concrete protocol (explicit scheme or a fresh AutoProtocol result). |
| `proxies_file_has_entries()` | Return True when config/proxies.txt lists at least one proxy line (comments and blanks ignored).  Raises `OSError` or `UnicodeDecodeError` when the file exists but cannot be read, so callers can fail closed instead of treating an unreadable list as "no proxies". |
| `proxies_signature()` | Cheap change token (mtime and size) for proxies.txt and proxy_state.json. |
| `resolve_account_proxy(account)` | Resolve an account's configured proxy synchronously with strict fail-closed enforcement.  Raises `ProxyConfigurationError` if: - `account["proxy_id"]` is configured (non-empty and not `"direct"`/`"none"`) but missing or disabled in `config/proxies.txt`. - The proxy has unresolved `auto` protocol (pr |
| `bulk_import(text)` | — |
| `async resolve_proxy_protocol(proxy_dict, force_probe, timeout, probe_fn)` | Resolve concrete protocol for `proxy_dict` using lazy AutoProtocol probing.  - Explicit scheme (`http`, `https`, `socks4`, `socks5`, `socks5h`): returns immediately with ZERO probing. - Schemeless (`auto`): checks cached `detected_protocol` (7-day TTL) unless `force_probe=True`; otherwise probes `so |
| `async resolve_account_proxies_async(accounts, max_concurrency, timeout, probe_fn)` | Lazily probe ONLY uncached `auto` proxies assigned to enabled accounts (bounded parallel). |
| `async test_proxy(proxy_dict, timeout, probe_fn)` | — |
| `async test_all_proxies(max_concurrency, timeout, probe_fn)` | — |
| `auto_assign()` | — |
| `remove_proxy(proxy_id)` | — |
| `remove_all_proxies()` | — |

## 5. Dependencies & Collaborators
- **Internal Modules**: [`core.state`](../core/state.md), [`utils.atomic_io`](atomic_io.md)

## 6. Architectural Cross-References
- [Proxy Format Specification](../config/proxies_format.md)
- [Subsystem Index (`utils/`)](README.md)
- [arc42 Building Block View](../architecture/arc42/05-building-block-view.md)
- [Repository Architecture Index](../architecture/README.md)
