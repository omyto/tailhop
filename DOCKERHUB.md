# tailhop

A lightweight HTTP/HTTPS proxy that lets Tailnet devices access the internet through the machine running it. No public proxy port, privileged container, or separate Tailscale daemon is needed.

## Docker Run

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

Open it in your browser, sign in, and approve the node if required. Keep the URL private. No auth key is needed for browser login.

## Docker Compose

Save as `compose.yaml`:

```yaml
services:
  tailhop:
    image: omyto/tailhop:latest
    restart: unless-stopped
    stop_grace_period: 20s
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - state:/var/lib/tailhop

volumes:
  state:
```

Start and follow the logs:

```sh
docker compose up -d
docker compose logs -f tailhop
```

Complete browser login as above. Existing valid state normally needs no new login.

## Use the proxy

Set your app's HTTP proxy to `http://tailhop:8080`, or test from a Tailnet device:

```sh
curl --noproxy "" --proxy http://tailhop:8080 https://ifconfig.me/ip
```

Allow TCP 8080 through Tailnet grants/ACLs. Use the node's Tailnet IP if MagicDNS is unavailable. The response should show the public egress IP of the machine running tailhop.

Only public destinations on ports **80 and 443** are allowed. HTTPS passes through without TLS interception.

## Updates and state

For Compose updates:

```sh
docker compose pull
docker compose up -d
```

Keep the same Compose project and state volume to preserve the node identity. `docker compose down -v` can delete that state. Docker Run and this Compose example use separate volumes by default.

For automated enrollment with `TS_AUTHKEY` and other settings, see the [Docker guide](https://github.com/omyto/tailhop/blob/main/docs/docker.md).

[Documentation](https://github.com/omyto/tailhop) · [Configuration](https://github.com/omyto/tailhop/blob/main/docs/configuration.md) · [Security](https://github.com/omyto/tailhop/blob/main/docs/security.md)
