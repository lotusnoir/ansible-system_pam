# ansible-system_pam

[![Galaxy Role](https://img.shields.io/badge/galaxy-system_pam-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/system_pam)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-system_pam.svg)](https://github.com/lotusnoir/ansible-system_pam/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-system_pam?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/system_pam)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/system_pam)](https://galaxy.ansible.com/lotusnoir/system_pam)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Install and configures pam

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 39.6 s | 29.8 s | 1 |
| debian12 | 51.7 s | 30.9 s | 1 |
| debian13 | 45.9 s | 31.1 s | 1 |
| oraclelinux10 | 5.7 s | 6.0 s | 1 |
| oraclelinux8 | 46.6 s | 34.1 s | 1 |
| oraclelinux9 | 30.4 s | 36.5 s | 1 |
| redhat10 | 6.0 s | 5.0 s | 1 |
| redhat8 | 24.5 s | 26.6 s | 1 |
| redhat9 | 26.3 s | 19.0 s | 1 |
| rocky10 | 6.0 s | 5.0 s | 1 |
| rocky8 | 25.2 s | 22.9 s | 1 |
| rocky9 | 28.9 s | 29.3 s | 1 |
| ubuntu22 | 56.3 s | 37.0 s | 1 |
| ubuntu24 | 48.0 s | 32.3 s | 1 |
| ubuntu26 | 48.6 s | 36.9 s | 1 |
| **Mean** | **32.6 s** | **25.5 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

## Examples

```yaml
---
- hosts: system_pam
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-system_pam # or lotusnoir.base.system_pam
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
