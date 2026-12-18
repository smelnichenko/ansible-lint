# ansible-lint

Custom `ansible-lint` image with the project's collections preinstalled. Used by Woodpecker CI to lint the `ops` repo without re-installing collections on every run.

## Image

`git.pmon.dev/schnappy/ansible-lint:latest`

Base: `python:3.15-slim` + `git` + `jq` + `gnupg` + `file` + `curl` + `lua5.1` + `ruby` + `ansible-lint` + `hvac` + collections:

- `ansible.posix` (ops's `ansible.builtin.mount` and `synchronize` resolve to it)
- `community.hashi_vault`
- `community.general`
- `kubernetes.core`
- `gluster.gluster`

The collections live in `/usr/share/ansible/collections` (readable by any user), and the image has a uid-1000 user `ci` for steps that run non-root (ops plan 128); it does not switch to it - each pipeline step sets its own user.

If a playbook starts using a new collection, add it here and let Woodpecker rebuild the image — don't `ansible-galaxy install` inside the lint step.

## Build

Woodpecker CD on every push to `main` (`.woodpecker/cd.yaml`): rootless BuildKit (ci-tools' `buildkit` image, under the node's `ci-buildkit` AppArmor and seccomp profiles) pushes `:<full sha>`, a smoke runs that image as ops' CI does (uid 1000: ansible-lint, the collections, hvac, the user's name), and only then `:latest` moves to it (ci-tools' `ci-promote-latest`). A manual pipeline on a branch builds and smoke-tests without promoting. Rollback: `crane copy` a good `:<sha>` to `:latest`.

## Usage

The `ops` repo's `.woodpecker/ci.yaml` runs lint with this image:

```yaml
- name: ansible-lint
  image: git.pmon.dev/schnappy/ansible-lint:latest
  commands:
    - ansible-lint deploy/ansible/playbooks/*.yml --exclude deploy/ansible/roles/
```

## Full Infrastructure Docs

See `schnappy/ops` repo `CLAUDE.md`.
