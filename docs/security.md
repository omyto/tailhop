# Security and limitations

tailhop provides public internet access for trusted Tailnet peers. It is not a
complete SSRF defense, content filter, or whole-device exit node.

## Inbound authorization

Restrict Tailnet grants/ACLs to intended peers on the proxy port (8080 by default).
There is no additional proxy password or per-user authorization. Connections arrive
through tsnet; no public proxy port is needed.

## Outbound destinations

HTTP and CONNECT allow only public IPs on ports 80 and 443. Each new connection
filters DNS results and dials a validated numeric IP without resolving again.
Private, loopback, link-local, CGNAT, metadata, and other special-use ranges are
blocked; see the [policy implementation](../internal/proxy/policy.go).

A public service can relay traffic elsewhere, and host routing can send nominally
public IPs to internal services. Apply host/network egress controls as needed.
CONNECT carries arbitrary TCP bytes on allowed ports without protocol inspection.
Ordinary HTTP is plaintext on the internet leg; HTTPS retains client-to-origin TLS.

## Secrets and state

Keep browser login URLs, auth keys, state, and state backups private. State
contains node credentials: retain it across updates with mode 0700 and ownership
matching the runtime user. Never run two nodes with the same identity.

CLI keys can appear in history and process listings; environment values are
visible to privileged operators. Remove enrollment keys after use and restart
native processes or recreate containers. A container restart does not clear its
saved environment. See [Docker enrollment](docker.md#automated-enrollment-with-ts_authkey).

## Resource exhaustion

One peer can consume the global connection limit. Inactivity timeouts do not
limit active transfer duration, bandwidth, or total memory/CPU use. Restrict access
and apply deployment resource limits for your workload.

## Verification

Unit tests do not establish live enrollment, ACL enforcement, egress routing, or
runtime permissions. Verify the actual deployment using the [Docker checks](docker.md#manual-verification)
or [Linux guide](../INSTALL.md#sign-in-and-verify).
