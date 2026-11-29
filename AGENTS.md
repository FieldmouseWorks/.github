# Working on the organization profile

FieldmouseWorks/.github holds what GitHub shows for the whole organization.
`profile/README.md` is the page at github.com/FieldmouseWorks, live as soon as
it lands on `main`.

<!-- house:rules v1 begin. Copied from FieldmouseWorks/burrow house/rules.md, verbatim. Change it there, not here: burrow's house sync rewrites everything between these markers. -->
## House rules

Repo-specific sections add to these and win where they are more specific.

- Fix root causes, not symptoms: avoid shims, silent fallbacks, or untracked half-migrations, and delete replaced paths in the same change.
- Extend existing shared code and docs instead of duplicating them; link to a fact's single home rather than restating it.
- Prefer making mistakes impossible in code, types, tests, or checks over adding more prose rules.
- Report only checks you actually ran and their results; keep local and CI results separate. New checks should be proven to fail on the bug they target.
- Keep going on authorized work without re-asking for what was already asked.
- Never commit secrets, tokens, personal data, or anything listed under this file's `Private` section.
- Use `Closes #N` only when an issue is fully done; otherwise `Refs #N`.

Preferences enforced by CI's house check (if a PR needs an exception, CI will ask for the matching `Why ...:` line in the PR body):
- Rust by default for durable tools, scripts, and services unless the platform picks the language.
- Event-driven over timers/cron; keep code files modular (1,000 non-test lines backstop) and `AGENTS.md` concise as a map (100 own lines backstop).
- No model names in tracked files.

### Commits

Use `area: plain sentence` (lowercase after the colon, no trailing period, no `feat:`/`fix:`). PR titles use the same format. Keep the machine's git identity so commits stay verified.
<!-- house:rules end -->

## The profile

- `profile/README.md` is the org page; `profile/assets/` holds its banners, a
  light and a dark one picked by `<picture>`.
- The page loads its images by absolute URL from
  `raw.githubusercontent.com/FieldmouseWorks/.github/main/`, because GitHub
  doesn't resolve relative image paths on the org page. Renaming or deleting
  an asset breaks the live page; the `links` check catches it.
- What the page says about each project follows that project's own README and
  status docs. Don't claim more than they do.
- Everything here is public, and GitHub reads files under `.github/` in this
  repo as defaults for every repo in the org that has none of its own. Adding
  one (issue templates, `SECURITY.md`, workflow templates) changes every repo.

## Build and test

There's nothing to build. `nix flake check` is the gate, the same locally and
in CI: lychee, offline, over every Markdown file, with the profile's
`raw.githubusercontent.com` URLs for this repo mapped onto the checkout, so
every local link, image and `#fragment` must be found. External links aren't
checked. `nix develop` has lychee.

## Pull requests

Open PRs ready for review, never as drafts, and leave them to the steward: it
asks Codex for a review, and once Codex finds nothing on your head, every
review thread is resolved and CI is green, it merges the PR. Fix or answer
every finding: push the fix and reply with the commit, or reply with why it's
wrong, then resolve the thread. Don't merge it yourself.

## Code Review Rules

<!-- house:review v1 begin. Copied from FieldmouseWorks/burrow house/review.md, verbatim. Change it there, not here: burrow's house sync rewrites everything between these markers. -->
For reviewers, the review bot included. Flag as P1:

- a change that makes a check pass without fixing the thing it checks
- tests or checks weakened, skipped or deleted to get green
- secrets, tokens or personal data in the diff or the logs it adds
- behavior changed beyond what the PR says it does
<!-- house:review end -->
- a broken org page: an image, link or `#fragment` that no longer resolves,
  or an asset renamed or removed while the page still points at it
- a claim about a project (status, features, license) its own README doesn't
  back up
- a new file under `.github/` (issue or PR templates, `SECURITY.md`,
  `FUNDING.yml`, workflow templates) the PR doesn't call out as becoming the
  default for every repo in the org
