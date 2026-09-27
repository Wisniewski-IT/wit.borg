# wit.borg: AI implementation guide

This document is operational guidance for AI agents modifying the role. The
Ansible tasks and templates are the source of truth. Read them before changing
behavior or documenting a variable. Do not infer upstream Borgmatic defaults
from this role.

## Role boundary

`wit.borg` configures Borgmatic backups for a remote SSH Borg repository. It
imports `borgbase.ansible_role_borgbackup` for Borgmatic installation and
scheduling, renders an additional per-host configuration, checks/initializes
the repository, and optionally installs monitoring cron jobs.

The role also has optional paths for:

- MySQL dumps and local MySQL dump-user creation.
- Gotify notifications after backup errors.
- A proxy pinger that runs remote `borgmatic create`.
- A repository-statistics pinger that checks archive age and repository size.

It is not a standalone implementation of Borgmatic installation. The upstream
Borgbase role is external to this repository and is an input dependency even
though `meta/main.yml` does not declare it.

## Source-of-truth map

| Behavior | Source |
| --- | --- |
| Role defaults | `defaults/main.yml` |
| Role variables | `vars/main.yml` |
| Main gate and task order | `tasks/main.yml` |
| Input assertions | `tasks/preflight.yml` |
| Debian dependency installation | `tasks/borg-dependencies.yml` |
| Repository status check | `tasks/borg-repo-check.yml` |
| Repository initialization and SSH setup | `tasks/borg-repo-init.yml` |
| MySQL user management | `tasks/mysql-dump-user.yml` |
| Proxy pinger installation | `tasks/proxy-pinger.yml` |
| Repository stats pinger installation | `tasks/repo-stats-pinger.yml` |
| Borgmatic configuration | `templates/config.j2` |
| Proxy pinger script | `templates/proxy-pinger.sh.j2` |
| Repository stats script | `templates/repo-stats-pinger.sh.j2` |
| External role integration | `tasks/main.yml` import of `borgbase.ansible_role_borgbackup` |
| Metadata and declared dependencies | `meta/main.yml` |
| Test fixtures | `molecule/default/` and `tests/test.yml` |
| Local contribution rules | `.windsurfrules` |

There are no handlers with tasks, role-local `files/`, plugins, filters, or
lookups. `handlers/main.yml` contains only its header comment.

## Entry point and task graph

`tasks/main.yml` is the default entry point:

1. If `borg_repository` is undefined, print a skip message and stop the main
   block.
2. If defined, import `preflight.yml`.
3. Import `borg-dependencies.yml`.
4. Gather minimal facts only if `ansible_distribution` is undefined, tagged
   `always`.
5. Import `borgbase.ansible_role_borgbackup`, passing the Borgmatic version,
   per-host config name, and per-host timer cron name.
6. Render `config.j2` to the upstream role's `borg_config_dir`.
7. Optionally create the soft MySQL dump directory and import MySQL user tasks.
8. Remove legacy shared Borgmatic config and cron files.
9. Import `borg-repo-check.yml` and register `borg_info`.
10. Optionally import `proxy-pinger.yml`.
11. Optionally import `repo-stats-pinger.yml`.
12. Import `borg-repo-init.yml` only when `not borg_repo_delete` and
    `borg_info.failed == true`.

All imported tasks are evaluated inside the `borg_repository is defined` block.
Do not assume optional features run when the role is skipped.

## Required inputs and precedence

The role itself defines only the defaults in `defaults/main.yml`; `vars/main.yml`
has no variables. Parent `host_vars` and `group_vars` override these defaults.
The main block requires `borg_repository` to exist, but it is not a role default.

`preflight.yml` asserts that these are present and non-empty:

- `borg_repository_host`
- `borg_repository_port` greater than zero
- `borg_repository_dir`
- `borg_repository_name`
- `borg_passphrase`
- `borg_source_directories` with at least one item
- `borg_retention_policy.keep_daily`
- `borg_retention_policy.keep_weekly`
- `borg_retention_policy.keep_monthly`

When MySQL dumps are enabled, preflight accepts either a non-empty
`borg_mysql_databases` list or legacy `dbname`, `dbuser`, and `dbpass` values.
The repository-init path is stricter and requires a non-empty
`borg_mysql_databases` list.

Inspect parent inventory before changing precedence assumptions. The current
repository supplies values such as repository host, port, directory,
passphrase, encryption method, source directories, retention, MySQL settings,
and pinger jobs from host variables and Vault references.

## Defaults and runtime variables

Defaults in `defaults/main.yml` are:

- `wit_borg_borgmatic_version: ""`
- `borg_repo_delete: false`
- `borg_repository_name: "{{ inventory_hostname }}"`
- `borg_lock_wait_time: 300`
- `borg_mysql_dump_enabled: false`
- `borg_mysql_databases: []`
- `wit_borg_mysql_dump_ignore_errors: true`
- `wit_borg_skip_initial_create: false`
- `wit_borg_repo_init_timeout: 600`
- `wit_borg_manage_mysql_dump_users: false`
- `wit_borg_gotify_enabled: false`
- `wit_borg_gotify_url: ""`
- `wit_borg_gotify_token: ""`
- `wit_borg_gotify_priority: 5`
- `wit_borg_proxy_pinger_enabled: false`
- `wit_borg_proxy_pinger_jobs: []`
- `wit_borg_repo_stats_hours: 56`
- `wit_borg_repo_stats_pinger_enabled: false`
- `wit_borg_repo_stats_pinger_jobs: []`

The following are used but not defined in this role's defaults:

- Required backup inputs such as `borg_repository`, `borg_repository_host`,
  `borg_repository_port`, `borg_repository_dir`, `borg_passphrase`,
  `borg_backup_encryption_method`, `borg_source_directories`, and
  `borg_retention_policy`.
- Optional `borg_repository_password`, `borg_source_excludes`,
  `borgmatic_hooks`, `borg_config_dir`, `borg_backup_encryption_key`,
  `borgmatic_timer_hour`, and `borgmatic_timer_minute`.
- Legacy MySQL `dbname`, `dbhost`, `dbuser`, and `dbpass`.
- `mysql_login_unix_socket`.
- `wit_devmode`.
- `wit_gotify_notify_url` as the Gotify URL fallback.

Do not claim a default for any of these unless the upstream role or parent
repository is inspected and that default is explicitly verified.

## Borgmatic configuration contract

`templates/config.j2` writes a non-sectioned Borgmatic YAML file. It renders:

- Each `borg_source_directories` item.
- The remote repository using `borg_repository_host`,
  `borg_repository_port`, `borg_repository_dir`, and `inventory_hostname`.
- `label: inventory_hostname`.
- Truthy `borg_source_excludes`, or `exclude_patterns: []`.
- Optional soft MySQL dump directory.
- Optional native `mysql_databases` configuration.
- `encryption_passphrase` from `borg_passphrase`.
- `lock_wait` from `borg_lock_wait_time`.
- Retention keys from `borg_retention_policy`.
- Optional command hooks from `borgmatic_hooks.before_backup`.
- Optional soft-dump commands.
- Optional Gotify `after: error` command.

The main task writes the file to:

```text
{{ borg_config_dir }}/{{ inventory_hostname }}.yaml
```

with root ownership and mode `0600`. The initialization task renders the same
file again and only sets its destination, without explicitly setting owner,
group, or mode.

The repository path in the rendered config ends in `inventory_hostname`, while
repository initialization uses `borg_repository_name`. This mismatch is
currently possible if the variables differ. Preserve or explicitly address this
behavior when modifying repository naming.

## Repository status and initialization

`borg-repo-check.yml` uses the `expect` module to run `borgmatic info` against:

```text
ssh://<host>:<port>/./<directory>/<borg_repository_name>
```

It responds with `borg_passphrase` and stores `borg_info`. Any exception enters
a rescue task that sets `borg_info.failed = true`. When `wit_devmode == true`,
the failed state is printed.

If the check failed and `borg_repo_delete` is false, `borg-repo-init.yml`:

1. Creates `borg_config_dir` root/root mode `0700`.
2. Renders the config.
3. Derives a hostname from the portion after the final `@` in
   `borg_repository_host`.
4. Runs `ssh-keyscan -p <port> -T 10 <hostname>`.
5. Adds the output to `~/.ssh/known_hosts` under `[hostname]:port`.
6. Tests public-key SSH access with strict host-key checking.
7. If SSH fails and `borg_repository_password` is non-empty, uses `sshpass -e`
   with `SSHPASS` to run `install-ssh-key < ~/.ssh/id_rsa.pub`.
8. Tests SSH again if the key-install task changed.
9. Runs remote `mkdir -p <borg_repository_dir>/<borg_repository_name>` when SSH
   succeeds.
10. Runs `borg init --encryption={{ borg_backup_encryption_method }}`
    asynchronously with `wit_borg_repo_init_timeout` and five-second polling.
11. Runs a background `systemd-run` Borgmatic create command unless
    `wit_borg_skip_initial_create` is true.

`BORG_PASSPHRASE` and `BORG_RSH` are set in the initialization block. The
initial create is launched as a background systemd unit and is not a completed
backup at the time Ansible finishes.

`borg_repo_delete` does not delete anything. It only prevents the initialization
import. Do not document or implement repository deletion without a separate,
explicitly reviewed feature.

## MySQL behavior

When `borg_mysql_dump_enabled` is true:

- `preflight.yml` requires either `borg_mysql_databases` or legacy single-
  database variables.
- `borg-repo-init.yml` requires a non-empty `borg_mysql_databases` list and
  validates `name`, username, non-root username, and password.
- With `wit_borg_mysql_dump_ignore_errors: true`, `config.j2` adds a
  before-repository shell command per listed database. It writes SQL and error
  files below `/var/backups/borgmatic/mysql` and ends the dump command with
  `|| true`.
- With `wit_borg_mysql_dump_ignore_errors: false`, it renders Borgmatic's
  native `mysql_databases` section from the list or legacy values.
- `wit_borg_manage_mysql_dump_users: true` enables
  `community.mysql.mysql_user` for each listed database, with local socket
  login and database-specific SELECT/lock/view/event/trigger privileges.

The database item fields read by the template are `name`, `label`,
`skip_names`, `hostname`, `port`, `socket_path`, `username`, `password`,
`password_transport`, and `options`. Passwords must be Vault-backed.

## Optional pingers

### Proxy pinger

When `wit_borg_proxy_pinger_enabled` is true, `proxy-pinger.yml` installs
`curl`, renders one mode `0755` script per `wit_borg_proxy_pinger_jobs` item
under `/usr/local/bin/`, and creates root cron entries. The script SSHes to the
job target and runs `borgmatic --config <remote_config> create`. On failure it
optionally POSTs a Gotify message and exits 1.

Job keys read by the template/task are `ssh_host` (required), `ssh_user`,
`remote_config`, `remote_config_name`, `name`, `gotify_url`, `gotify_token`,
`gotify_title`, `gotify_priority`, `hour`, and `minute`. Defaults are name from
`ssh_host`, title `borgmatic proxy pinger`, priority `5`, hour `11`, and minute
`0`.

The script uses `StrictHostKeyChecking=no` and
`UserKnownHostsFile=/dev/null`. This is a security-relevant behavior and must
not be described as verified host-key authentication.

### Repository stats pinger

When `wit_borg_repo_stats_pinger_enabled` is true, the role installs `curl` and
`python3`, renders mode `0755` scripts, and creates root cron entries. The
script runs remote `borgmatic info --archive latest --json` and
`borgmatic repo-info --json`, parses archive age and repository sizes, and
optionally notifies Gotify.

Job keys are the proxy fields plus `stale_hours`. The threshold defaults to
`wit_borg_repo_stats_hours` (`56` by default), and a job-specific
`stale_hours` wins. Default cron values are hour `12` and minute `0`; title
default is `borg repo stats`, priority default is `5`.

The script treats an archive older than the threshold as stale, reports
`UNKNOWN` for missing archive time, and notifies on SSH, command, or JSON parse
failures. It uses the same disabled SSH host-key verification as the proxy
pinger.

## Tags

- `always`: the minimal fact-gathering task when `ansible_distribution` is
  missing.
- `borgmatic`: configuration, MySQL, repository initialization, and pinger
  tasks.

The role does not define separate tags for dependency installation, repository
status, or legacy-file cleanup. Tags from the imported Borgbase role are not
specified by this repository.

## Security requirements

- Keep `borg_passphrase`, `borg_repository_password`, MySQL passwords, and
  Gotify tokens in Ansible Vault.
- The Borgmatic configuration is mode `0600`, but it contains the passphrase,
  database credentials, and possibly a Gotify token. Do not weaken its mode.
- SSH key installation uses `sshpass` and an environment variable when the
  optional repository password is supplied.
- Pinger scripts embed Gotify tokens and target details and are installed mode
  `0755`; avoid placing secrets in job definitions outside Vault-backed vars.
- The pinger scripts disable SSH host-key checking. Do not claim the pingers
  protect against a changed or impersonated host key.
- Do not expose passwords in diagnostics. The initial repository task redacts
  displayed MySQL passwords, but the rendered config still contains them.

## Testing and known discrepancies

The role's Molecule fixture uses Podman and a CentOS 8 image, but the role's
package task is Debian-specific and the converge play refers to `wit.` rather
than `wit.borg`. The verifier is only an example assertion. The legacy
`tests/test.yml` also refers to `wit.`. Treat these fixtures as stale until
verified against the actual role name and environment.

The following implementation facts must be preserved in documentation:

- `meta/main.yml` has no dependencies even though the role imports the Borgbase
  role and the main comment mentions `wit.postgresql`.
- Borgbase role defaults and exact version behavior are not defined locally.
- The role gate requires externally defined `borg_repository`.
- `borg_repo_delete` is not deletion functionality.
- Initialization and rendered repository paths use different name variables.
- Pinger host-key verification is disabled.
- The source contains a TODO about testing SSH before initialization, despite
  current initialization SSH checks.

## Safe modification workflow

1. Read `defaults/main.yml`, `tasks/main.yml`, the relevant imported task, and
   every referenced template before editing.
2. Inspect parent host/group variables to distinguish role defaults from local
   configuration.
3. Trace a variable from input through Jinja rendering, shell command, or
   imported-role argument before documenting or renaming it.
4. Preserve comments, TODOs, tags, conditions, privilege escalation, and
   failure behavior unless the user explicitly requests a functional change.
5. Do not add a pinger field without updating both its task loop and shell
   template.
6. Do not add a database field without tracing both soft-dump and native
   Borgmatic modes.
7. Do not add upstream Borgbase defaults to this role's documentation unless
   the imported role source is available and inspected.
8. Do not add or improve repository deletion behavior under the existing
   `borg_repo_delete` name without explicit confirmation and a safety review.
9. Never run an Ansible playbook or Molecule during documentation-only work.

## Safe verification

Use checks that do not execute a playbook:

```text
yamllint .
ansible-lint .
```

For documentation-only changes, parse fenced YAML examples, check Markdown
structure, inspect the role-submodule diff, and report pre-existing lint errors
separately from current documentation changes.
