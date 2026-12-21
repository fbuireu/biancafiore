# Contributing to biancafiore

Thanks for considering it. This is the portfolio and blog of a content writer, an Astro SSR site on
Cloudflare Workers with content authored in EmDash, the CMS the same Worker hosts, and that split decides what a contribution can be:
**code lives here, content does not**. Read this before your first pull request; it will save you a rejected
commit.

If you want what the code cannot tell you, that is [AGENTS.md](../AGENTS.md) and the guide in each folder. If
you want how code here is written, and what a review holds a diff to, that is
[CODING_STANDARDS.md](../CODING_STANDARDS.md). If you want the vocabulary, that is [GLOSSARY.md](../GLOSSARY.md).
If you want the _why_, that is [docs/adr/](../docs/adr/).

## Code of Conduct

By participating you are expected to uphold the [Code of Conduct](./CODE_OF_CONDUCT.md). In short:

- **Be respectful**: different viewpoints and experiences are valuable
- **Be constructive**: focus on what is best for the project
- **Be collaborative**: work together towards common goals
- **Be patient**: we all have different levels of experience

## How can I contribute?

### Reporting bugs

Check the existing issues first, then use the [bug report template](ISSUE_TEMPLATE/bug_report.yml). Include
what you did, what you expected, and what actually happened, with the browser and OS.

**A mistake in the text is a content issue, not a bug.** Articles, projects and testimonials live in
the CMS, so a pull request cannot fix them; use the
[content issue template](ISSUE_TEMPLATE/content_issue.yml) and it will be corrected in the CMS.

Security issues go through the [Security Policy](./SECURITY.md), never a public issue. A barrier for someone
using a keyboard, a screen reader, zoom or reduced motion is a bug like any other;
[ACCESSIBILITY.md](./ACCESSIBILITY.md) lists what helps in the report.

### Suggesting features

Use the [feature request template](ISSUE_TEMPLATE/feature_request.yml). Describe the problem before the
solution, and check [Discussions](https://github.com/fbuireu/biancafiore/discussions) first; some ideas are
already being talked about.

### Improving documentation

Use the [documentation template](ISSUE_TEMPLATE/documentation.yml), or just open a pull request. The
user-facing documentation is the [wiki](../docs/wiki/), edited **in this repository** and published by
[`sync-wiki.yml`](./workflows/sync-wiki.yml) on every push touching it, so an edit made in the wiki UI is
overwritten on the next sync. The agent-facing guides (`AGENTS.md` and friends) and `CODING_STANDARDS.md` are
held to the code by a test, so read _The docs are part of the change_ below before editing one.

## Getting started

Both runtimes are pinned exactly and must match: Node in [`.nvmrc`](../.nvmrc), mirrored in `engines.node`,
and pnpm in `packageManager`. Read the pin from the file; it is not written down anywhere else on purpose.

```bash
git clone https://github.com/YOUR_USERNAME/biancafiore.git
cd biancafiore

# Always pnpm, never npm or yarn. This also installs the git hooks
pnpm install

# Copy the env file and fill in values; local secrets go in .dev.vars
cp .env.example .env

# Start the dev server (no browser)
pnpm dev
```

`pnpm wrangler:dev` runs the site in the real Workers runtime when a change touches anything server-side.
If `astro dev` hangs or SSR starts returning 500s, stop every dev process, delete `node_modules/.vite`, and
restart; the Gotchas section of [AGENTS.md](../AGENTS.md) explains why.

## Checks

Everything CI runs, you can run locally:

```bash
pnpm lint:all           # biome lint (append :fix to autofix)
pnpm format:all         # biome check --write
pnpm typecheck          # astro sync && tsc --noEmit
pnpm check              # astro check: the only thing that typechecks .astro files
pnpm test:ut            # unit tests (vitest), the docs contract included
pnpm test:docs          # the docs contract alone
pnpm test:e2e           # end-to-end tests (playwright)
pnpm verify             # format check, typecheck, astro check and coverage: what CI runs
```

Husky runs lint-staged on `pre-commit`, commitlint on `commit-msg` and `pnpm verify:changed` on `pre-push`. The hook
runs the changed-only variant rather than `verify` because the coverage floor and a subset run cannot both hold:
`coverage.include` spans all of `src`, so a file no test loaded reports as zero and drags a subset under the floor on a
clean tree. CI runs every check of `pnpm verify` on the pushed sha, as parallel steps, so a push whose coverage dropped
still fails its check. The variant ends with `pnpm test:docs`, because the docs test reads documents and stylesheets
from disk rather than importing them, and a changed-only run would skip it.

## Code conventions

How code here is written is [CODING_STANDARDS.md](../CODING_STANDARDS.md), the file a review holds a diff to. It
opens with what Biome, the type checkers and the tests already enforce; the rules after that are the ones a
reviewer checks by hand.

## Commit rules

Conventional Commits, enforced by commitlint on `commit-msg`. semantic-release owns versioning, so the type
you choose is the version bump you get.

| Type                                                        | Bump                                           | Example                                                 |
| ----------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------- |
| `feat`                                                      | minor                                          | `feat: add a reading-time estimate to articles`         |
| `fix`                                                       | patch                                          | `fix: keep the table of contents in view on scroll`     |
| `perf`                                                      | patch                                          | `perf: prerender the tag pages`                         |
| `revert`                                                    | patch, only with git's revert line in the body | `revert: feat: add a reading-time estimate to articles` |
| `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `build` | none                                           | `docs: correct the article glossary entry`              |

Breaking changes take a `!` after the type or a `BREAKING CHANGE:` footer, and bump the major.

A revert releases only when the commit that lands carries git's `This reverts commit <sha>.` line, because
semantic-release reads a revert off that line and has no rule for the `revert` type itself. A `revert: …`
title, or the `Revert "…"` title GitHub's Revert button writes, passes the title lint either way, and with no
such line it releases nothing. The squash commit's body is the pull request's description, where the Revert
button writes `Reverts <owner>/<repo>#<number>` instead, so put git's line in the description, or title the
pull request `fix: …`, which always cuts a patch.

A scope is optional and free-form: [`commitlint.config.ts`](../commitlint.config.ts) extends
`@commitlint/config-conventional` and declares no `scope-enum`. It does constrain the case of a scope
(`scope-case`: lower, Pascal or camel case) and caps the header at 130 characters (`header-max-length`).

**`main` takes squash merges, so the pull request title is the commit that lands.** The `commit-msg` hook
lints what you type locally, and [`commit-message.yml`](./workflows/commit-message.yml) lints the pull
request title whenever the pull request is opened, edited, reopened or pushed to, because that title is what
semantic-release parses. Title the pull request the way you would title a commit.

Leave AI assistants out of the attribution of a commit or a pull request: no `Co-Authored-By` or `Claude-Session`
trailer, and no "Generated with Claude Code" line in the description, which the squash merge copies into `main`.
The `commit-msg` hook refuses a commit message that carries one, but nothing checks the description, so that part
is on you.

## The docs are part of the change

This repo treats its documentation as part of the code: change one, update the other **in the same
commit**. A follow-up commit is a promise, not a fix.
[`docs/docs-consistency.test.ts`](../docs/docs-consistency.test.ts) runs with the unit tests and fails the
build when the docs and the repo disagree. It also parses the markdown shape of the guides, so even
reformatting one can fail. When it fails, fix whichever side is wrong, and never delete an assertion to get
green. [AGENTS.md](../AGENTS.md) has the full table of what to update for a given change.

## Pull requests

1. Fork, branch from `main`, make the change.
2. Run the checks above; fill in the pull request template, GIF included.
3. CI deploys a per-PR preview Worker and comments its URL on the pull request. Previews run with
   `HIDE_CHROME`, so parts of the site are deliberately hidden there. The E2E suite runs against the
   preview and gates the merge. **A pull request from a fork gets no secrets**, so its preview deploy
   fails and `Check` stays red until the change is pushed to a branch of this repository, whose pull
   request gets the preview and the E2E run.
4. After merge to `main`, the `Deploy to production` job deploys the site and the smoke run tests it; a
   failed smoke run rolls production back. semantic-release then tags the version and writes the release
   notes; there is no manual release step, and a release is cut only after the production deploy and its
   smoke run pass. The [CI/CD wiki page](../docs/wiki/CI-CD.md) draws the whole path.

## Use of AI

If you use AI tools when contributing:

- **Review everything it produces.** You are responsible for what you submit.
- **Check its claims against the code.** A doc claim nobody verified is a doc claim that is wrong.
- **Disclose significant use** in the pull request description.
- **Do not add a Claude or Copilot co-author trailer** to commits or pull requests.

## Questions

- **Issues**: <https://github.com/fbuireu/biancafiore/issues>
- **Discussions**: <https://github.com/fbuireu/biancafiore/discussions>
- **Wiki**: <https://github.com/fbuireu/biancafiore/wiki>
- **Security**: [SECURITY.md](./SECURITY.md)

Thanks for contributing! 🎉
