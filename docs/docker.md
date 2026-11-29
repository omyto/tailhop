# Docker deployment

Use [omyto/tailhop](https://hub.docker.com/r/omyto/tailhop) on Linux amd64/arm64.
For `docker run`, follow the [README](../README.md#docker).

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

```sh
docker compose config --quiet
docker compose up -d
docker compose logs -f tailhop
```

Open the login URL, sign in, and approve the node if required. Keep the URL private.
Existing valid state normally needs no new login. In a source checkout, use
`docker compose -f compose.release.yaml` for the prebuilt image; `compose.yaml`
builds from source.

## Configuration

Add CLI flags through the service's `command`, for example:

```yaml
    command: ["--hostname=tailhop-home", "--max-clients=200"]
```

See [configuration](configuration.md) for all options. The image runs as
UID/GID 10001:10001 and keeps state in `/var/lib/tailhop`. If using a bind mount,
create its directory with that ownership and mode 0700 before starting.
No published port, privileged mode, or TUN device is needed.

## Automated enrollment with TS_AUTHKEY

For automation, add this under the service and supply `TS_AUTHKEY` through your
deployment environment or a private `.env` file:

```yaml
    environment:
      TS_AUTHKEY: ${TS_AUTHKEY:?Set TS_AUTHKEY for enrollment}
```

After enrollment, remove the key mapping and its source, then recreate the
container with the same volume:

```sh
docker compose up -d --force-recreate
```

A restart alone does not clear the container's saved environment. Docker
administrators can inspect keys. Use `docker compose config --quiet` to avoid
printing resolved values. Tailhop itself does not load `.env` files.

## Updates and state

Use an explicit published image tag for predictable deployments. To update:

```sh
docker compose pull
docker compose up -d --force-recreate
```

Keep the same Compose project and volume. Docker Run's `tailhop-state` volume
is separate from this example's project-scoped volume; switching deployment
methods does not migrate state. Never share one identity between running nodes.
`docker compose down` keeps state; `docker compose down -v` can delete it.

## Manual verification

From a Tailnet device allowed to reach TCP 8080:

```sh
curl --noproxy "" --proxy http://tailhop:8080 http://example.com/
curl --noproxy "" --proxy http://tailhop:8080 https://ifconfig.me/ip
# Expected: HTTP 403
curl --noproxy "" -i --proxy http://tailhop:8080 http://127.0.0.1/
```

Use the Tailnet IP if MagicDNS is unavailable. Check that the reported egress IP
matches the host/container route, unauthorized peers are denied, identity survives
a keyless restart, and shutdown completes cleanly. A running container alone does
not prove Tailnet readiness. See [security](security.md).
