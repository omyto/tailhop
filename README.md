# tailhop

tailhop is an HTTP/HTTPS forward proxy for your Tailnet. Apps configured to use
it access the internet through the machine running tailhop.

It runs as its own Tailscale node, with no separate Tailscale daemon or public
proxy port. Deploy with Docker or a native Linux binary on amd64/arm64.

## Install

### Docker

```sh
docker run -d \
  --name tailhop \
  --restart unless-stopped \
  --stop-timeout 20 \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -v tailhop-state:/var/lib/tailhop \
  omyto/tailhop:latest
```

Get the login URL:

```sh
docker logs -f tailhop
```

Open the URL in your browser, sign in, and approve the node if required. Keep the
URL private. No auth key is needed for browser login.

Keep the `tailhop-state` volume to preserve the node identity across restarts
and container replacement.

### Linux

On Linux with systemd, install and start the service:

```sh
curl -fsSL https://raw.githubusercontent.com/omyto/tailhop/main/install.sh | sh
```

Requires root or sudo, curl, CA certificates, and standard Linux utilities.
Open the login URL printed by the installer, if prompted.

See [Linux installation](INSTALL.md) for prerequisites, manual installation,
and service management.

## Use

From a device on your Tailnet, set your app's HTTP proxy to
`http://tailhop:8080`. Allow that device to reach TCP port 8080 through your
Tailnet grants/ACLs. Use tailhop's Tailnet IP if MagicDNS is unavailable.

Test HTTP and HTTPS:

```sh
curl --noproxy "" --proxy http://tailhop:8080 http://example.com/
curl --noproxy "" --proxy http://tailhop:8080 https://ifconfig.me/ip
```

The second command should show the public egress IP of the tailhop machine.
Apps must explicitly use the proxy; other device traffic is unaffected.

Only public destinations on ports **80 and 443** are allowed. HTTPS passes
through without TLS interception. There is no proxy username/password;
Tailnet grants/ACLs control access.

For more options, see [configuration](docs/configuration.md),
[Docker and Compose](docs/docker.md), and [security](docs/security.md).

Licensed under [MIT](LICENSE). See [third-party licenses](THIRD_PARTY_NOTICES).
