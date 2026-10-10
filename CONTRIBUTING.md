# How to Contribute to Bukkit-Revisited

This fork is community-maintained. We welcome fixes, documentation, and
audit findings — here is how to get them merged. (Adapted from the original
Bukkit CONTRIBUTING.md; the JIRA tracker, IRC channel, and CraftBukkit
twin-repo workflow it described are historical and do not apply here.)

## Quick Guide
1. Find or open a GitHub Issue in this repo describing the problem.
2. Fork the repo if you haven't already.
3. Make your changes in a new branch named for the change
   (e.g. `fix-resolveobject-comment`, `audit-event-bus`).
4. Test your changes (see below).
5. Push to your fork and open a pull request against `main`.
6. Use the PR format below — PRs that follow it get reviewed first.

## Reporting security issues — read this first
Do NOT open a public Issue for a vulnerability. Contact the maintainer
privately (see repo profile), describe the issue and how to reproduce it,
and allow time for a fix before any public disclosure. Public zero-days
hurt server owners, not attackers.

## Does the change fit this fork?
- It must be **version-independent**: this repo is the API layer, not a
  server engine. Fixes to contracts, safety, docs, and clarity belong here;
  per-version NMS/mapping work does not.
- It must not break the API for existing plugins without a documented,
  major-version reason.
- It must preserve all original credits and the GPLv3 license.

## Code requirements (from the original, still enforced)
- 4 spaces, no tabs. No trailing whitespace. LF line endings only.
- Newline at the end of every file.
- Imports alphabetical, grouped by package.
- Javadoc on public methods: document every limitation, caveat, gotcha.
- No gratuitous modernization: match surrounding code style. This codebase
  targets old Java — do not bump language level in a fix PR.
- `git diff --check` must be clean before you commit.

## Commit messages
First line: imperative, brief, with the issue number, e.g.
`Clarify intentional null-check in resolveObject. Fixes #4`
Body: what the code did before, why that was a problem, what this commit
changes. Wrap body lines at ~78 characters. One logical change per commit.

## Pull request format
Title: `[Area] Brief summary. Fixes #N` (e.g. `[Config] SafeConstructor audit. Fixes #7`)
Description must include:
- **The issue:** what is wrong, with file:line references.
- **Justification:** why this fix and not another.
- **Breakdown:** what the PR changes, in detail.
- **Testing:** what you ran and the result (commands + output).
- **Related:** links to related issues/PRs with one-line reasons each.

Checklist before submitting:
- [ ] Fits this fork's scope (version-independent, API-level)
- [ ] Issue exists and is linked
- [ ] Code meets requirements above
- [ ] Documented (Javadoc where public)
- [ ] Tested, results included
- [ ] Credits and license untouched

## Testing
- The project builds with Maven (`mvn clean install` — period dependencies
  may need mirroring; note it in your PR if so).
- JUnit tests live under `src/test`. Bug-fix PRs should add or extend a
  test that fails before and passes after your change.
- For behavior changes, describe a manual reproduction (steps + observed
  before/after). Screenshots of passing builds welcome.
