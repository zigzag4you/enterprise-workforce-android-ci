# Employee Workforce — CI / Build Repository

This public repository contains CI orchestration only. The Android application source remains in the private repository:

- Private source: https://github.com/zigzag4you/enterprise-workforce-android
- Current review candidate: `work/product-lab-build-remediation-v1`
- Current shell review candidate SHA: `e9a57443ba1c6ef1714fa6bc70823e65993aeb35`

## One-time setup

1. In this repository, open **Settings → Secrets and variables → Actions**.
2. Add repository secret `PRIVATE_REPO_READ_TOKEN`.
3. The token must be fine-grained, restricted to `zigzag4you/enterprise-workforce-android`, with **Contents: Read-only**. Do not paste the token into chat or commit it to a file.

## Run verification

Open **Actions → Private Android Source Verification → Run workflow** and provide `e9a57443ba1c6ef1714fa6bc70823e65993aeb35` (or another explicitly approved full 40-character SHA) to verify.

The workflow checks out that exact commit into a temporary runner workspace, runs unit tests, Android lint, and debug APK assembly, then uploads the APK and reports as workflow artifacts. It does not copy private source into this public repository or publish it as a repository commit.

Runs are SHA-pinned by design. They can be started manually with an explicit `source_sha`, or by the restricted `ci-trigger/**` push mechanism used by the project workflow. Artifact names include the resolved 40-character source SHA, including push-triggered runs, so the APK and reports remain traceable to the exact immutable source commit.
