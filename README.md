# Employee Workforce — CI / Build Repository

This public repository contains CI orchestration only. The Android application source remains in the private repository:

- Private source: https://github.com/zigzag4you/enterprise-workforce-android
- Current review candidate: `work/product-lab-build-remediation-v1`
- Current shell review candidate SHA: `1dc4fd3af9d01c92b3f3903616f20d4430f02942`

## One-time setup

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add repository secret `PRIVATE_REPO_READ_TOKEN`.
3. The token must be fine-grained, restricted to `zigzag4you/enterprise-workforce-android`, with **Contents: Read-only**. Do not paste the token into chat or commit it to a file.

## Run verification

Open **Actions → Private Android Source Verification → Run workflow** and provide `1dc4fd3af9d01c92b3f3903616f20d4430f02942` (or another explicitly approved full 40-character SHA) to verify.

The workflow checks out that exact commit into a temporary runner workspace, runs unit tests, Android lint, and debug APK assembly, then uploads the APK and reports as workflow artifacts. It does not copy private source into this public repository or publish it as a repository commit.

Runs are manual and SHA-pinned by design. This avoids automatic duplicate CI runs and makes every verification result traceable to one immutable source commit.
