# DreamOS test suite

This directory is reserved for maintained regression tests for DreamOS.

## Rules

- Tests must run against disposable fixtures, never a developer's real disk.
- No hard-coded workstation paths, usernames, or fixed TCP ports.
- Every test must have deterministic assertions, a timeout, logs, and a non-zero failure exit code.
- QEMU/VM tests are integration tests; host-side checks should not require a VM where practical.
- Historical scripts are not automatically trusted or part of the build.

## Initial scope

See [historical test recovery and classification](../docs/TEST_RECOVERY_CLASSIFICATION_2026-12-08.md) for the inspected legacy scenarios, decisions, safety gates, and priorities.

No automated regression test is claimed to pass until it is implemented and executed in a recorded environment.
