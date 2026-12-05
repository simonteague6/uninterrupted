# 0002: GitHub-only distribution — signed APK from Releases, no Play Store

Uninterrupted is distributed exclusively as a signed APK built by GitHub Actions and attached to GitHub Releases; it will never be submitted to Play. Accepted consequences: `USE_EXACT_ALARM` (auto-granted, non-revocable, zero prompts) is used instead of `SCHEDULE_EXACT_ALARM`, even though Play policy reserves it for alarm/calendar apps; onboarding must walk through Android 13+ "Allow restricted settings" before notification access can be granted; the signing keystore lives as base64 GitHub Actions secrets, never committed; and Google's 2027 developer-verification rollout will eventually require a free limited-distribution account (or the phone-side advanced flow) to keep GitHub-download installs working.

## Considered Options

- Play Store: rejected — account cost, review overhead, and the `USE_EXACT_ALARM` policy violation.
- F-Droid: rejected — submission overhead for a single-user tool.
