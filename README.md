# lwojcik.debian_aide

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main)

Sets up [AIDE](https://aide.github.io/) file integrity checks on Debian, daily by default. Other playbooks can exclude noisy paths and refresh the baseline after they deploy, so your own changes don't raise alerts.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.debian_aide
    version: v0.1.0
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

The role has three entry points. Run it with `become: true`.

| Entry point | What it does                                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| `main`      | Installs AIDE, leaves out the files that change on any Debian server and schedules the check. Takes no baseline. |
| `exclude`   | Writes a named set of exclusions to `/etc/aide/aide.conf.d/98_<name>`. An empty list removes it.                 |
| `baseline`  | Prints and logs what changed since the last baseline, then takes a new one.                                      |

`exclude` and `baseline` do nothing on a server where AIDE is not installed, so playbooks can call them without checking.

Set it up once, taking the first baseline last:

```yaml
- hosts: servers
  become: true
  post_tasks:
    - ansible.builtin.include_role:
        name: lwojcik.debian_aide
    - ansible.builtin.include_role:
        name: lwojcik.debian_aide
        tasks_from: baseline
```

In a playbook that changes the server later:

```yaml
- hosts: servers
  become: true
  roles:
    - some_docker_role
  # After the roles and their handlers, so the baseline describes the finished system.
  post_tasks:
    - ansible.builtin.include_role:
        name: lwojcik.debian_aide
        tasks_from: exclude
      vars:
        aide_exclude_name: docker
        aide_exclude_rules:
          - "!/var/lib/docker"
          - "!/var/lib/containerd"
    - ansible.builtin.include_role:
        name: lwojcik.debian_aide
        tasks_from: baseline
```

## A new baseline accepts every change

That includes changes you did not make. `baseline` prints the differences and writes them to the journal (`journalctl -t aide-baseline`) before it replaces the database: check that you expected them. If nothing changed, it leaves the database alone and reports no change.

## Variables

| Variable              | Default                 |                                                                         |
| --------------------- | ----------------------- | ----------------------------------------------------------------------- |
| `aide_enabled`        | `true`                  | `false` makes every entry point do nothing.                             |
| `aide_check_calendar` | `daily`                 | For `main`: when to check, see [Schedule](#schedule).                   |
| `aide_alert_command`  | `/usr/local/sbin/alert` | For `main`: see [Notifications](#notifications).                        |
| `aide_exclude_name`   |                         | For `exclude`: letters, digits, `_` and `-`.                            |
| `aide_exclude_rules`  | `[]`                    | For `exclude`: [AIDE rules](https://aide.github.io/doc/), one per item. |
| `aide_report_lines`   | `200`                   | For `baseline`: how many lines of the differences to print and log.     |

## The scheduled check

`aide-check.timer` runs `/usr/local/sbin/aide-check` once a day unless you set `aide_check_calendar`. It writes the result to the journal (`journalctl -t aide-check`).

The role turns off the nightly check that Debian's `aide-common` package installs (`dailyaidecheck.timer`), so that only this one runs.

### Notifications

To get results by mail, Slack or anything else, install a command that takes these two calls and point `aide_alert_command` at it (default `/usr/local/sbin/alert`):

| Call                                           | When                |
| ---------------------------------------------- | ------------------- |
| `<command> --key aide <subject>`, report stdin | the check failed    |
| `<command> --clear aide`                       | the check was clean |

A failed check calls it on every run until you take a new baseline. The report stays the same while the findings do, so the command can skip repeats. This one posts to a Slack incoming webhook once per distinct report. It needs `curl`, `jq` and the file `/etc/slack-webhook.curl`, readable by root only, holding `url = "https://hooks.slack.com/services/..."`:

```sh
#!/bin/sh
last=/var/lib/aide/slack-last
[ "$1" = --clear ] && { rm -f "$last"; exit 0; }
report=$(cat)
sum=$(printf '%s' "$report" | sha256sum)
[ "$sum" = "$(cat "$last" 2>/dev/null)" ] && exit 0
printf '%s' "$report" | head -c 3000 |
    jq -Rs --arg title "$3 on $(hostname)" '{text: ($title + "\n" + .)}' |
    curl --fail --silent --show-error --config /etc/slack-webhook.curl \
        --header 'Content-Type: application/json' --data @- >/dev/null &&
    printf '%s\n' "$sum" >"$last"
```

### Schedule

`aide_check_calendar` takes a [systemd calendar expression](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html#Calendar%20Events). It is either a keyword (`hourly`, `daily`, `weekly`, `monthly`) or `[weekday] year-month-day hour:minute`, where `*` means any:

| Value                       | Runs                           |
| --------------------------- | ------------------------------ |
| `daily`                     | every day at 00:00             |
| `*-*-* 04:30`               | every day at 04:30             |
| `*-*-* 00/6:00`             | every 6 hours, from 00:00      |
| `Mon *-*-* 04:00`           | Mondays at 04:00               |
| `Mon..Fri *-*-* 04:00`      | weekdays at 04:00              |
| `*-*-01 04:00`              | on the 1st of each month       |
| `*-*-* 04:00 Europe/Warsaw` | every day at 04:00 Warsaw time |

Times are in the server's time zone unless you name one. Each run starts up to an hour late, at a random moment. To try a value on a server: `systemd-analyze calendar "Mon *-*-* 04:00"`.

## License

MIT
