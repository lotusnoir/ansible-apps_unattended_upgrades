# ansible-apps_unattended_upgrades

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_unattended_upgrades-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_unattended_upgrades)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_unattended_upgrades.svg)](https://github.com/lotusnoir/ansible-apps_unattended_upgrades/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_unattended_upgrades?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_unattended_upgrades)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_unattended_upgrades)](https://galaxy.ansible.com/lotusnoir/apps_unattended_upgrades)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Installs and configures unattended-upgrades, which applies the security updates of Debian and Ubuntu automatically: periodic tasks (`20auto-upgrades`) and upgrade policy (`50unattended-upgrades`), with an optional automatic reboot.

Fork of verboEse/ansible-role-unattended-upgrades. Only security updates are installed by default. The upgrades are started by the APT timers of the distribution (`apt-daily.timer` and `apt-daily-upgrade.timer`).

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 51.6 s | 19.9 s | 1 |
| debian12 | 68.0 s | 18.5 s | 1 |
| debian13 | 52.0 s | 23.5 s | 1 |
| ubuntu22 | 135.9 s | 49.6 s | 1 |
| ubuntu24 | 135.5 s | 48.2 s | 1 |
| ubuntu26 | 117.8 s | 47.7 s | 1 |
| **Mean** | **93.5 s** | **34.6 s** | 6 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Core behavior

| Variable | Default | Description |
|----------|---------|--------------|
| `unattended_origins_patterns` | not set (security repository of the distribution) | List of the origins to upgrade from, e.g. `origin=Debian,codename=${distro_codename},label=Debian`. Replaces the default list. |
| `unattended_package_blacklist` | `[]` | List of regular expressions, matched at the beginning of the package names, excluded from automatic upgrades (Unattended-Upgrade::Package-Blacklist). |
| `unattended_autofix_interrupted_dpkg` | `true` | Runs dpkg --force-confold --configure -a to recover from an unclean dpkg exit before upgrading, ensuring updates keep being installed. |
| `unattended_minimal_steps` | `true` | Splits the upgrade into the smallest possible chunks so it can be interrupted with SIGUSR1 (e.g. on shutdown) — slightly slower but allows a safe shutdown mid-upgrade. |
| `unattended_install_on_shutdown` | `false` | If true, runs the unattended upgrade at shutdown time instead of in the background while the machine is running — makes shutdown slower. |
| `unattended_mail` | `false` | Email address to notify on problems/upgrades (Unattended-Upgrade::Mail) — no email is sent while left false/empty; requires a working local mail setup (mailx-providing package) if set. |
| `unattended_mail_only_on_error` | `false` | If true, restricts notification emails to error cases only. |
| `unattended_remove_unused_dependencies` | `false` | Equivalent to running apt-get autoremove after the upgrade (removes all unused dependencies, not just newly-unused ones). |
| `unattended_remove_new_unused_dependencies` | `true` | Removes dependencies that became unused specifically as a result of the current upgrade run. |
| `unattended_automatic_reboot` | `false` | If true, automatically reboots WITHOUT CONFIRMATION when /var/run/reboot-required is present after an upgrade, and installs `update-notifier-common` on Ubuntu, which creates this file. |
| `unattended_automatic_reboot_time` | `false` | If set (and unattended_automatic_reboot is true), reboots at this time (`HH:MM`) instead of immediately after the upgrade. |
| `unattended_update_days` | not set (every day) | Days of the week when upgrades are applied, e.g. `["Mon", "Fri"]`. |
| `unattended_ignore_apps_require_restart` | `false` | If true, upgrades applications even when their package declares XB-Upgrade-Requires: app-restart. |
| `unattended_syslog_enable` | `false` | Writes unattended-upgrades events to syslog — useful for centralized log collection. |
| `unattended_syslog_facility` | not set (`daemon`) | Syslog facility, when `unattended_syslog_enable` is true. |
| `unattended_only_on_ac_power` | `false` | Skips/gracefully stops downloads and installs when running on battery power — requires and triggers installation of powermgmt-base. |

### APT::Periodic scheduling

| Variable | Default | Description |
|----------|---------|--------------|
| `unattended_update_package_list` | `1` | Days between automatic apt-get update runs (APT::Periodic::Update-Package-Lists; 0 disables). |
| `unattended_autoclean_interval` | `7` | Days between automatic apt-get autoclean runs (APT::Periodic::AutocleanInterval; 0 disables). |
| `unattended_download_upgradeable / unattended_clean_interval / unattended_verbose / unattended_random_sleep` | not set | Other `APT::Periodic` settings, see `defaults/main.yml`. |
| `unattended_dl_limit` | not set | Download speed limit in kB/s. Applies to every use of APT on the host. |
| `unattended_dpkg_options` | `[]` | Extra dpkg options applied during unattended upgrades (e.g. --force-confdef, --force-confold) to control how configuration file conflicts are resolved automatically. |

Internal variable (`vars/<distribution>.yml`): `__unattended_origins_patterns`, used when `unattended_origins_patterns` is not set.

### Notes

> The role does not change the state of `apt-daily.timer` and `apt-daily-upgrade.timer`, enabled by default on Debian and Ubuntu: if they were disabled, or if `APT::Periodic::Enable` is `0`, nothing is upgraded.
>
> To check what would be upgraded: `unattended-upgrade --dry-run -v`.
>
> `unattended_automatic_reboot` reboots without confirmation, even with users logged in, when `/var/run/reboot-required` exists after an upgrade: set `unattended_automatic_reboot_time` too.
>
> The MOTD file `/etc/update-motd.d/92-unattended-upgrades` is removed.
>

## Generated files layout

```text
/etc/apt/apt.conf.d/20auto-upgrades
/etc/apt/apt.conf.d/50unattended-upgrades

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role — no granular tags defined in this role. |

## Examples

Default behavior: daily package list refresh, weekly autoclean, minimal-steps upgrades, no automatic reboot, no email notifications.

```yaml
---
- hosts: apps_unattended_upgrades
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_unattended_upgrades # or lotusnoir.base.apps_unattended_upgrades
  vars: {}
```

Enable automatic reboot at a fixed maintenance-window time, with email notifications sent only on error, and old/new unused dependencies cleaned up.

```yaml
---
- hosts: apps_unattended_upgrades
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_unattended_upgrades # or lotusnoir.base.apps_unattended_upgrades
  vars:
    unattended_automatic_reboot: true
    unattended_automatic_reboot_time: "03:30"
    unattended_mail: "ops@example.org"
    unattended_mail_only_on_error: true
    unattended_remove_unused_dependencies: true
```

Skip updates on battery power and exclude a specific package family from automatic upgrades.

```yaml
---
- hosts: apps_unattended_upgrades
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_unattended_upgrades # or lotusnoir.base.apps_unattended_upgrades
  vars:
    unattended_only_on_ac_power: true
    unattended_package_blacklist:
      - "linux-image-"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
