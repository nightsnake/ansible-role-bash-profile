# ansible-role-bash-profile

An Ansible role that deploys a customized `.bashrc` to selected users, with a
fancy two-line color prompt (hostname, working directory, time, git branch,
Python virtualenv name), handy aliases and tuned history settings.

## Features

* Multi-line colored prompt (`┌[ host: cwd ]` / `└[ (time) user ]->`) with the
  current **git branch** and active **Python virtualenv** shown inline.
* Root gets a red prompt, regular users a green one.
* Configurable aliases (with `--color=auto` where appropriate).
* Bash completion, `dircolors` support and a sane history configuration.
* Per-user deployment: the role only touches the users listed in
  `affected_users`, and warns about any that do not exist.
* A `backup: true` copy of the previous `.bashrc` is kept alongside.

## Requirements

* Ansible-core **2.14+**.
* Root access — run with `become: true`.
* Target users must already exist on the host.
* `git` on the target (optional — only used to show the branch in the prompt).

## Role variables

| Variable | Default | Description |
| --- | --- | --- |
| `affected_users` | `[root, ansible]` | Users whose `.bashrc` will be replaced. |
| `aliases` | see below | List of aliases to add. |
| `bash_completion_enabled` | `true` | Source the system-wide bash completion. |
| `history_control` | `ignoreboth` | `HISTCONTROL` value. |
| `history_size` | `1000` | `HISTSIZE`. |
| `history_file_size` | `2000` | `HISTFILESIZE`. |
| `history_time_format` | `"%Y/%m/%d %T "` | `HISTTIMEFORMAT` value. |
| `user_custom_entries` | `""` | Extra raw lines appended verbatim. |
| `prompt_command` | `""` | Extra command(s) appended to `PROMPT_COMMAND` (after the prompt updater and history flush). |

### Aliases

Each alias is a dict with `alias`, `command` and `color` (when `true`,
`--color=auto` is appended):

```yaml
aliases:
  - { alias: "ls", command: "ls", color: true }
  - { alias: "grep", command: "grep", color: true }
  - { alias: "ll", command: "ls -alF", color: false }
  - { alias: "la", command: "ls -A", color: false }
  - { alias: "l", command: "ls -CF", color: false }
  - { alias: "lz", command: "ls -Z", color: false }
```

## Example playbook

```yaml
- name: Deploy a customized bash prompt
  hosts: all
  become: true
  roles:
    - ansible-role-bash-profile
```

With custom users, aliases and extra entries:

```yaml
- name: Deploy bash prompt to a subset of users
  hosts: all
  become: true
  vars:
    affected_users:
      - root
      - deploy
    aliases:
      - { alias: "ll", command: "ls -alF", color: false }
      - { alias: "gs", command: "git status", color: false }
    history_size: 5000
    user_custom_entries: |
      # auto-attach tmux on ssh
      if [[ -n "$PS1" ]] && [[ -z "$TMUX" ]] && [[ -n "$SSH_CONNECTION" ]]; then
          tmux attach-session -t main || tmux new-session -s main
      fi
  roles:
    - ansible-role-bash-profile
```

## Detected behaviour notes

* The role looks up each user in `affected_users` via `getent`; users that do
  not exist are skipped with a warning, so it is safe to list users that are
  only present on some hosts.
* The previous `.bashrc` is preserved with a timestamped backup by Ansible.
* `.bashrc` is written with `0644` permissions, owned by the target user.
* **History is flushed to disk after every command** (`history -a` runs from
  `PROMPT_COMMAND`). Without this, bash only writes history on a clean exit, so
  an unclean exit — an unexpected reboot, a `tmux` server being killed, a
  dropped SSH connection — silently discards everything typed since the last
  flush. This matters especially when auto-attaching `tmux` on login (see the
  example above), because the interactive shell then never exits cleanly.
* `PROMPT_COMMAND` always runs the prompt updater (`__update_ps1`) and the
  history flush (`history -a`); set `prompt_command` to append extra hooks
  (e.g. `history -c; history -r` to share history across simultaneous shells).

## Testing (molecule)

A [molecule](https://ansible.readthedocs.io/projects/molecule/) scenario runs
the role against Debian 12 and Ubuntu 24.04 containers and verifies that:

* `.bashrc` is deployed to `root` and a test user with correct ownership and
  permissions.
* The prompt function, aliases and git-branch helper are present.
* The generated `.bashrc` is syntactically valid (`bash -n`).
* The prompt functions load in an interactive shell without errors.
* A regression check asserts the file does **not** re-source `/etc/profile`
  (see the bug note below).
* A functional test starts an interactive shell, feeds it a command, SIGKILLs
  it (simulating an unexpected reboot) and asserts the command is already in
  `.bash_history` — proving the per-command flush works.

```bash
molecule test -s default
```

## License

MIT

## Author

nightsnake
