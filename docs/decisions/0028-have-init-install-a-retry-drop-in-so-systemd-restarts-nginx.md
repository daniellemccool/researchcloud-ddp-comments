---
status: accepted
date: "2026-12-15"
category: Deploy
applies_to:
    - deploy/lib.sh
    - deploy/init.sh
priority: default
checks:
    - desc: the init script never names SURF's nginx drop-in
      grep: 'override\.conf'
      in: ['deploy/*.sh']
      expect: absent
---

# Have init install a retry drop-in so systemd restarts nginx

## Decision

On the platform-invoked initialisation path the init script writes `/etc/systemd/system/nginx.service.d/retry.conf` with `Restart=on-failure` and `RestartSec=15s`, reloads systemd's unit files, and refuses the launch when nginx's restart policy is still `no`; it never reads or writes SURF's own drop-in beside it.

## Guidance

- The file is written on a fresh launch and on a reattach, with the name and content of the hand install of 2026-11-19, so a workspace that has it by hand ends with one identical file; `update` does not write it.
- `systemctl daemon-reload` starts and restarts nothing (ADR-0017); the policy is read back with `systemctl show nginx -p Restart --value`, and any answer other than `no` or nothing passes, so a policy of SURF's that wins over ours does not fail a launch.
- `tests/sh/init_test.sh` pins the file's content and mode, that a launch refused before the write leaves no file, that SURF's drop-in is unchanged, and the refusal, after which the file stays; the script never names SURF's file, which is this record's check.

## Why

A restart of nginx that meets a failed lookup of SURF's gateway fails its start test, and without a restart policy the unit stays failed until someone starts it by hand: the study workspace refused connections for five days from 2026-12-10. SURF's ordering fix (RSC-6736) does not cover a restart while the network is being reconfigured.
