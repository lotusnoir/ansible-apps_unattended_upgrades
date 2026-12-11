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

Installs and configures unattended-upgrades for automatic apt security/ package updates (forked from verboEse/ansible-role-unattended-upgrades): templates both the periodic-task config (20auto-upgrades) and the full unattended-upgrades policy (50unattended-upgrades), with optional automatic-reboot support.

Debian-family only (Ubuntu focal/jammy/noble/resolute, Debian buster/ bullseye/bookworm/trixie), validated by the shared check.yml distribution assertion — this is a fork of verboEse/ansible-role-unattended-upgrades adapted to the lotusnoir role conventions. tasks/install.yml optionally installs powermgmt-base (when unattended_only_on_ac_power is true, needed to detect AC vs battery power), installs the unattended-upgrades package, optionally imports reboot.yml (installing update-notifier-common, when unattended_automatic_reboot is true — a legacy dependency kept for older distros per the task's own comment), templates /etc/apt/apt.conf.d/20auto-upgrades (the periodic apt-get update/upgrade/clean schedule) and /etc/apt/apt.conf.d/ 50unattended-upgrades (the full unattended-upgrades policy: origin patterns, blacklist, reboot behavior, mail notifications, dpkg options, bandwidth limiting, ...), and finally removes the unattended-upgrades-provided MOTD fragment (92-unattended-upgrades) — presumably to avoid duplicating/conflicting with a custom MOTD role such as apps_system_motd.

## Requirements

none

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Core behavior

| Variable | Default | Description |
|----------|---------|--------------|
| `unattended_package_blacklist` | `[]` | List of package name patterns excluded from automatic upgrades (Unattended-Upgrade::Package-Blacklist). |
| `unattended_autofix_interrupted_dpkg` | `true` | Runs dpkg --force-confold --configure -a to recover from an unclean dpkg exit before upgrading, ensuring updates keep being installed. |
| `unattended_minimal_steps` | `true` | Splits the upgrade into the smallest possible chunks so it can be interrupted with SIGUSR1 (e.g. on shutdown) — slightly slower but allows a safe shutdown mid-upgrade. |
| `unattended_install_on_shutdown` | `false` | If true, runs the unattended upgrade at shutdown time instead of in the background while the machine is running — makes shutdown slower. |
| `unattended_mail` | `false` | Email address to notify on problems/upgrades (Unattended-Upgrade::Mail) — no email is sent while left false/empty; requires a working local mail setup (mailx-providing package) if set. |
| `unattended_mail_only_on_error` | `false` | If true, restricts notification emails to error cases only. |
| `unattended_remove_unused_dependencies` | `false` | Equivalent to running apt-get autoremove after the upgrade (removes all unused dependencies, not just newly-unused ones). |
| `unattended_remove_new_unused_dependencies` | `true` | Removes dependencies that became unused specifically as a result of the current upgrade run. |
| `unattended_automatic_reboot` | `false` | If true, automatically reboots WITHOUT CONFIRMATION when /var/run/reboot-required is present after an upgrade, and triggers the reboot.yml task import (installing update-notifier-common). |
| `unattended_automatic_reboot_time` | `false` | If set (and unattended_automatic_reboot is true), reboots at this specific time instead of immediately after the upgrade. |
| `unattended_ignore_apps_require_restart` | `false` | If true, upgrades applications even when their package declares XB-Upgrade-Requires: app-restart. |
| `unattended_syslog_enable` | `false` | Writes unattended-upgrades events to syslog — useful for centralized log collection. |
| `unattended_only_on_ac_power` | `false` | Skips/gracefully stops downloads and installs when running on battery power — requires and triggers installation of powermgmt-base. |

### APT::Periodic scheduling

| Variable | Default | Description |
|----------|---------|--------------|
| `unattended_update_package_list` | `1` | Days between automatic apt-get update runs (APT::Periodic::Update-Package-Lists; 0 disables). |
| `unattended_autoclean_interval` | `7` | Days between automatic apt-get autoclean runs (APT::Periodic::AutocleanInterval; 0 disables). |
| `unattended_dpkg_options` | `[]` | Extra dpkg options applied during unattended upgrades (e.g. --force-confdef, --force-confold) to control how configuration file conflicts are resolved automatically. |

__unattended_origins_patterns (templates-driven, distribution-specific defaults): when unattended_origins_patterns is left unset, the 50unattended-upgrades.j2 template falls back to a distribution-appropriate default origin pattern list (per the inline comment referencing ansible/ansible#8121) so the role works out of the box on both Debian and Ubuntu without the caller needing to know the correct o=/a= origin syntax for their specific distribution.

### Notes

> This role is an explicit fork of verboEse/ansible-role-unattended-upgrades (declared in meta/main.yml's description) — variable names, structure and inline documentation closely mirror the upstream community role, adapted to lotusnoir's check.yml/vars-loading/success-run-flag conventions.
>
> unattended_automatic_reboot defaults to false, but when enabled it reboots WITHOUT CONFIRMATION whenever /var/run/reboot-required is present — this is dpkg's own semantics (whether a reboot is required is decided by the packages being upgraded, not by this role), so enabling it on production hosts should be paired with appropriate maintenance-window scheduling via unattended_automatic_reboot_time.
>
> The MOTD fragment /etc/update-motd.d/92-unattended-upgrades is deleted unconditionally on every run — if a separate motd role (see Philippe's apps_system_motd template work) is meant to surface pending-upgrade information instead, this avoids duplicate/conflicting MOTD content, but it also means any native unattended-upgrades MOTD notice is permanently suppressed.
>
> reboot.yml's update-notifier-common install uses failed_when: false with an explanatory comment that newer distros don't actually need this package (referencing a known upstream GitHub issue) — a failure there is silently ignored by design, not a bug.
>
> No vars/ directory and no distribution-conditional variable loading — the only distribution-specific behavior (origin pattern defaults) lives inside the Jinja template itself, not in a loaded vars file, unlike most other lotusnoir roles in this namespace.
>
> Requires only ansible.builtin (apt, template, file, import_tasks) — no external collection dependency, and meta/main.yml declares dependencies: [].
>

## Generated files layout

```
/etc/apt/apt.conf.d/20auto-upgrades
/etc/apt/apt.conf.d/50unattended-upgrades

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role (check.yml, install.yml, conditional reboot.yml import) — no granular tags defined in this role. |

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
      - "linux-image-*"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
