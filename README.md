# Role Name
https://github.com/papanito/ansible-role-borg?tab=readme-ov-file
A brief description of the role goes here.

## Requirements

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

## Role Variables

A description of the settable variables for this role should go here, including any variables that are in defaults/main.yml, vars/main.yml, and any variables that can/should be set via parameters to the role. Any variables that are read from other roles and/or the global scope (ie. hostvars, group vars, etc.) should be mentioned here as well.

### Borgmatic config + scheduling

This role installs Borgmatic via `borgbase.ansible_role_borgbackup` and configures Borgmatic with per-host files to avoid overwriting when multiple backups are configured on the same server.

- Borgmatic config file: `/etc/borgmatic/{{ inventory_hostname }}.yaml`
- Cron file: `/etc/cron.d/borgmatic-{{ inventory_hostname }}`

Cron schedule defaults (when not overridden):

- Runs daily at a per-host randomized time.
- The defaults are provided by the upstream role and are stable per host (seeded by `inventory_hostname`).
- `borgmatic_timer_hour`: random in `0..4`
- `borgmatic_timer_minute`: random in `0..59`

To see the effective schedule on the host:

```bash
sudo cat /etc/cron.d/borgmatic-{{ inventory_hostname }}
```

To override the schedule, set the following variables for the host:

```yaml
borgmatic_timer_hour: "2"
borgmatic_timer_minute: "0"
```

### Skip initial backup during provisioning

By default, when a Borg repository does not exist yet, the role initializes it and then starts an initial `borgmatic create` run via `systemd-run`.

For large hosts where the first backup may take a very long time (and you want provisioning to finish quickly), you can skip starting this initial `create` run during the Ansible execution.

Variable:

- `wit_borg_skip_initial_create` (default: `false`)

Example in `host_vars/<host>/vars.yml`:

```yaml
wit_borg_skip_initial_create: true
```

Legacy shared files are removed (if present):

- `/etc/borgmatic/config.yaml`
- `/etc/cron.d/borgmatic`

### Manual backup

Run a backup manually on the target host using the per-host Borgmatic config:

```bash
sudo borgmatic -c /etc/borgmatic/{{ inventory_hostname }}.yaml -v 1
```

If you want to verify the cron schedule, inspect the cron file:

```bash
sudo cat /etc/cron.d/borgmatic-{{ inventory_hostname }}
```

### Borgmatic MySQL dumps

MySQL database dumps can be included in the borgmatic backup via the native borgmatic `mysql_databases` feature.

To enable it per host:

- Set `borg_mysql_dump_enabled: true`
- Either provide a full `borg_mysql_databases` list, or rely on the fallback variables `dbname`, `dbhost`, `dbuser`, `dbpass`

Example (recommended) in `host_vars/<host>/vars.yml`:

```yaml
borg_mysql_dump_enabled: true

borg_mysql_databases:
  - name: "{{ dbname }}"
    hostname: "{{ dbhost }}"
    port: 3306
    username: "{{ dbuser }}"
    password: "{{ dbpass }}"
    password_transport: pipe
```

Notes:

- `username`/`password` should be a dedicated MySQL user that has permissions to run `mysqldump` for the database.
- Store secrets (e.g. the MySQL dump password) in the host/group `vault.yml` and reference them from `vars.yml`.

### Proxy pinger (run borgmatic remotely + Gotify on failure)

This role can optionally install a cronjob on a separate machine (monitoring host) that:

- connects via SSH to a target host
- runs `borgmatic --config <file> create`
- sends a Gotify notification when the command fails

What it verifies:

- SSH connectivity and non-interactive authentication from the monitoring host to the target host.
- The target host can run `borgmatic create` successfully using the specified config.

What it does not verify:

- It does not run `borgmatic check`, `prune`, or `compact`.
- It does not validate backup contents beyond the fact that `borgmatic create` completes successfully.

Variables (set on the monitoring host):

- `wit_borg_proxy_pinger_enabled: true`
- `wit_borg_proxy_pinger_jobs`: list of jobs

Example in `host_vars/<monitor-host>/vars.yml`:

```yaml
wit_borg_proxy_pinger_enabled: true

wit_borg_proxy_pinger_jobs:
  - ssh_host: "domain.com"
    ssh_user: "root"
    remote_config: "/etc/borgmatic/domain.com.yaml"
    gotify_url: "https://gotify.example.org/message"
    gotify_token: "{{ vault_gotify_token_borgmatic }}"
    gotify_title: "borgmatic"
    gotify_priority: 5
    hour: "2"
    minute: "0"
```

Job fields:

- `ssh_host` (required): hostname/FQDN/IP of the target host.
- `ssh_user` (optional): SSH user to connect as. If omitted, SSH defaults apply.
- `remote_config` (optional): borgmatic config path on the target host.
- `name` (optional): identifier for the cron entry and script name. If omitted it defaults to `ssh_host`.
- `gotify_url` (optional): Gotify base URL or the full `/message` endpoint.
- `gotify_token` (optional): Gotify application token.
- `gotify_title` (optional): Title used for Gotify notifications.
- `gotify_priority` (optional): Priority used for Gotify notifications.
- `hour`/`minute` (optional): cron schedule.

Timing:

- If you set `hour`/`minute` in a job, those values are used for the cron schedule.
- If you omit them, the role defaults are used:
  - `minute`: `0`
  - `hour`: `11`

Notes:

- `gotify_token` is a secret and should be stored in `vault.yml`.
- SSH key-based auth from the monitoring host to the target host must be set up.

### Repo stats pinger (stale backup + repo size)

This role can optionally install a cronjob on a separate machine (monitoring host) that:

- connects via SSH to a target host
- retrieves the latest archive timestamp via `borgmatic info --archive latest --json`
- retrieves repository size information via `borgmatic repo-info --json`
- sends a Gotify notification when the latest archive is older than the configured threshold

Variables (set on the monitoring host):

- `wit_borg_repo_stats_pinger_enabled: true`
- `wit_borg_repo_stats_pinger_jobs`: list of jobs
- `wit_borg_repo_stats_hours`: default staleness threshold in hours (default: `56`)

Example in `host_vars/<monitor-host>/vars.yml`:

```yaml
wit_borg_repo_stats_pinger_enabled: true

wit_borg_repo_stats_hours: 56

wit_borg_repo_stats_pinger_jobs:
  - ssh_host: "domain.com"
    ssh_user: "root"
    remote_config: "/etc/borgmatic/domain.com.yaml"
    stale_hours: 56
    gotify_url: "https://gotify.example.org/message"
    gotify_token: "{{ vault_gotify_token_borgmatic }}"
    gotify_title: "borg repo stats"
    gotify_priority: 5
    hour: "12"
    minute: "0"
```

Job fields:

- `ssh_host` (required): hostname/FQDN/IP of the target host.
- `ssh_user` (optional): SSH user to connect as.
- `remote_config` (optional): borgmatic config path on the target host.
- `name` (optional): identifier for the cron entry and script name. If omitted it defaults to `ssh_host`.
- `stale_hours` (optional): override staleness threshold for this job (defaults to `wit_borg_repo_stats_hours`).
- `gotify_url`/`gotify_token`/`gotify_title`/`gotify_priority`: Gotify notification settings.
- `hour`/`minute` (optional): cron schedule. Defaults: `hour=12`, `minute=0`.

## Dependencies

A list of other roles hosted on Galaxy should go here, plus any details in regards to parameters that may need to be set for other roles, or variables that are used from other roles.

## Example Playbook

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:

    - hosts: servers
      roles:
         - { role: username.rolename, x: 42 }

## License

BSD

## Author Information

An optional section for the role authors to include contact information, or a website (HTML is not allowed).

# Ansible Role: common

An Ansible role that manages aedar basic configuration settings on Ubuntu based systems.
https://docs.ansible.com/ansible/latest/user_guide/playbooks_reuse_roles.html
git://bitbucket.org/witconsult/aedar-semaphore.git

t2todL:

- name: Set hostname
  ansible.builtin.hostname:
  name: "{{ common_hostname }}"
  when: common_hostname is not none

  - name: "Ping hosts"
    action: ping

## Supported OS

- Ubuntu

## Role Variables

## Dependencies

## Preparations

### ansible configuration

/etc/ansible/ansible.cfg
depreciation_warnings: False
remote_tmp = ~/.ansible/tmp
local_tmp = ~/.ansible/tmp

### copy ssh key (from main)

### copy ssh id

potentially create root password and allow ssh login as root:

`sudo passwd root sudo sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/' /etc/ssh/sshd_config sudo systemctl restart ssh`

`ssh-copy-id -i ./.ssh/id_rsa.pub user@server`

### install python & ansible

````sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get install -y python3.8 python3-pip virtualenv

sudo apt-add-repository ppa:ansible/ansible
sudo apt-get update
sudo apt-get install ansible -y```
````
