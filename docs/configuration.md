# Configuration

Defaults need no configuration file. Settings follow this order:

```text
CLI flags > non-empty environment variables > defaults
```

| Flag | Environment | Default | Meaning |
| --- | --- | --- | --- |
| `--hostname` | `TS_HOSTNAME` | `tailhop` | DNS label, 1–63 ASCII letters, digits, or hyphens; no leading/trailing hyphen. |
| `--port` | `PROXY_PORT` | `8080` | Tailnet listening port, 1–65535. |
| `--state-dir` | `TS_STATE_DIR` | XDG/home path below | Private, writable node state directory. |
| `--log-level` | `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, or `error`. |
| `--max-clients` | `MAX_CLIENTS` | `100` | Positive global inbound TCP connection limit. |
| `--idle-timeout` | `IDLE_TIMEOUT` | `10m` | Positive Go duration, such as `30s`, `10m`, or `2h`. |
| `--auth-key` | `TS_AUTHKEY` | empty | Optional enrollment key; otherwise use browser login. |

```sh
./tailhop --hostname=tailhop-home --max-clients=200 --idle-timeout=15m
```

`--help` lists options; `--version` prints the version, commit, and Go toolchain.
Both exit without starting the node. Invalid settings fail before startup.
Tailhop does not load `.env` files; Compose and systemd supply environment values.

Auth keys fall back from `--auth-key` to `TS_AUTHKEY`, then legacy `TS_AUTH_KEY`.
Explicit `--auth-key=` disables those two environment fallbacks, but not other
Tailscale credential mechanisms. See [secrets and state](security.md#secrets-and-state).

## State directory

Direct execution uses absolute `$XDG_STATE_HOME/tailhop`, otherwise
`$HOME/.local/state/tailhop`. A flag or environment override takes precedence.
The Docker image defaults to `/var/lib/tailhop`; the systemd unit fixes that path
with a CLI flag, so `TS_STATE_DIR` cannot override it.

Keep state private (0700) and persistent. No automatic migration occurs. Existing
users of `/var/lib/tailhop` must keep that path explicitly when running directly.

## Limits and timeouts

`MAX_CLIENTS` includes keep-alive, active HTTP, pending CONNECT dials, and tunnels.
Excess connections close without an HTTP response. It is a global limit, so one
peer can occupy all slots.

Traffic in either direction resets `IDLE_TIMEOUT`. Active streams can continue
indefinitely; inactive connections close and may leave a truncated response.

| Operation | Timeout |
| --- | --- |
| Client request headers | 10 seconds; 32 KiB configured header limit |
| DNS and outbound dial attempts together | 10 seconds |
| Upstream HTTP response headers | 30 seconds; 32 KiB limit |
| Idle pooled upstream connection | 60 seconds |
| Graceful shutdown after SIGINT/SIGTERM | 10 seconds, then force close |

Destination ports stay fixed at 80 and 443. Outbound traffic uses the host route
and ignores `HTTP_PROXY`/`HTTPS_PROXY`. See [destination policy](security.md#outbound-destinations).

## Logging

JSON logs identify source IP, destination host, status, and duration. Request bodies,
URL queries, auth keys, and proxy credentials are omitted or redacted.
Enrollment messages and `tailnet ready` remain visible even at `warn` or `error`.
`proxy listening` alone does not confirm completed Tailnet enrollment.

See [Docker](docker.md) or [Linux installation](../INSTALL.md) for deployment examples.
