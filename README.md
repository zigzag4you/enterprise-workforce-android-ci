# Employee Workforce — CI / Build Repository

This public repository contains CI orchestration only. The Android application source remains in the private repository:

- Private source: https://github.com/zigzag4you/enterprise-workforce-android
- Product development branch: `ui-shell/production-shell`

## One-time setup

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add repository secret `PRIVATE_REPO_READ_TOKEN`.
3. The token must be fine-grained, restricted to `zigzag4you/enterprise-workforce-android`, with **Contents: Read-only**. Do not paste the token into chat or commit it to a file.

## Run verification

Open **Actions → Private Android Source Verification → Run workflow** and provide the exact 40-character commit SHA from the private source repository.

**There is deliberately no default SHA and no push-triggered fallback.** A run cannot silently test an older hard-coded commit. If the SHA is missing or malformed, validation stops before checkout.

The workflow checks out only the supplied immutable commit into a temporary runner workspace, runs unit tests, Android lint, and debug APK assembly, then uploads the APK and reports as workflow artifacts. It does not copy private source into this public repository or publish it as a repository commit.

Runs are manual and SHA-pinned by design. Always verify the SHA printed in the run log against the intended private source HEAD before treating the result as evidence.
