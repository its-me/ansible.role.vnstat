# ansible role vnstat

Installs and configures the vnStat network traffic monitor on Debian.

## What it does

- Installs `vnstat` through the `apt` role.
- Writes `/etc/vnstat.conf` from the default configuration of vnStat 2.13, the Debian 13 version, with the Ansible managed header. Only the list limits and the data retention options can be set, and only those given a value are; all other options stay commented with their defaults, as in the package. Restarts the daemon after a change.
- Enables and starts the `vnstat` daemon with `vnstat_enabled` on; otherwise disables and stops it, which is the default. On its first start the daemon adds the host's interfaces to its database.

## Requirements

- [`apt`](https://github.com/its-me/ansible.role.apt) role, found by its short name: next to this role in `roles/`, or in the same collection

## Variables

| Variable | Default | Description |
|---|---|---|
| `vnstat_enabled` | `false` | Enable and start the daemon and restart it after a change; otherwise disable and stop it |
| `vnstat_packages` | `['vnstat']` | Packages to install |
| `vnstat_config_file` | `/etc/vnstat.conf` | Configuration file |
| `vnstat_list_5_mins` | `50` | `List5Mins`, 5 minute entries listed |
| `vnstat_list_hours` | `48` | `ListHours`, hourly entries listed |
| `vnstat_list_days` | `31` | `ListDays`, daily entries listed |
| `vnstat_list_months` | `37` | `ListMonths`, monthly entries listed |
| `vnstat_list_years` | `0` | `ListYears`, yearly entries listed |
| `vnstat_list_top` | `50` | `ListTop`, top days listed |
| `vnstat_5_minute_hours` | `72` | `5MinuteHours`, hours of 5 minute data kept |
| `vnstat_hourly_days` | `7` | `HourlyDays`, days of hourly data kept |
| `vnstat_daily_days` | `100` | `DailyDays`, days of daily data kept |
| `vnstat_monthly_months` | `37` | `MonthlyMonths`, months of monthly data kept |
| `vnstat_yearly_years` | `-1` | `YearlyYears`, years of yearly data kept |
| `vnstat_top_day_entries` | `100` | `TopDayEntries`, top days kept |

An option left empty (`null`) stays commented in the file with the vnStat default. For the list limits `0` means all entries; for the retention options `-1` means unlimited and `0` disables the data. See `man vnstat.conf`.

## Usage

```yaml
vnstat_list_days: 60
vnstat_daily_days: 365
vnstat_list_top:  # back to the vnStat default
```

## Tags

| Tag | Tasks |
|---|---|
| `vnstat` | All tasks |
| `packages` | Package installation |
| `config` | Configuration |
| `service` | Daemon |

## Testing

The Molecule scenario in `molecule/default` runs the role in an unprivileged Debian container, checks that a second run changes nothing and verifies the package, the configuration and the interfaces added by the daemon, which the container runs through its init script:

```bash
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

The scenario uses the `containers` driver, so it runs under Podman too, with the Podman socket mounted instead:

```bash
podman run --rm -v "$XDG_RUNTIME_DIR/podman/podman.sock:/run/podman/podman.sock" --security-opt label=disable -v "$PWD:$PWD" -w "$PWD" -e HOME=/tmp ghcr.io/its-me/ansible:molecule test
```

## License

[GPL-3.0-or-later](LICENSE)
