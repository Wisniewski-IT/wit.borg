# wit.borg

An Ansible role that installs and configures Borgmatic backups for a host using
an SSH-accessible Borg repository. It delegates Borgmatic installation and
scheduling to `borgbase.ansible_role_borgbackup`, then renders a host-specific
configuration and can initialize the remote repository.

The role also supports optional MySQL dumps, Gotify failure notifications,
remote backup proxy checks, and repository freshness/size monitoring.

## Requirements

- Ansible with the modules used by this role, including `apt`, `assert`,
  `command`, `cron`, `debug`, `expect`, `file`, `import_role`, `known_hosts`,
  `package`, `set_fact`, `setup`, `shell`, and `template`.
- A Debian-family target for the dependency installation task.
- The `borgbase.ansible_role_borgbackup` role available to Ansible. The role is
  imported directly by `tasks/main.yml` and is not declared in this role's
  `meta/main.yml` dependencies.
- SSH access from the backup target to the configured remote repository host.
- Borg and Borgmatic support on the target as provided by the imported
  Borgbase role.
- Privilege escalation for package installation, `/etc/borgmatic`, cron jobs,
  `/usr/local/bin`, MySQL user management, and service-related operations.

The role installs these system packages through `apt` before importing the
Borgbase role:

- `curl`
- `liblz4-dev`
- `libacl1-dev`
- `libssl-dev`
- `python3-dev`
- `python3-setuptools`
- `pkg-config`
- `build-essential`
- `libzstd-dev`
- `libxxhash-dev`
- `sshpass`

## Basic usage

The role is skipped when `borg_repository` is undefined. When it is defined,
these variables must be supplied because they are asserted by the role:

```yaml
borg_repository:
  - "ssh://{{ borg_repository_host }}:{{ borg_repository_port }}/./{{ borg_repository_dir }}/{{ inventory_hostname }}"

borg_repository_host: "backup.example.net"
borg_repository_port: 22
borg_repository_dir: "backups"
borg_repository_name: "{{ inventory_hostname }}"
borg_passphrase: "{{ vault_borg_passphrase }}"
borg_backup_encryption_method: "repokey-blake2"

borg_source_directories:
  - /etc
  - /home
  - /var/www

borg_retention_policy:
  keep_daily: 7
  keep_weekly: 4
  keep_monthly: 6
```

Store `borg_passphrase`, repository passwords, and database passwords in
Ansible Vault. Do not put real credentials in defaults, examples, generated
Markdown, or shell output.

## Main workflow

When `borg_repository` is defined, the role:

1. Validates repository, passphrase, source-directory, and retention inputs.
2. Installs the required Debian packages.
3. Gathers minimal facts when `ansible_distribution` is not already available.
4. Imports `borgbase.ansible_role_borgbackup` with a per-host configuration
   name and cron name.
5. Renders `/etc/borgmatic/{{ inventory_hostname }}.yaml`.
6. Optionally configures MySQL dump support and dump users.
7. Removes the legacy shared Borgmatic config and cron files.
8. Checks the remote repository with `borgmatic info`.
9. Optionally installs proxy-pinger and repository-stat pinger jobs.
10. Initializes the remote repository when the status check fails and
    `borg_repo_delete` is false.

When `borg_repository` is undefined, only a skip message is emitted. The role
does not install Borgmatic in that case.

## Variables

Defaults are defined in `defaults/main.yml`. Variables are normally overridden
from `host_vars` and `group_vars` in the parent repository.

### Repository and backup variables

| Variable | Default | Description |
| --- | --- | --- |
| `borg_repository` | Not defined | Gate for the role. The main block runs only when this variable exists. |
| `borg_repository_host` | Not defined | Remote SSH repository host. Required by preflight. |
| `borg_repository_port` | Not defined | Remote SSH port. Must be greater than zero. |
| `borg_repository_dir` | Not defined | Remote parent directory. Required by preflight. |
| `borg_repository_name` | `{{ inventory_hostname }}` | Repository directory name used during repository initialization. |
| `borg_passphrase` | Not defined | Borg encryption passphrase. Required by preflight and rendered into the config. |
| `borg_backup_encryption_method` | Not defined | Encryption method passed to `borg init`. |
| `borg_repository_password` | Not defined | Optional password used by `sshpass` to install the public key when key authentication fails. Store in Vault. |
| `borg_source_directories` | Not defined | Non-empty list of source directories rendered into the Borgmatic config. |
| `borg_source_excludes` | Not defined | Optional non-empty exclusion patterns rendered into `exclude_patterns`. |
| `borg_retention_policy` | Not defined | Must define `keep_daily`, `keep_weekly`, and `keep_monthly`; may also define `keep_hourly` or `keep_yearly` for upstream/config use. |
| `borg_lock_wait_time` | `300` | Borgmatic lock wait value in the rendered config and initial create command. |
| `borg_repo_delete` | `false` | Prevents the repository initialization task when true. There is no repository deletion task. |
| `wit_borg_borgmatic_version` | `""` | Passed as `borgmatic_version` to the imported Borgbase role, or omitted when empty. |
| `wit_borg_skip_initial_create` | `false` | Prevents starting the background initial `borgmatic create` after repository initialization. |
| `wit_borg_repo_init_timeout` | `600` | Async timeout in seconds for `borg init`. |
| `wit_devmode` | Not defined | When true, prints the `borg_info.failed` value. |

The rendered repository path uses `inventory_hostname` as its final directory
component. The repository initialization commands use `borg_repository_name`.
If those values differ, the configured path and initialized path may not match;
keep them aligned unless this behavior is intentionally changed.

### Borgmatic integration variables

These variables are consumed by the rendered configuration or the imported
Borgbase role but are not defined in this role's defaults:

| Variable | Usage |
| --- | --- |
| `borg_config_dir` | Destination directory supplied by the imported Borgbase role. |
| `borgmatic_timer_cron_name` | Set internally to `borgmatic-{{ inventory_hostname }}` for the imported role. |
| `borgmatic_timer_hour` / `borgmatic_timer_minute` | Upstream Borgbase scheduling variables. |
| `borgmatic_hooks.before_backup` | Rendered as root-level `commands` before-repository hooks. |

The role sets these variables for the imported role:

```yaml
borgmatic_version: "{{ wit_borg_borgmatic_version | default(omit) }}"
borgmatic_config_name: "{{ inventory_hostname }}.yaml"
borgmatic_timer_cron_name: "borgmatic-{{ inventory_hostname }}"
```

The exact package, configuration, and timer defaults for the imported role are
not defined in this repository and must not be inferred here.

## Retention and source configuration

The role renders a non-sectioned Borgmatic configuration with:

- `source_directories` from `borg_source_directories`.
- `repositories` pointing to `ssh://host:port/./directory/inventory_hostname`.
- `label` set to `inventory_hostname`.
- `exclude_patterns` from truthy `borg_source_excludes`, or an empty list.
- `encryption_passphrase` from `borg_passphrase`.
- `lock_wait` from `borg_lock_wait_time`, defaulting to `300` in the template.
- `keep_daily`, `keep_weekly`, and `keep_monthly` from the retention policy,
  each with template fallback values of `7`, `4`, and `6`.
- `keep_yearly` only when it is defined in the retention policy.

The role writes this configuration as root/root mode `0600`:

```text
/etc/borgmatic/<inventory_hostname>.yaml
```

## Remote repository initialization

The role checks the repository with an `expect` task running:

```text
borgmatic info --repository ssh://<host>:<port>/./<directory>/<name>
```

The configured passphrase is supplied to the command. If the check fails and
`borg_repo_delete` is false, `tasks/borg-repo-init.yml` runs.

Initialization performs these steps:

1. Creates `borg_config_dir` with root ownership and mode `0700`.
2. Renders the per-host Borgmatic config again.
3. Derives the repository hostname from `borg_repository_host` by taking the
   text after the final `@`.
4. Runs `ssh-keyscan` against the configured host and port.
5. Adds the scanned key to `~/.ssh/known_hosts` under `[host]:port`.
6. Tests non-interactive public-key SSH access.
7. If that test fails and `borg_repository_password` is non-empty, runs
   `sshpass` and the remote `install-ssh-key` command using the local
   `~/.ssh/id_rsa.pub`.
8. Tests public-key SSH access again when the key-install task changed.
9. Creates the remote repository directory with `mkdir -p` when SSH works.
10. Runs `borg init --encryption=<method>` asynchronously, with the configured
    initialization timeout and five-second polling.
11. Starts a background systemd unit for the initial Borgmatic `create`, unless
    `wit_borg_skip_initial_create` is true.

SSH commands use batch mode, public-key authentication, strict host-key
checking after the scan, one connection attempt, and the configured port. The
initialization block exports `BORG_PASSPHRASE` and a `BORG_RSH` command.

The initial backup is launched with `systemd-run` and is not waited on as a
normal foreground backup. The task prints the generated unit name and example
commands for following logs, checking status, and listing archives.

There is no task that deletes a remote repository. `borg_repo_delete` only
suppresses initialization.

## MySQL dumps

Set `borg_mysql_dump_enabled: true` to include MySQL data in the backup. The
preflight task requires either:

- A non-empty `borg_mysql_databases` list; or
- Legacy `dbname`, `dbuser`, and `dbpass` variables, with optional `dbhost`.

The repository-initialization path additionally asserts that
`borg_mysql_databases` is defined and non-empty and validates each item's name,
username, non-root username, and password.

### MySQL database item fields

| Field | Usage |
| --- | --- |
| `name` | Database name. Required when the list is used. |
| `label` | Optional native Borgmatic database label. |
| `skip_names` | Optional native Borgmatic list. |
| `hostname` | Optional remote host. Localhost values use socket/default behavior. |
| `port` | Optional port, default `3306` for remote database output. |
| `socket_path` | Optional local socket path. |
| `username` | Database user; falls back to `dbuser`. |
| `password` | Database password; falls back to `dbpass`. |
| `password_transport` | Native Borgmatic value; defaults to `pipe` in the template. |
| `options` | Optional mysqldump options. Otherwise `--user=<username>` is used. |

`wit_borg_mysql_dump_ignore_errors` defaults to `true`:

- When true, the source directory `/var/backups/borgmatic/mysql` is added and
  a `mysqldump` command is rendered as a before-repository command for each
  listed database. SQL and error files are written there; the command ends with
  `|| true`, so dump failure does not fail the backup.
- When false, the template uses Borgmatic's native `mysql_databases` section.
  It uses the explicit list when present, otherwise the legacy single-database
  variables when all required values are available.

The soft-dump directory is root/root mode `0700`. The temporary MySQL client
file used by the command is created with `umask 077` and removed afterward.

Set `wit_borg_manage_mysql_dump_users: true` to run
`community.mysql.mysql_user` for each configured database. The managed user is
created on `localhost` with `SELECT,LOCK TABLES,SHOW VIEW,EVENT,TRIGGER`
privileges on `<database>.*`. It uses `mysql_login_unix_socket` or
`/var/run/mysqld/mysqld.sock`.

## Gotify failure notification

Set `wit_borg_gotify_enabled: true` and provide a non-empty
`wit_borg_gotify_token` to add an `after: error` Borgmatic hook. The hook sends
an HTTP POST with `curl` to the configured Gotify `/message` endpoint.

| Variable | Default |
| --- | --- |
| `wit_borg_gotify_enabled` | `false` |
| `wit_borg_gotify_url` | `""` |
| `wit_borg_gotify_token` | `""` |
| `wit_borg_gotify_priority` | `5` |

The URL falls back to `wit_gotify_notify_url` when
`wit_borg_gotify_url` is empty, strips trailing slashes, appends `/message`,
and appends `?token=<token>`. Notification errors are suppressed with `|| true`.
The token is rendered into the root-owned mode `0600` Borgmatic config, so it
must come from Vault-backed variables.

## Proxy pinger

Set `wit_borg_proxy_pinger_enabled: true` and configure
`wit_borg_proxy_pinger_jobs` on a monitoring host to install root cron jobs that
SSH to backup targets and run:

```text
borgmatic --config <remote_config> create
```

A failed command optionally triggers a Gotify notification. A successful
remote create exits zero; the script does not run `check`, `prune`, or
`compact`.

Job fields:

| Field | Required/default | Description |
| --- | --- | --- |
| `ssh_host` | Required | SSH target hostname, FQDN, or IP. |
| `ssh_user` | Optional | Prepended as `<user>@` when non-empty. |
| `remote_config` | Optional | Remote config path. Defaults to `/etc/borgmatic/<name>.yaml`. |
| `remote_config_name` | Optional | Used by the default config expression when set. |
| `name` | Optional | Script and cron identifier; defaults to `ssh_host`. |
| `gotify_url` | Optional | Gotify base URL or `/message` endpoint. |
| `gotify_token` | Optional | Gotify application token. |
| `gotify_title` | Optional | Defaults to `borgmatic proxy pinger`. |
| `gotify_priority` | Optional | Defaults to `5`. |
| `hour` | Optional | Cron hour, default `11`. |
| `minute` | Optional | Cron minute, default `0`. |

The role installs `curl`, scripts under `/usr/local/bin/`, and root cron jobs.
The generated SSH command disables strict host-key checking and uses
`UserKnownHostsFile=/dev/null`; this is an important security limitation.

## Repository statistics pinger

Set `wit_borg_repo_stats_pinger_enabled: true` and configure
`wit_borg_repo_stats_pinger_jobs` on a monitoring host. Each root cron job
SSHes to a target and runs:

```text
borgmatic --config <remote_config> info --archive latest --json
borgmatic --config <remote_config> repo-info --json
```

The script parses the JSON output, calculates the age of the latest archive,
and sends a Gotify notification when the age exceeds the configured threshold
or when SSH, Borgmatic, or JSON parsing fails.

| Variable | Default |
| --- | --- |
| `wit_borg_repo_stats_pinger_enabled` | `false` |
| `wit_borg_repo_stats_pinger_jobs` | `[]` |
| `wit_borg_repo_stats_hours` | `56` |

The job fields are the same as the proxy pinger, with these additional/default
behaviors:

- `stale_hours` overrides `wit_borg_repo_stats_hours` for one job.
- `gotify_title` defaults to `borg repo stats`.
- `hour` defaults to `12`.
- `minute` defaults to `0`.

The notification includes the last archive end time, age, repository last
modified time, total repository size, and unique repository size when the
backup is stale. Sizes are displayed in GiB.

The stats script also disables strict SSH host-key checking and discards the
remote host key, just like the proxy pinger.

## Tags

- `always`: applied to the minimal fact-gathering task needed by the imported
  Borgbase role.
- `borgmatic`: applied to the role's rendered configuration, MySQL support,
  repository initialization, and proxy/stat pinger tasks.

The role does not define dedicated tags for repository checks, dependency
installation, or legacy-file removal. The imported Borgbase role has its own
behavior and tags, which are not defined in this repository.

## Generated files and cleanup

The role manages:

- `/etc/borgmatic/<inventory_hostname>.yaml`, root/root mode `0600`.
- `/var/backups/borgmatic/mysql`, root/root mode `0700` when soft MySQL dumps
  are enabled.
- `/usr/local/bin/wit-borg-proxy-pinger-<name>` with mode `0755`.
- `/usr/local/bin/wit-borg-repo-stats-pinger-<name>` with mode `0755`.
- Root cron entries for enabled pinger jobs.
- `/etc/crowdsec` is not managed by this role.

It removes these legacy shared files when the main block runs:

- `/etc/borgmatic/config.yaml`
- `/etc/cron.d/borgmatic`

## Testing and safe validation

The repository contains a legacy Molecule scenario using the Podman driver and
a CentOS 8 image. Its converge play includes a role named `wit.`, and its
verify play contains only an example assertion. The repository also contains a
legacy `tests/test.yml` referencing `wit.`. These files do not accurately
exercise the current `wit.borg` role without correction.

Do not run Molecule or an Ansible playbook for documentation review. Safe checks
include:

```text
yamllint .
ansible-lint .
```

A Markdown linter may be used if installed. Fenced YAML examples should also be
parsed, and existing lint failures should be reported separately from
 documentation changes.

## Limitations and known discrepancies

- `meta/main.yml` declares no dependency although the role imports
  `borgbase.ansible_role_borgbackup` and the main task comment says it requires
  `wit.postgresql`.
- The main role gate uses `borg_repository`, but the defaults do not define it.
- `borg_repository_name` is used for initialization while the rendered config
  uses `inventory_hostname` in the repository path.
- `borg_repo_delete` prevents initialization but does not delete repositories.
- Several defaults are passed to or expected from the imported Borgbase role;
  its implementation is not present in this repository.
- The `borgbase.ansible_role_borgbackup` version and timer defaults cannot be
  verified from this role repository.
- The pinger scripts deliberately disable SSH host-key verification.
- The source has a TODO to test the SSH connection before initialization,
  although initialization currently performs SSH checks.
- The Molecule and legacy test fixtures reference `wit.` instead of
  `wit.borg`.
