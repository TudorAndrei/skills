---
name: cleanup-tests
description: Delete low-value tests from the current project and report before/after test count and runtime.
disable-model-invocation: true
---

# Cleanup tests

Delete low-value tests. Do not rewrite them. Delete them.

If the user gives a path or scope as an argument, work only in that scope.

## 1. Measure before

Find the test command (package scripts, `mise.toml`, `Makefile`, CI config). Run the full suite once. Record:

- test count (passed, failed, skipped)
- wall-clock runtime

If the suite already fails, record which tests fail and continue. Do not fix them.

## 2. Delete the targets

Delete these kinds of test:

- Snapshot tests, and their stored snapshot files.
- "Renders without crashing" tests.
- Copy and class name checks: assertions on literal text, CSS classes, or markup shape.
- "Was it called" assertions: tests whose only proof is that a mock or spy was called.
- Over-mocked tests: tests where mocks replace the logic under test, so the test proves the mocks.
- Tests of trivial code: getters, setters, constants, pass-through wrappers, framework or language behavior.
- Duplicates of the same path: keep the strongest test, delete the others.

## 3. Justify every remaining test

For each test you keep, name the specific bug it would catch. Example: "Catches an off-by-one when the page size equals the total count."

If you cannot name a specific bug, delete the test.

After deletions, remove helpers, fixtures, mocks, and snapshot directories that no test uses now.

## 4. Measure after

Run the same test command again. Make sure no test that passed before now fails. If one fails, you deleted something it depended on — restore that dependency, not the deleted test.

## 5. Report

Show:

|        | Tests | Runtime |
| ------ | ----- | ------- |
| Before | N     | Xs      |
| After  | N     | Xs      |

Then list:

- Deleted tests, grouped by target kind, with file paths.
- Kept tests, each with the bug it would catch.
