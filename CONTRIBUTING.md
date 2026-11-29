# Contributing

Keep changes focused and preserve the [design boundaries](SPEC.md). Include
regression tests for behavior changes and report the checks you ran.

## Build and test

Use the Go toolchain pinned in `mise.toml`:

```sh
mise trust
mise install
mise exec -- go build ./cmd/tailhop
mise exec -- gofmt -l cmd internal
mise exec -- go vet ./...
mise exec -- go test ./...
mise exec -- go test -race ./...
python3 -m unittest discover -s .github/scripts -p 'test_*.py'
```

Race tests need CGO and a C compiler. Distribution tests need GNU tools, including
`install`, `tar`, and `sha256sum`, as used by Linux CI. Go tests use local fixtures
and need no Tailnet credentials after dependencies are downloaded.

For a source Docker build:

```sh
docker compose -f compose.yaml up --build -d
docker compose -f compose.yaml logs -f tailhop
```

Changes to destination policy, headers, streaming, CONNECT, cancellation, or
shutdown need focused tests. Keep resolvers and dialers replaceable in tests;
do not weaken production policy. CI runs three fuzz targets and
[govulncheck](https://go.dev/doc/security/vuln/) for Linux amd64/arm64.

## Release

- Keep the Go versions in `mise.toml`, `go.mod`, and `Dockerfile` aligned.
- Set repository variable `DOCKERHUB_USERNAME` and secret `DOCKERHUB_TOKEN` for
  Docker publishing. Never commit credentials or pass them as build arguments.
- Create a new stable `vMAJOR.MINOR.PATCH` tag. Do not move or recreate published
  tags. Workflows reject tags below the highest stable tag, even if that tag has
  no published GitHub Release. Rerunning the highest tag is allowed.
- Release sequentially and wait for both workflows to finish before the next tag.
  The tag guard is a snapshot check; historical runs may lack it.
- Both workflows require CI checks on the exact payload commit before publishing
  images or attaching release assets. Failures, skipped gates, or cancellation
  block publication.
- Docker publishes a versioned image and `latest`. Linux binaries are attached to
  a draft GitHub Release; review and publish it manually. For a manual rebuild,
  run the Linux binaries workflow with the highest stable tag as `release_tag`.

Before announcing a release, verify both architectures using the
[Docker checks](docs/docker.md#manual-verification) and
[Linux guide](INSTALL.md#sign-in-and-verify): enrollment, forwarding, ACLs,
persistent identity, state permissions, and clean shutdown. Cross-compilation
and unit tests do not establish runtime compatibility.

Release builds embed their tag and commit; `tailhop --version` identifies the
binary. Keep [license links](THIRD_PARTY_NOTICES) current when dependencies change.
