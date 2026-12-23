# homelab-ansible-role-configure-system

[![Lint](https://github.com/iamrobertyoung/homelab-ansible-role-configure-system/actions/workflows/lint.yml/badge.svg)](https://github.com/iamrobertyoung/homelab-ansible-role-configure-system/actions/workflows/lint.yml)
[![Release](https://github.com/iamrobertyoung/homelab-ansible-role-configure-system/actions/workflows/release.yml/badge.svg)](https://github.com/iamrobertyoung/homelab-ansible-role-configure-system/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Ansible role for configuring homelab systems. Handles package updates and cleanup, hostname configuration, log rotation, and system maintenance tasks.

## Requirements

- Ansible >= 2.15
- Target: Ubuntu (focal, jammy, noble) or Debian (bullseye, bookworm, trixie)

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `configure_system_hostname` | *undefined* | Hostname to set (required for hostname tasks) |
| `configure_system_reboot_after_update` | `true` | Reboot automatically if required after package updates |
| `configure_system_log_retention_days` | `30` | Not used by any task |
| `configure_system_journal_retention_days` | `30` | Days to retain systemd journal |
| `configure_system_logrotate_rotate_count` | `10` | Not used by any task |
| `configure_system_docker_log_max_size` | `"100m"` | Not used by any task |
| `configure_system_docker_log_max_file` | `"3"` | Not used by any task |
| `configure_system_tmp_cleanup_days` | `30` | Delete files in /tmp older than this |
| `configure_system_ci_user` | `ansible` | User GitHub Actions logs in as |
| `configure_system_ci_authorized_keys` | homelab CI key | Public keys authorized for `configure_system_ci_user` |

## Tags

- `ci_access` - Authorize the CI key for the CI user
- A tag the playbook sets on the role itself - All tasks

The role's other tags, `packages`, `updates`, `hostname` and `maintenance`, run none of their tasks: they are set on `include_tasks`, which does not pass them to the included tasks.

## Usage

### Install via requirements.yml

```yaml
- src: git@github.com:iamrobertyoung/homelab-ansible-role-configure-system.git
  scm: git
  version: main
  name: configure_system
```

```bash
ansible-galaxy install -r requirements.yml
```

### Example Playbook

```yaml
- hosts: servers
  become: true
  roles:
    - role: configure_system
```

### Override defaults

```yaml
- hosts: servers
  become: true
  roles:
    - role: configure_system
      vars:
        configure_system_hostname: myserver
        configure_system_reboot_after_update: false
        configure_system_journal_retention_days: 14
```

## What Gets Configured

- System packages installed (curl, gpg, net-tools, acl, vim, git, htop, nfs-common)
- APT packages updated with safe upgrade
- Unneeded packages removed (see [Package cleanup](#package-cleanup))
- Hostname configuration (if specified)
- Systemd journal retention settings
- Logrotate installed and run
- /tmp directory cleanup cron job
- CI key authorized for the CI user

### Package cleanup

Before and after the upgrade, every run removes **every** automatically installed package that nothing needs any more, not only old kernels, as `apt-get autoremove` does. This keeps old kernels from filling `/boot`; apt itself keeps the running and newest kernels. Configuration files of removed packages are kept.

To keep a package that was installed only as a dependency, mark it as manually installed with `apt-mark manual <package>`.

## License

MIT
