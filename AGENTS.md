# AGENTS.md — Ansible Role

## What this is

An Ansible role that installs [Traefik](https://github.com/traefik/traefik/).

Standard role layout: `tasks/`, `handlers/`, `defaults/`, `vars/`, `templates/`, `files/`, `meta/`.

The role's Galaxy namespace and name are defined in `meta/main.yml`: `carlosroman.traefik`. That fully-qualified name is what every `molecule/default/converge*.yml` playbook references under `roles:`.

## Dev commands

All driven by `make`:

| Command | What it does |
|---|---|
| `make setup` | Runs `uv sync` to create `.venv` from `uv.lock` |
| `make lint` | Runs `uv run yamllint .` |
| `make test` | Runs `uv run molecule test` (single distro, defaults to `ubuntu2404`) |
| `make test/latest` | Installs the newest published release instead of a pin (`converge-latest.yml`) |
| `make test/acme` | Tests the ACME resolver opt-in (`converge-acme.yml`) |
| `make test/acme/ubuntu-2604` | That opt-in scenario against Ubuntu 26.04 |
| `make test/version` | Tests the `traefik_version` install policy: the reject cases (unset, bogus word, YAML float, partial release, leftover `traefik_state`) and `latest` to idempotence (`converge-version.yml`) |
| `make test/present` | Install-once semantics on one instance: pin v3.7.17, then converge with `traefik_version: present` while a newer release exists and prove no upgrade and no release lookup (`converge-present.yml`) |
| `make test/upgrade` | Pin-flip path on one instance: v3.7.17 converge, then v3.7.19, then back to v3.7.17 to cover downgrades too (`converge-upgrade-old.yml` + `converge-upgrade-new.yml`) |
| `make test/absent` | apt-remove semantics on one instance: install, absent, absent (changed=0), reinstall (`converge-absent.yml`) |
| `make test/deps` | In-scope guarantee: hide `tar` and prove the gate fails naming `apt install tar` / `dnf install tar` without installing it, then install Traefik and prove the package database is byte-identical (`converge-deps.yml`) |
| `make test/ubuntu-2404` | Test against a specific distro |
| `make test/all` | Test against all 9 distros sequentially |

Available distro targets: `ubuntu-2604`, `ubuntu-2404`, `ubuntu-2204`, `debian-13`, `debian-12`, `fedora-44`, `rocky-10`, `rocky-9`, `amazonlinux-2023`.

Override distro without a make target: `MOLECULE_DISTRO=debian12 uv run molecule test`.

## Molecule setup

- **Driver**: Docker (uses `geerlingguy/docker-${MOLECULE_DISTRO}-ansible:latest` images)
- **Config**: `molecule/default/molecule.yml`
- **Converge playbook**: `molecule/default/converge.yml` — references the role by its Galaxy name
- **Role resolution**: molecule resolves the role by its Galaxy name, and a
  stale installed copy under `~/.ansible/roles/` silently shadows the working
  tree (you would test HEAD, not your edits). Point `ANSIBLE_ROLES_PATH` at a
  directory holding a **flat `carlosroman.traefik` symlink** to this repo
  before running molecule by hand, e.g.
  `mkdir -p /tmp/roles && ln -sfn "$PWD" /tmp/roles/carlosroman.traefik && ANSIBLE_ROLES_PATH=/tmp/roles make test`.
  Proven 2026-12-14: the nested `carlosroman/traefik` layout is *not* found
  (`The role 'carlosroman.traefik' was not found`), and exporting
  `ANSIBLE_ROLES_PATH` replaces the default search that includes
  `~/.ansible/roles` — that replacement is what makes the override effective.
  Re-syncing the tree over the installed copy works too:
  `rsync -a --exclude .venv --exclude .env --exclude .git --exclude .molecule ./ ~/.ansible/roles/carlosroman.traefik/`.
  CI checkouts are unaffected.
- Requires Docker running locally. The devcontainer includes docker-in-docker.
- Fedora 45+ targets ship Python 3.15, which ansible-core 2.21 cannot run modules on (only 2.22+ supports it, and 2.22 drops Python 3.12). `molecule/default/prepare.yml` bootstraps `python3.14` on those targets and `MOLECULE_PYTHON_INTERPRETER` points the play at it — `molecule/default/group_vars/targets.yml` reads that variable and falls back to `auto` discovery, so other distros are unaffected. The CI test job sets it for `fedora45`; the Makefile and the CI matrix stay on `fedora-44` for the Python 3.12 toolchain.

## CI workflow (`.github/workflows/ci.yml`)

Eight jobs run on push/PR:
1. **Lint** — `make lint`
2. **Test** — `make test` across matrix: `ubuntu2604`, `ubuntu2404`, `ubuntu2204`, `debian13`, `debian12`, `fedora44`, `rockylinux10`, `rockylinux9`, `amazonlinux2023`
3. **Test (latest release)** — `make test/latest` on `ubuntu2404`
4. **Test (traefik_version install policy)** — `make test/version` on `ubuntu2404`
5. **Test (present never upgrades)** — `make test/present` on `ubuntu2404`
6. **Test (pin flip both directions)** — `make test/upgrade` on `ubuntu2404`
7. **Test (apt-remove semantics)** — `make test/absent` on `ubuntu2404`
8. **Test (checks tools, installs none)** — `make test/deps` on `ubuntu2404`

## Dependencies

Managed by [uv](https://docs.astral.sh/uv/): declared in `pyproject.toml`, pinned in `uv.lock`, installed into `.venv` by `make setup` (devcontainer does this automatically on create). Run everything through `uv run <tool>` or a `make` target. Never hand-edit `uv.lock` — change `pyproject.toml` (or run `uv add`/`uv lock`) and commit both files together; the lock also embeds the project name, so renaming the project requires a `uv lock` regeneration. Key locked versions: ansible-core 2.21, molecule 26.10, molecule-plugins 26.10, ansible-lint 26.10, yamllint 1.38. Python is pinned to 3.12 (`.python-version`); ansible-core is capped at `<2.22` because 2.22 drops Python 3.12 support.

## YAML linting

Config in `.yamllint`: extends default, line-length max 120 (warning level). Ignores `venv/` and `.venv/`.

## Conventions

- All YAML files start with `#SPDX-License-Identifier: MIT-0` header
- Standard Ansible role structure; add tasks to `tasks/main.yml`, defaults to `defaults/main.yml`
- **No invisible knobs**: every variable the role reads must appear in `defaults/main.yml`. Tunables get a working default; genuinely required variables get an empty placeholder (e.g. `traefik_version: ""`) whose comment names the accepted values, and `tasks/main.yml` validates them with an `ansible.builtin.assert` so an unset or invalid value fails fast with an actionable message. `vars/main.yml` is only for internal constants the operator must never override
- **One install-policy variable**: `traefik_version` is required and takes `present` (install the newest release once, never upgrade an installed binary), `latest` (resolve the newest release every converge), `absent` (apt-remove semantics), or a full release tag (`v3.7.19`, `3.7.19`, `v3.8.0-rc.1`). `tasks/main.yml` asserts `is string` before the release regex, so an unquoted `3.7` — a YAML float with no length — fails with the accepted values instead of a Jinja `len()` error, and a leftover `traefik_state` fails naming both variables rather than being silently ignored. Do not split the policy across a second variable again. `tasks/install.yml` resolves the GitHub release only when the answer decides the install (`traefik_needs_latest_lookup`): `latest`, or `present` on a host with no binary yet; a pinned or already converged host makes no API call at all
- `tasks/main.yml` is the orchestrator. Include `setup-{{ ansible_facts.os_family }}.yml` only when there is genuinely OS-specific work; otherwise include the role's shared task file directly
- This role has **no OS-specific setup**: `tasks/setup-Debian.yml` and `tasks/setup-RedHat.yml` were deleted together with the generic-tool installs they performed, so `tasks/main.yml` includes `install.yml` and `configure.yml` directly. Re-add a per-family file only if genuinely OS-specific work appears
- **Keep the role in scope**: do not install generic tools it only depends on (e.g. `unzip`, `curl`, `gnupg`). Assert each is present and fail with an actionable message; install it in the molecule converge pre-task for tests (see [Out-of-scope dependencies](#out-of-scope-dependencies))
- `tasks/check-deps.yml` is that assertion gate. `tasks/install.yml` includes it, gated on `traefik_install_needed`, and it asserts `tar`, `gzip`, `bash` and `timeout` are in PATH plus one TLS trust store file exists (`/etc/ssl/certs/ca-certificates.crt` or `/etc/pki/tls/certs/ca-bundle.crt`). Probing commands and files, not package names, is what keeps the gate OS-agnostic; the gate also keeps a converged host and `traefik_version=absent` from running probes they do not need
- `molecule/default/converge.yml` pins `traefik_version: v3.7.18` with the dashboard enabled; its pre-tasks update the apt cache on Debian and install the tools the role now only checks (`bash`, `ca-certificates`, `gzip`, `tar`), and its post-tasks assert the unit file, `/etc/traefik/traefik.yml`, an executable `/usr/local/bin/traefik` reporting 3.7.18, an enabled and active service, ports 80 and 8080, and that a default run leaves no ACME storage, dynamic-config directory or `EnvironmentFile` line behind. The two post-tasks that run the installed binary carry `when: not ansible_check_mode`: a `command` skipped under `--check` still registers `rc: 0` and an empty `stdout`, which would read as "wrong version" and fail `molecule check`

## Out-of-scope dependencies

A role installs and manages only its own target software. It must not pull in generic tools
it merely depends on to do its job — for example `unzip`, `curl`, or `gnupg`. Silently
installing such packages changes the host beyond the role's remit and can clash with choices
the operator has already made. Follow three rules instead:

- **The role checks, never installs.** Before using a dependency, assert it is available and
  fail with an actionable message that names the package to install.
- **Molecule provides it.** Install the tool in the converge pre-task
  (`molecule/default/converge.yml`), where test-only requirements already live.
- **README documents it.** List the requirement under *Requirements* so operators provision
  it themselves.

Applied here: `tasks/check-deps.yml` asserts `tar`, `gzip`, `bash`, `timeout` and a TLS
trust store before any download, every `molecule/default/converge*.yml` that installs
Traefik provisions `bash`, `ca-certificates`, `gzip` and `tar` in its pre-tasks, and the
README *Requirements* table names the package for each family. `make test/deps`
(`molecule/default/converge-deps.yml`) enforces all of it: hiding `tar` must fail the
run from `check-deps.yml` naming `apt install tar` and `dnf install tar` while `tar`
stays missing, and installing Traefik must leave the package list byte-identical.
Never name `coreutils` in one of those pre-tasks: RHEL-family images ship
`coreutils-single`, which conflicts with it
and already provides `timeout` (proven on `rockylinux9`, 2026-12-14 — a depsolve error that
is precisely the clash this rule avoids). `converge-absent.yml` needs none of them:
`traefik_version=absent` deletes files and never touches the network. The
`install_python_debian` exception recorded in sibling roles does not apply to this role —
it adds no APT or YUM repository.

Example — a role that unpacks a `.zip` archive needs `unzip` (prefix the registered variable
with the role's `<role_name>_`):

```yaml
- name: Assert unzip is available on the target
  ansible.builtin.command: which unzip
  changed_when: false
  failed_when: false
  register: role_unzip_check

- name: Fail when unzip is missing
  ansible.builtin.fail:
    msg: >-
      This role requires the 'unzip' command on the managed host but it was not found in
      PATH. Install it first (Debian/Ubuntu: apt install unzip; RedHat: dnf install unzip).
  when: role_unzip_check.rc | default(2) != 0
```

```yaml
# molecule/default/converge.yml -> pre_tasks
- name: Install unzip for tests
  ansible.builtin.package:
    name: unzip
    state: present
```

## License

This role is licensed under MIT. See `LICENSE` file for details.

## Repository Management

- **Debian/Ubuntu**: See `CONVENTIONS-DEBIAN.md` for APT repository patterns (uses `deb822_repository`)
- **RedHat/CentOS/Rocky/Amazon Linux**: See `CONVENTIONS-REDHAT.md` for YUM/DNF repository patterns (uses `yum_repository`)

## Commit Messages

This role uses Conventional Commits format. See `.agents/skills/conventional-commits/SKILL.md` for the skill definition.

Trigger with: "commit these changes" or similar requests.
