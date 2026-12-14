# Ansible Role: Traefik

[![CI](https://github.com/carlosroman/ansible-role-traefik/actions/workflows/ci.yml/badge.svg)](https://github.com/carlosroman/ansible-role-traefik/actions/workflows/ci.yml)

Installs and configures [Traefik](https://traefik.io/traefik/), the modern HTTP
reverse proxy and load balancer. The Traefik binary is downloaded from the
[official GitHub releases](https://github.com/traefik/traefik/releases) and
verified against the published SHA256 checksums. The role manages a dedicated
service user, the static configuration file, and a systemd unit.

## Requirements

The role installs Traefik and nothing else. It checks for the generic tools it
depends on and fails with the package to install instead of installing them
itself:

| Requirement | Needed for | Debian/Ubuntu | RedHat/Fedora |
|-------------|------------|---------------|---------------|
| `tar` | unpacking the release archive | `apt install tar` | `dnf install tar` |
| `gzip` | unpacking the release archive | `apt install gzip` | `dnf install gzip` |
| TLS trust store (`ca-certificates`) | downloading the release over HTTPS | `apt install ca-certificates` | `dnf install ca-certificates` |
| `bash` | the pre-activation startup probe | `apt install bash` | `dnf install bash` |
| `timeout` | bounding the startup probe | `apt install coreutils` | `dnf install coreutils` |

The supported distributions ship all of these in their standard images, so a
normal host needs nothing extra: on minimal RHEL-family images `timeout` already
comes from `coreutils-single`, and asking dnf for `coreutils` there fails because
the two conflict. That clash is exactly why the role does not install any of these
packages. The checks run only when the role is about to download a release: an
already converged host, and `traefik_version=absent`, require none of them.

Earlier versions of this role installed `ca-certificates`, `gzip` and `tar`
themselves via `tasks/setup-Debian.yml` and `tasks/setup-RedHat.yml`. Both files
are gone; if your targets lack any of the tools above, add one
`ansible.builtin.package` task before the role.

The target must be able to reach `github.com` to download the release
archive and checksums. The latest-release lookup queries `api.github.com`
from the Ansible controller, not from the target, so targets need no
outbound access to `api.github.com`. Unauthenticated API requests are
rate-limited: while `traefik_version` is `latest` the newest release is
resolved on every converge, and while it is `present` once on the converge
that installs the binary; pin `traefik_version` to keep API failures and
network use out of converged runs.

## Role Variables

Available variables are listed below, along with their default values (see `defaults/main.yml`).

| Variable | Default | Description |
|----------|---------|-------------|
| `traefik_version` | `""` | **Required.** Install policy: `present` (install the newest release once, then never upgrade), `latest` (upgrade whenever Traefik publishes a new release), `absent` (remove Traefik), or an explicit release such as `v3.7.19`. See Version management below. |
| `traefik_github_owner` | `traefik` | GitHub owner of the release binaries. |
| `traefik_github_repo` | `traefik` | GitHub repository of the release binaries. |
| `traefik_install_dir` | `/usr/local/bin` | Directory the `traefik` binary is installed into. |
| `traefik_config_dir` | `/etc/traefik` | Directory holding the static configuration file. |
| `traefik_data_dir` | `/var/lib/traefik` | Writable directory for Traefik data (e.g. `acme.json`). |
| `traefik_user` | `traefik` | Service user running Traefik. |
| `traefik_group` | `traefik` | Service group running Traefik. |
| `traefik_service_name` | `traefik` | Name of the systemd service managed by this role. |
| `traefik_http_port` | `80` | Port of the `web` (HTTP) entrypoint. |
| `traefik_enable_https` | `false` | Whether to enable the `websecure` (HTTPS) entrypoint. |
| `traefik_https_port` | `443` | Port of the `websecure` entrypoint. |
| `traefik_enable_dashboard` | `false` | Whether to enable the `traefik` entrypoint and the dashboard/API. |
| `traefik_dashboard_port` | `8080` | Port of the `traefik` (dashboard/API) entrypoint. |
| `traefik_acme_email` | `""` | ACME account address and the opt-in switch for certificate automation: while it is empty no `certificatesResolvers` section is rendered. The rendered resolver is named `letsencrypt`. |
| `traefik_acme_ca_server` | `https://acme-v02.api.letsencrypt.org/directory` | ACME CA directory URL. Use `https://acme-staging-v02.api.letsencrypt.org/directory` to prove issuance and renewal without burning production rate limits. |
| `traefik_acme_storage` | `{{ traefik_data_dir }}/acme.json` | LEGO account and certificate store. The role creates it `0600` owned by `traefik_user` before the first start; it holds private keys and must never be world-readable. |
| `traefik_acme_dns_provider` | `""` | DNS-01 challenge provider for the resolver (e.g. `route53`). Empty means Traefik's default HTTP-01 challenge. |
| `traefik_acme_dns_delay` | `""` | `delayBeforeCheck` duration (e.g. `30s`) before Traefik starts checking DNS propagation. |
| `traefik_acme_dns_resolvers` | `[]` | Custom DNS servers (`host:port`) used for the propagation check. |
| `traefik_acme_dns_disable_propagation_check` | `false` | Skip the DNS propagation check (lego's own timeout still applies). |
| `traefik_env_file` | `""` | Environment file sourced by the systemd unit. Empty means no `EnvironmentFile` line, except that a configured `traefik_acme_dns_provider` defaults it to `{{ traefik_config_dir }}/env`. |
| `traefik_enable_file_provider` | `false` | Opt-in for Traefik's file provider: renders a watched `providers.file` section and deploys dynamic fragments. |
| `traefik_dynamic_config_dir` | `/etc/traefik/dynamic` | Watched directory for the fragments (deployed `0750`, group-readable by `traefik_group`; fragments are `0640`). |
| `traefik_dynamic_configs` | `{}` | Dict of fragment file name to Traefik dynamic configuration structure; rendered as YAML, and names dropped from the dict are deleted from the directory. |
| `traefik_config_extras` | `{}` | Extra YAML structure merged into the static configuration file (top-level Traefik options). |

## Dependencies

None.

## Example Playbook

    - hosts: servers
      roles:
        - role: carlosroman.traefik
          vars:
            traefik_version: present

Enable the HTTPS entrypoint and the dashboard on a pinned release:

    - hosts: servers
      roles:
        - role: carlosroman.traefik
          vars:
            traefik_version: v3.7.19
            traefik_enable_https: true
            traefik_enable_dashboard: true

Version management
------------------

`traefik_version` is one required variable that states the install policy for
the binary:

| `traefik_version` | Behaviour |
|-------------------|-----------|
| `present` | A host without a binary gets the newest release, resolved via the GitHub API from the controller. A host that already has one is never touched version-wise, and no release lookup is made. |
| `latest` | Resolve the newest release on every converge, install it whenever it differs from the installed version, and restart Traefik when the binary is replaced. |
| `v3.7.19` (or `3.7.19`) | Ensure exactly that release. If the installed binary reports another version, or is missing, the pinned one is installed — including downgrades. When it already matches, nothing is downloaded and the API is never called. |
| `absent` | Stop and disable the service, remove the systemd unit and the binary. |

Anything else — the unset default, `3.7`, a capital `V3.7.19` — fails the run
from `tasks/main.yml`, naming the accepted values, before the role creates a
user, a directory or a download. Quote a pin that YAML would otherwise read as
a number: unquoted `3.7` is a float, not a release.

The `latest` lookup queries the GitHub API from the controller on every
converge, so it is subject to the unauthenticated rate limit; `present` asks
only on the converge that installs the binary, a pinned version never calls the
API, and a host already running the wanted version downloads nothing at all.
Replacing the binary notifies the restart handler, and the startup probe
validates the current configuration against the new binary before the restart
activates it; a first install is started exactly once by the enable-and-start
task. Should the probe reject the new binary, note that the replacement on disk
has already happened: the running service keeps the previous process, but a
host reboot would activate the rejected pairing. Recover by fixing the
configuration or moving `traefik_version` back, not by retrying the converge.

### Upgrading from `traefik_state`

`traefik_state` no longer exists: `traefik_version` takes its values, and the
pin stays where it was.

| Before | Now |
|--------|-----|
| `traefik_state: present` with `traefik_version: v3.7.19` | `traefik_version: v3.7.19` |
| `traefik_state: present` with no `traefik_version` | `traefik_version: present` |
| `traefik_state: latest` | `traefik_version: latest` |
| `traefik_state: absent` | `traefik_version: absent` |

A leftover `traefik_state` is not silently ignored — the role fails and names
both variables, because ignoring `traefik_state: absent` would re-install a host
that had just been removed.

`absent` is apt `remove`, not `purge`: the service user and group,
`traefik_config_dir` and `traefik_data_dir` — `acme.json` with its private
keys included — deliberately survive so a re-install reuses the existing
ACME account. An absent converge on a host that never had Traefik installed
changes nothing.

TLS certificates (ACME)
-----------------------

Traefik can automate certificates through an ACME CA, but the role does not
configure one until you ask: while `traefik_acme_email` is empty (the default)
no `certificatesResolvers` section is rendered, exactly as before the option
existed. Set the email and the role renders a resolver named **`letsencrypt`**
(routers reference it as `certResolver: letsencrypt`) and creates the
`acme.json` store `0600` owned by the service user before the first start.

For public hostnames the HTTP-01 challenge is often blocked; a DNS-01 resolver
proves control of the zone instead. lego — the ACME library inside Traefik —
reads DNS provider credentials from the **environment**, so the unit gains an
optional `EnvironmentFile` line: setting `traefik_acme_dns_provider` defaults
it to `/etc/traefik/env` (override with `traefik_env_file`), and the file
itself is yours to manage — vault, `copy` task, whatever — the role never
writes it, and the leading `-` in the unit means Traefik starts even before
the file exists. The static configuration stays world-readable and secret
free.

    - hosts: servers
      roles:
        - role: carlosroman.traefik
          vars:
            traefik_version: latest
            traefik_enable_https: true
            traefik_acme_email: certs@example.com
            # Prove issuance against staging before switching back to the
            # production default:
            traefik_acme_ca_server: https://acme-staging-v02.api.letsencrypt.org/directory
            traefik_acme_dns_provider: route53
            traefik_acme_dns_delay: 30s

    # The credentials themselves live outside Ansible-managed config files:
    # /etc/traefik/env holds AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and
    # AWS_REGION for the route53 provider.

Failing to issue (bad credentials, unreachable CA) is a logged error, not a
stopped proxy: Traefik keeps serving the entry points that do not need the
missing certificate. `make test/acme` covers the rendering, the unit wiring,
the `acme.json` permissions and that survival.

Dynamic routers (file provider)
-------------------------------

Routers and services belong to Traefik's *dynamic* configuration. Set
`traefik_enable_file_provider: true` and the role renders a watched
`providers.file` section pointing at `traefik_dynamic_config_dir` (deployed
`0750`, group-readable by the service group) and deploys each entry of
`traefik_dynamic_configs` — a dict of fragment file name to the dynamic
configuration structure itself — as YAML into that directory. Names removed
from the dict are deleted again, so a router retired in inventory disappears
on the next converge.

    - hosts: servers
      roles:
        - role: carlosroman.traefik
          vars:
            traefik_version: present
            traefik_enable_https: true
            traefik_acme_email: certs@example.com
            traefik_acme_dns_provider: route53
            traefik_enable_file_provider: true
            traefik_dynamic_configs:
              jellyfin.yml:
                http:
                  routers:
                    jellyfin:
                      rule: "Host(`media.example.com`)"
                      entryPoints:
                        - websecure
                      service: jellyfin
                      tls:
                        certResolver: letsencrypt
                  services:
                    jellyfin:
                      loadBalancer:
                        servers:
                          - url: http://127.0.0.1:8096

Traefik v2 removed v1's `traefik validate` command, so the role pre-activates
with a startup probe instead: after every configuration change it boots
copies of the rendered files — every entry point on an ephemeral port, a
throwaway ACME store, so the probe can never disturb the running service or
its keys — for a few seconds, and treats anything the real binary logs as an
error (unknown fields, dangling service references, a router naming a
certificate resolver that does not exist) as a failed change. The play fails
before the restart handler runs, so a rejected configuration never
activates. As belt-and-braces the file provider itself is fail-safe: a
malformed fragment appearing later is rejected in favour of the last good
configuration. `make test/acme` asserts the fragments deploy, the routers
actually serve, and the probe rejects a bad fragment.

## License

MIT

## Author Information

Carlos Roman ([@carlosroman](https://github.com/carlosroman)), Cliche Solutions Ltd
