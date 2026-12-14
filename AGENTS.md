# Working in this repository

This is the Ansible role `lwojcik.debian_aide`. It supports Debian 13 (trixie) and ansible-core 2.21
or newer. [README.md](README.md) describes how to use it.

Entry point names, variable names and the files installed on servers are the public interface. Treat
renaming or removing any of them as a breaking change.

The role depends on no other role or collection. The daily check is Debian's own; change its timer or
`/etc/default/aide` only for what a variable asks for.

## Checks

```sh
pip install -r requirements-test.txt
```

| Command | Checks | Needs |
|---|---|---|
| `ansible-lint` | Ansible and YAML | |
| `shellcheck --shell=sh .githooks/commit-msg tests/*.sh` | Shell scripts | |
| `tests/molecule.sh` | The role converges, is idempotent and reports changes | Docker with privileged containers, `rsync` |

## Conventions and releases

Conventional Commits (`git config core.hooksPath .githooks`), tests in CircleCI, releases through the
Release workflow, which uses [lwojcik/github-action-ansible-galaxy-release](https://github.com/lwojcik/github-action-ansible-galaxy-release) and has a dry run option. The version is the git tag; do not tag or edit `CHANGELOG.md` by hand. The workflow
needs the secrets `GALAXY_API_KEY` and `RELEASE_TOKEN`.
