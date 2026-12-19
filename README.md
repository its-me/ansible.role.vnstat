# ansible role vnstat

Installs and configures the vnStat network traffic monitor on Debian.

## What it does

- Installs `vnstat` through the `apt` role.
- Sets the values of `vnstat_config` in `/etc/vnstat.conf`, replacing the commented defaults in place, and restarts the daemon after a change.
- Enables and starts the `vnstat` daemon, which adds the host's interfaces to its database on the first start.

## Requirements

- `apt` role

## Variables

| Variable | Default | Description |
|---|---|---|
| `vnstat_service` | `true` | Enable, start and restart the daemon |
| `vnstat_packages` | `['vnstat']` | Packages to install |
| `vnstat_config_file` | `/etc/vnstat.conf` | Configuration file |
| `vnstat_config` | `{}` | Settings to set; strings are written quoted, numbers as they are |

## Usage

```yaml
vnstat_config:
  Interface: eth0
  UnitMode: 1
  MonthRotate: 5
```

See `man vnstat.conf` for the settings.

## Tags

| Tag | Tasks |
|---|---|
| `vnstat` | All tasks |
| `packages` | Package installation |
| `config` | Configuration |
| `service` | Daemon |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, checks that a second run changes nothing and verifies the package and the configuration. The container has no systemd, so the scenario turns `vnstat_service` off:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
