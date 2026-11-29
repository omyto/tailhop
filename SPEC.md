# tailhop design

tailhop is a small HTTP/HTTPS forward proxy for Tailnet peers. This document
summarizes its design boundaries; usage and configuration live in the linked guides.

## Traffic flow

```text
Tailnet client → tsnet listener → HTTP proxy → host network → public internet
```

The only inbound listener belongs to `tsnet`. Outbound connections use the
host/container's normal network stack and route. The proxy does not use
`tsnet.Dial`, inherit upstream proxy environment variables, or route all device traffic.

## Proxy behavior

- HTTP uses absolute-form URLs. Methods, bodies, status, and end-to-end headers
  stream through without buffering complete transfers or following redirects.
- HTTPS uses CONNECT, with the upstream connected before returning success.
  Tunnels preserve buffered client bytes and TCP half-close where supported.
- Hop-by-hop headers, proxy credentials, and trailers are stripped from HTTP.
- Destinations must be public IPs on ports 80 or 443. Every new outbound dial
  validates DNS results and connects to a vetted numeric IP without resolving again.
- Tailnet grants/ACLs control inbound access. There is no proxy password or
  per-client quota. Port restrictions do not inspect tunneled protocols.

## Connection lifecycle

A global limit counts all admitted inbound connections, including keep-alive,
streams, pending CONNECT requests, and tunnels. Excess connections close promptly.
Traffic in either direction resets inactivity; inactive connections close.

SIGINT/SIGTERM stop admission, cancel pending CONNECT dials, and give existing
streams and tracked tunnels a bounded drain period before closing them.
Persisted private state preserves the Tailscale node identity across restarts.
Logs omit request bodies, URL queries, auth keys, and proxy credentials.
Treat enrollment URLs as secrets.

## Scope and references

Supported deployments are Docker and native Linux on amd64/arm64.
Native service installation uses systemd.
SOCKS, UDP/QUIC, TLS interception, Upgrade/WebSocket forwarding, private-network
access, and whole-device routing are outside the current scope.

- [Configuration and timeouts](docs/configuration.md)
- [Security boundaries](docs/security.md)
- [Docker deployment](docs/docker.md) and [Linux installation](INSTALL.md)
- [Build, tests, and contribution guidance](CONTRIBUTING.md)
