# Install tailhop on Linux

Supports amd64 (`x86_64`) and arm64 (`aarch64`). You need CA certificates and
outbound internet access. Service installation also needs systemd and root or sudo.

## Install the service

```sh
curl -fsSL https://raw.githubusercontent.com/omyto/tailhop/main/install.sh | sh
```

Requires curl, awk, GNU tar, gzip, sha256sum, and standard Linux account/file tools.
The installer verifies the download, installs and starts the service, and enables it at boot.
Open the login URL it prints, if prompted. No auth key is needed for browser login.

## Install from an archive

Download the matching archive from [GitHub Releases](https://github.com/omyto/tailhop/releases).
Replace the example filename with your download:

```sh
archive=tailhop_X.Y.Z_linux_amd64.tar.gz
sha256sum "$archive"
```

Compare the checksum with the asset's SHA-256 digest on GitHub. Continue only if
it matches, then extract into a fresh directory:

```sh
mkdir tailhop-install
tar -xzf "$archive" -C tailhop-install
cd tailhop-install
sudo sh ./install.sh
```

Use `sudo sh ./install.sh --no-start` to install without starting the service.
To run directly without systemd or root, use `./tailhop` instead of the installer.
Use `./tailhop --help` for options and Ctrl-C to stop.

## Sign in and verify

If the login URL was not printed, follow the service logs:

```sh
sudo journalctl -u tailhop -f
```

Open the URL in your browser and approve the Tailscale node if required.
Keep the URL private. An already enrolled node normally needs no new login.

From an authorized Tailnet device, allow TCP 8080 through grants/ACLs and test:

```sh
curl --noproxy "" --proxy http://tailhop:8080 http://example.com/
curl --noproxy "" --proxy http://tailhop:8080 https://ifconfig.me/ip
```

Use the node's Tailnet IP if MagicDNS is unavailable. The second command should
show the public egress IP of the machine running tailhop.

## Manage and update

```sh
systemctl status tailhop
sudo systemctl restart tailhop
sudo systemctl stop tailhop
```

Repeat the installation command to update. From a newly verified archive, run
`sudo sh ./install.sh`. Existing configuration, systemd drop-ins, and state are
preserved; the binary and main service unit are replaced.

The service keeps its identity in `/var/lib/tailhop`, owned by `tailhop:tailhop`
with mode 0700. Direct execution uses absolute `$XDG_STATE_HOME/tailhop`, otherwise
`$HOME/.local/state/tailhop`. Keep the same state path when restarting or updating.
Switching between direct execution, systemd, and Docker does not migrate state.

Optional service settings use `/etc/tailhop/tailhop.env` with `KEY=value` entries;
keep it owned by root with mode 0600 and restart after changes. See
[configuration](https://github.com/omyto/tailhop/blob/main/docs/configuration.md)
for available settings.

## Uninstall

```sh
sudo systemctl disable --now tailhop
sudo rm -f /etc/systemd/system/tailhop.service /usr/local/bin/tailhop
sudo systemctl daemon-reload
```

Configuration, state, and the service account are kept. Deleting state may
require a new Tailscale enrollment.
