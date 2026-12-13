# Quickdraw Practice

A small public repository for learning GitHub’s issue-to-pull-request workflow with safe, reviewable examples.

## Goal

Practice a complete contribution loop: describe a focused task in an issue, make a small branch-based change, open a pull request that explains it, review the diff, and merge when it is ready.

## DevOps practice ideas

- Add a deployment or rollback checklist.
- Document a health check, alert, or CI decision.
- Add a small validation script and describe how to run it.
- Improve a runbook after agreeing on the change in an issue.

Never commit real credentials, production configuration, or secrets. Use placeholders in examples.

## Pull request checklist

- [ ] The change addresses a linked issue.
- [ ] The scope is focused and the diff is readable.
- [ ] Validation steps and results are stated honestly.
- [ ] No credentials or environment-specific values are included.
- [ ] Review feedback is addressed before merging.

This starter repository has no automated test suite yet, so describe any manual checks clearly.

## Example: deployment verification checklist

Use this as a starting point for an issue or runbook contribution. Adapt it to the service and deployment platform; do not copy it into a production procedure without review.

1. Confirm the change, target environment, and expected version.
2. Check that the rollout completed and the expected instances are healthy.
3. Review service logs, error rates, and relevant alerts for a short observation window.
4. If health checks fail, pause rollout, restore the last known-good version, and verify recovery.
5. Record what was checked, the outcome, and any follow-up issue.

Keep credentials and environment-specific values out of the checklist. State the actual validation performed in each pull request.
