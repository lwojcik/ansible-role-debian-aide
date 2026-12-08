# lwojcik.debian_aide

[![CircleCI](https://dl.circleci.com/status-badge/img/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/circleci/V1dwBRtheV4cbV1fcyMadH/6jfQGYVzmThrdVph7Xe5ck/tree/main)

Sets up [AIDE](https://aide.github.io/) file integrity checks on Debian, run daily. Other playbooks can
exclude noisy paths and refresh the baseline after they deploy, so your own changes don't raise alerts.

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

| Entry point | What it does                                                                                              |
| ----------- | --------------------------------------------------------------------------------------------------------- |
| `main`      | Installs AIDE, leaves out the files that change on any Debian server and checks daily. Takes no baseline. |
| `exclude`   | Writes a named set of exclusions to `/etc/aide/aide.conf.d/98_<name>`. An empty list removes it.          |
| `baseline`  | Prints and logs what changed since the last baseline, then takes a new one.                               |

`exclude` and `baseline` do nothing on a server where AIDE is not installed, so playbooks can call
them without checking.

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

That includes changes you did not make. `baseline` prints the differences and writes them to the
journal (`journalctl -t aide-baseline`) before it replaces the database: check that you expected
them. If nothing changed, it leaves the database alone and reports no change.

## Variables

| Variable             | Default |                                                                         |
| -------------------- | ------- | ----------------------------------------------------------------------- |
| `aide_enabled`       | `true`  | `false` makes every entry point do nothing.                             |
| `aide_exclude_name`  |         | For `exclude`: letters, digits, `_` and `-`.                            |
| `aide_exclude_rules` | `[]`    | For `exclude`: [AIDE rules](https://aide.github.io/doc/), one per item. |
| `aide_report_lines`  | `200`   | For `baseline`: how many lines of the differences to print and log.     |

## The daily check

`aide-check.timer` runs `/usr/local/sbin/aide-check` once a day. It writes the result to the journal
(`journalctl -t aide-check`). If `/usr/local/sbin/alert` exists, a failed check is also passed to it as
`alert --key aide <subject>` with the report on stdin, and a clean one as `alert --clear aide`.

## License

MIT
