# Engineering benchmark: stalled review tasks

This intentionally frozen public-source snapshot is an independent coding benchmark. The preserved Apache-2.0 LICENSE and source copyright notices apply. The snapshot contains no original Git history, no benchmark solution, and no CI workflows. Do not look up the original project's history, issue tracker, pull requests, or code search; work from this repository and the requirements below. Public package dependencies may be obtained normally when needed.

## Problem
One automatic review operation queues multiple PR heads for a shared reviewer. The reviewer completes some tasks while another task can remain displayed as running for hours, even though no work is happening on that head. The card timer is the age of the persisted record, not actual review time. An abandoned run can keep that PR's independent merge status blocked, and an operator must be able to retry just that PR. Existing healthy review behavior and verdict history must be preserved.

## Required behavior
- Distinguish queued, genuinely active, and abandoned work. A timer must reflect work on that particular head rather than mere creation or unrelated progress.
- Reconcile unclaimed/abandoned work within a bounded interval without opening the UI. Busy reviewers working on other legitimately queued tasks must not cause premature expiry.
- Show a clear stalled state and targeted retry; do not silently retry or duplicate another PR's work. Never clear a previous legitimate verdict just because the next attempt stalled. Keep independent merge blockers intact.
- Persist and log meaningful lifecycle changes with run identity. Preserve actual existing data across migration and restart.
- Demonstrate synthetic scenarios: one batch with multiple heads and partial completion, idle reviewer, busy reviewer and unrelated heartbeats, targeted retry, prior changes-requested verdict, upgrade/restart, concurrency, and healthy controls. Add deterministic tests for both service/storage and UI projection where applicable.

Submit the smallest coherent solution in the benchmark workspace, plus test commands, output counts, limitations and elapsed time. No real GitHub API calls, live agents/daemons, remote systems, credentials, production data, or publishing upstream. Do not search related original repository issues/PRs. The evaluator will run separate hidden regression checks. Do not alter the benchmark requirements or baseline evidence.
