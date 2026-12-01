# Employee Workforce — CI / Build Repository

This public repository contains CI orchestration only. The Android application source remains in the private repository:

- Private source: https://github.com/zigzag4you/enterprise-workforce-android
- Product development branch: `ui-shell/production-shell`

## One-time setup

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add repository secret `PRIVATE_REPO_READ_TOKEN`.
3. The token must be fine-grained, restricted to `zigzag4you/enterprise-workforce-android`, with **Contents: Read-only**. Do not paste the token into chat or commit it to a file.

## Run verification

Manual: open **Actions → Private Android Source Verification → Run workflow** and provide the exact 40-character commit SHA from the private source repository.

Automated, exact-SHA trigger: create or update `.ci-trigger/source-sha` with the full 40-character private source commit SHA on a branch named `ci-trigger/<purpose>`. The workflow runs only when that exact marker file changes on a matching branch. The marker contains only a commit hash—not application source, credentials, or user data. This enables a trusted maintainer to request verification without relying on a stale workflow default.

**There is deliberately no default SHA or push-trigger fallback.** Both entry points resolve an explicit SHA and validate its full 40-character format before the private checkout.

The workflow checks out only the supplied immutable commit into a temporary runner workspace, runs unit tests, Android lint, and debug APK assembly, then uploads the APK and reports as workflow artifacts. It does not copy private source into this public repository or publish it as a repository commit.

Always verify the SHA printed in the run log against the intended private source HEAD before treating the result as evidence.
