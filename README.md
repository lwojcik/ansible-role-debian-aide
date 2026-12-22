# lwojcik.debian_aide

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main.svg?style=shield)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main)

Sets up [AIDE](https://aide.github.io/) file integrity checks on Debian. Other playbooks can exclude noisy paths and refresh the baseline after they deploy, so your own changes don't raise alerts.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.debian_aide
    version: v0.2.0
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

The role has three entry points. Run it with `become: true`.

| Entry point | What it does                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------ |
| `main`      | Installs AIDE and leaves out the files that change on any Debian server. Takes no baseline.      |
| `exclude`   | Writes named sets of exclusions to `/etc/aide/aide.conf.d/98_<name>`. An empty list removes one. |
| `baseline`  | Prints and logs what changed since the last baseline, then takes a new one.                      |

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

To keep every set in one place, such as your group variables, give them all to one call with `aide_excludes`:

```yaml
aide_excludes:
  docker: ["!/var/lib/docker", "!/var/lib/containerd"]
  runner: ["!/opt/github-runner/[^/]+/_work"]
  # An empty list removes a set that is no longer wanted.
  old_app: []
```

## A new baseline accepts every change

That includes changes you did not make. `baseline` prints the differences and writes them to the journal (`journalctl -t aide-baseline`) before it replaces the database: check that you expected them. If nothing changed, it leaves the database alone and reports no change.

## Variables

| Variable              | Default | Used by    | What it does                                                                                                                     |
| --------------------- | ------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `aide_enabled`        | `true`  | all        | Set to `false` for servers that should not have AIDE. The role then does nothing on them.                                        |
| `aide_check_calendar` | `""`    | `main`     | When the check runs, such as `weekly`. Empty keeps Debian's nightly schedule. See [Schedule](#schedule).                         |
| `aide_alert_command`  | `""`    | `main`     | Command that gets the reports, such as `/usr/bin/mail`. Empty keeps Debian's mail settings. See [Notifications](#notifications). |
| `aide_exclude_name`   | `""`    | `exclude`  | Names a set of exclusions, so it can be replaced or removed later. Letters, digits, `_` and `-`.                                 |
| `aide_exclude_rules`  | `[]`    | `exclude`  | What AIDE ignores, as [AIDE rules](https://aide.github.io/doc/) such as `!/var/lib/docker`. `[]` removes the set.                |
| `aide_excludes`       | `{}`    | `exclude`  | Several sets at once, each name with its rules (see the example above). Give this, `aide_exclude_name`, or both.                 |
| `aide_report_lines`   | `200`   | `baseline` | How many lines of the differences to print and log.                                                                              |

## The daily check

The check is the one Debian's `aide-common` package installs: `dailyaidecheck.timer`, which runs as the `_aide` user and writes its report to `/var/log/aide/aide.log`. The role leaves it as it is unless you set one of the two variables below. Removing a variable restores Debian's behaviour.

### Notifications

Out of the box Debian's check mails root, which needs `s-nail` or a mail setup it can use; run by systemd, it does not send through `mail`. To choose what takes the report, set `aide_alert_command` to a command that is called like `mail`:

```
<command> -s <subject> root      (report on stdin)
```

On a server where `mail` already delivers, that is enough:

```yaml
aide_alert_command: /usr/bin/mail
```

With the variable set, reports are sent only when something changed or went wrong. The same findings are sent again on every run until you take a new baseline.

The command runs as `_aide`, which can read any file but write almost nowhere except `/var/lib/aide`. It must be executable by every user. This one posts to a Slack incoming webhook; it needs `curl`, `jq` and the file `/etc/slack-webhook.curl`, readable by root only, holding `url = "https://hooks.slack.com/services/..."`:

```sh
#!/bin/sh
# Called as: slack-notify -s <subject> <recipient>
head -c 3000 |
    jq -Rs --arg title "$2" '{text: ($title + "\n" + .)}' |
    curl --fail --silent --show-error --config /etc/slack-webhook.curl \
        --header 'Content-Type: application/json' --data @- >/dev/null
```

### Schedule

`aide_check_calendar` takes a [systemd calendar expression](https://www.freedesktop.org/software/systemd/man/latest/systemd.time.html#Calendar%20Events). It is either a keyword (`hourly`, `daily`, `weekly`, `monthly`) or `[weekday] year-month-day hour:minute`, where `*` means any:

| Value                       | Runs                           |
| --------------------------- | ------------------------------ |
| `weekly`                    | Mondays at 00:00               |
| `*-*-* 04:30`               | every day at 04:30             |
| `*-*-* 00/6:00`             | every 6 hours, from 00:00      |
| `Mon..Fri *-*-* 04:00`      | weekdays at 04:00              |
| `*-*-01 04:00`              | on the 1st of each month       |
| `*-*-* 04:00 Europe/Warsaw` | every day at 04:00 Warsaw time |

Times are in the server's time zone unless you name one. Debian's timer starts each run up to two hours late, at a random moment. To try a value on a server: `systemd-analyze calendar "Mon *-*-* 04:00"`.

## License

MIT
