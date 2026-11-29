# Employee Workforce — CI / Build Repository

This public repository contains CI orchestration only. The Android application source remains in the private repository:

- Private source: https://github.com/zigzag4you/enterprise-workforce-android
- Product development branch: `ui-shell/production-shell`
- Current source commit at setup: `a733a1175c497a403a9301a067aa0d2a26b13e11`

## One-time setup

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add repository secret `PRIVATE_REPO_READ_TOKEN`.
3. The token must be fine-grained, restricted to `zigzag4you/enterprise-workforce-android`, with **Contents: Read-only**. Do not paste the token into chat or commit it to a file.

## Run verification

Open **Actions → Private Android Source Verification → Run workflow** and provide the exact 40-character commit SHA to verify.

The workflow checks out that exact commit into a temporary runner workspace, runs unit tests, Android lint, and debug APK assembly, then uploads the APK and reports as workflow artifacts. It does not copy private source into this public repository or publish it as a repository commit.

Runs are manual and SHA-pinned by design. This avoids automatic duplicate CI runs and makes every verification result traceable to one immutable source commit.
