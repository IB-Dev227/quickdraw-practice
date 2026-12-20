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

## Collaborative pull request example

Two contributors can agree on a focused change in an issue before editing. One can outline the acceptance criteria while the other drafts the wording; both should check the final diff. Credit both people on a commit only when both contributed to that commit.

Put a blank line between the commit summary and a `Co-authored-by:` trailer. The coauthor email must be linked to their GitHub account; a GitHub-provided no-reply address also works.

```text
docs: explain a shared workflow

Co-authored-by: Example Collaborator <email-linked-to-github@example.com>
```

Open a pull request that references the issue. Check the commit page for both authors, then merge with a method that preserves the trailer. Apply the pull request checklist above before merging.
