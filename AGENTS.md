# Uninterrupted

A minimal Android app that withholds notifications from chosen apps and delivers them as one batch at a scheduled daily time. See `GLOSSARY.md` for the shared vocabulary.

## Agent skills

### Issue tracker

Issues and specs live in GitHub Issues (`simonteague6/uninterrupted`) via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-label vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the repo root, ADRs in `docs/adr/`. See `docs/agents/domain.md`.

## Development conventions

- Conventional Commits, Conventional Branches, Conventional PR titles, Semantic Versioning.
- Create worktrees beside this repo as `uninterrupted.<branch>`; replace `/` in branch names with `-`.
- Single module; Kotlin 2.5.0, AGP 9.4.1, Gradle 9.8.1, compileSdk 37.1, targetSdk 36, JDK 21.
- Build with `./gradlew`; distribution is a signed APK via GitHub Releases (ADR-0002).
