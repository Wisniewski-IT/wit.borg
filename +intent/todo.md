## Implementation discrepancies recorded
meta/main.yml declares no dependency even though the role imports borgbase.ansible_role_borgbackup.
The role gate requires externally defined borg_repository.
borg_repository_name and the rendered repository path use different naming sources.
borg_repo_delete prevents initialization but does not delete repositories.
Several defaults are unused locally or belong to the imported Borgbase role.
Bouncer-like upstream version behavior is not relevant; Borgmatic upstream defaults cannot be verified locally.
Pinger scripts disable SSH host-key verification.
MySQL behavior differs depending on wit_borg_mysql_dump_ignore_errors.
Molecule and legacy test fixtures reference wit. instead of wit.borg.
The Molecule verifier contains only an example assertion.

## Validation
ansible-lint . reported 108 pre-existing violations.
yamllint . reported pre-existing formatting and metadata violations.
No Markdown linter is installed.

- find a place to store the borg repository keys, remove key output from log
- find a way to check if backups are actually there and notify when