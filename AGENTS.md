# AGENTS.md

Agent-facing guide for **biancafiore**, the portfolio and blog of a content writer: an Astro SSR site on Cloudflare Workers (ADR 0001). The content lives in EmDash, a CMS that runs inside the same Worker (admin at `/_emdash/admin`, content in D1, media in R2; ADR 0021), and contact submissions go to Turso. [GLOSSARY.md](./GLOSSARY.md) is the domain glossary; do not duplicate it here.

Reviewing a diff: [CODING_STANDARDS.md](./CODING_STANDARDS.md).

## Versions

- Node (`engines.node`, and `.nvmrc`, which is what every CI job installs from)
- pnpm (`packageManager`, which `pnpm/action-setup` reads): always use pnpm, never npm or yarn

This section names where each runtime is pinned and never what the pin says. `.nvmrc` and `engines.node` must agree, no workflow pins either again, and no document outside the ADRs names a runtime or a framework beside a version. `pnpm test:docs` asserts all three.

`lib` in [`tsconfig.json`](./tsconfig.json) is `ES2025` plus the single `ESNext` pieces that both the Workers runtime and every stable browser, Safari included, ship. The whole `ESNext` lib would type `Temporal`, which neither has, so a call to it would pass `pnpm verify` and then throw on the Worker or in Safari. Add an `ESNext` piece only once both ship it.

## Commands

```bash
pnpm dev              # astro dev, the server Playwright boots
pnpm dev:open
pnpm build
pnpm preview
pnpm wrangler:dev     # build + wrangler dev --remote, the real Workers runtime
pnpm deploy           # wrangler deploy --env production

pnpm check            # astro check, the only type check of .astro templates
pnpm typecheck
pnpm lint:all
pnpm format:all
pnpm format:check
pnpm verify:static    # everything verify runs but the suite
pnpm verify           # what CI's Verify job runs, as parallel steps
pnpm verify:changed   # what pre-push runs

pnpm test:ut          # vitest, the node and dom projects
pnpm test:ut:watch
pnpm test:ut:coverage
pnpm test:docs        # the docs-consistency test alone (also runs inside test:ut)
pnpm test:built       # build, then assert the emitted legal pages, headers and image endpoint
pnpm test:e2e         # playwright, in chromium and webkit
pnpm test:all

pnpm db:generate      # drizzle-kit, over the Turso schema in src/infrastructure/db
pnpm db:migrate
pnpm db:push
pnpm db:studio
```

- A local E2E run needs both browsers: `pnpm exec playwright install chromium webkit`.
- `test:ut:changed` picks tests through the import graph, which contains no Markdown file and no stylesheet the docs test reads. That is why `verify:changed` ends with `test:docs`.
- Biome's `--changed` diffs against `main`, so on `main` `pnpm format:changed` checks nothing. Use `format:all` there.
- A `:changed` script names a literal base (`origin/main`), because `cmd` on Windows passes `$(...)` through as text. The docs test rejects a substitution.
- `--pass-with-no-tests` belongs to `test:e2e:changed` alone. On `test:e2e` or the smoke step it would turn a broken `testDir` or a grep that stopped matching green.
- Copy [`.env.example`](./.env.example) and put local secrets in `.dev.vars`. A new variable is declared in `env.schema` in [`astro.config.ts`](./astro.config.ts). EmDash reads its own `EMDASH_*` variables from `process.env`, never from that schema.
- `pnpm dev` runs EmDash against a local D1 and R2 under `.wrangler/state`, which stay empty until something is imported. It prints a dev-bypass link that signs you in as an admin without a passkey.
- A test under `src/pages` needs a leading underscore (`_rss.xml.test.ts`), or Astro serves it as a public route.
- `fakeTimers.fakeNodeBuiltins` stays off in `vitest.config.ts`. React's `act` settles through `require("timers").setImmediate`, which the option fakes, so a `dom` test on fake timers would hang. Vitest's next major turns it on by default, so that upgrade has to set it to `false` or move those tests off fake timers.
- Every Playwright spec takes `test` and `expect` from [`e2e/fixtures.ts`](./e2e/fixtures.ts), which adds the Cloudflare Access token only to requests for the preview's own origin. No config sets `extraHTTPHeaders`, because Playwright sends those to every third party a page calls.

## Conventions

- **One argument is positional; two or more are one object**, typed `<FunctionName>Params`, or one type named for the role when sibling functions share the input. A parameter object never holds a single field, and a signature the runtime or a vendor owns keeps its owner's type.
- [`@const/routes.ts`](./src/const/routes.ts) is the one module that spells a content URL, and the only reader of `SITE_URL` under `src`. `astro.config.ts` hands the same variable to Astro's `site`, so canonical URLs, JSON-LD, the sitemap and the feed cannot disagree about the origin.
- No comments in hand-written source, doc comments included, bar the tool directives `biome-ignore`, `@ts-expect-error` and `/// <reference`. The reason for a line goes in the commit message, the pull request, an ADR or CODING_STANDARDS.md.
- `pnpm test:docs` fails on a breach of any of the three.
- Imports point inward at `domain/`. An import that leaves its layer or feature uses the alias from `tsconfig.json`, and one that stays inside is relative. `src/live.config.ts` is the only importer of `@application`, so a page reads content through live collections, never through a loader.
- Biome leaves out `CHANGELOG.md`, because semantic-release writes it in a release commit that no check runs on. `noConsole` is an error everywhere but `@infrastructure/logging/logger.ts`, and it, `useConsistentTypeDefinitions` and `useAtIndex` are outside Biome's recommended preset, so deleting one turns the rule off.
- Conventional commits (commitlint + husky), and semantic-release owns versioning. Commits and pull requests carry the author's name alone: no `Co-Authored-By` or `Claude-Session` trailer, and no "Generated with Claude Code" line, which the squash merge would copy into `main`. commitlint's `no-ai-attribution` rule refuses such a commit message in `commit-msg`; nothing checks a pull request body.

## Maintenance contract

These documents are not generated. When you change code, update the docs in the same commit.

[`docs/docs-consistency.test.ts`](./docs/docs-consistency.test.ts) holds these documents, CODING_STANDARDS.md included, to the claims it can check: scripts, env vars, cited paths, links, ADR numbering and references, the censuses, the constants a guide quotes, the Gotchas invariants, and the rules CODING_STANDARDS.md lists as enforced. It runs inside `pnpm test:ut`. When it fails, fix whichever side is wrong. When a document leaves something out on purpose, say so in the allowlist at the top of that file rather than deleting the assertion. It parses the Markdown shape of these documents, so reformatting one can fail it (ADR 0015).

| If you change                                                                  | Update                                                                                  |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------- |
| What a domain word means, or introduce a new one                               | [`GLOSSARY.md`](./GLOSSARY.md), vocabulary only                                         |
| A rule about how code is written                                               | [`CODING_STANDARDS.md`](./CODING_STANDARDS.md)                                          |
| A coupling or gotcha a folder's guide states                                   | that folder's `AGENTS.md`                                                               |
| A behaviour a doc states as an invariant or a gotcha                           | that bullet, or delete it if it stopped being true                                      |
| An env var                                                                     | `env.schema` in `astro.config.ts`, `.env.example`, and its Gotchas bullet if it has one |
| A package script                                                               | the _Commands_ section here                                                             |
| The rendering mode or the deploy target                                        | the _Deploy_ section here, plus the ADR that decided it                                 |
| A decision an ADR records                                                      | that ADR: amend it, or supersede it and say so in both `## Status` blocks               |
| A claim `docs/docs-consistency.test.ts` asserts, on purpose                    | the doc first; the test only when the claim itself changed                              |
| What a non-contributor sees: the layers, the content model, rendering, deploys | its page in [`docs/wiki/`](./docs/wiki), the only documentation they read               |

[`docs/wiki/`](./docs/wiki) is published: [`sync-wiki.yml`](./.github/workflows/sync-wiki.yml) mirrors it into the GitHub wiki on every push to `main` that touches it, deletions included, so an edit made in the GitHub UI is lost on the next sync. A page's filename is its page name, a link to another page is that bare name, and a link into this repository is an absolute `https://github.com/` URL. The docs test holds the format.

A new ADR starts as a copy of [ADR 0000](./docs/adr/0000-adr-template.md), the template, which says when a decision earns one, where to link it from and how a Proposed one is withdrawn.

## Gotchas

- lightningcss downlevels `light-dark()` into a polyfill that breaks nested `color-scheme` inversion in production, while dev looks fine. `Features.LightDark` stays in `lightningcss.exclude` in `astro.config.ts` (ADR 0006).
- When `astro dev` hangs, SSR answers 500 or the globe is blank, the cause is usually `.vite` cache thrash from running `astro check` or a second `astro dev` beside a live dev server. Stop every dev process, delete `node_modules/.vite` and restart.
- `HIDE_CHROME` does more than its name says, so no component reads it: `siteChrome` in [`@modules/core/utils/siteChrome.ts`](./src/ui/modules/core/utils/siteChrome.ts) is its only reader. It hides the header and the breadcrumbs, and it replaces the body of every route outside the articles, tags, legal and error pages with an under-construction placeholder. It is `true` in the `development` environment, so the PR preview is not a faithful target ([ADR 0018](./docs/adr/0018-hide-chrome-replaces-the-page.md)).
- Safari and Playwright's `webkit` project load nothing in dev, because WebKit applies the CSP's `upgrade-insecure-requests` to `localhost` and the dev server does not speak https. [`src/middleware.ts`](./src/middleware.ts) drops that directive in development, and production keeps it.
- The Turso variables keep their Astro DB names (`ASTRO_DB_REMOTE_URL`, `ASTRO_DB_APP_TOKEN`), although the project no longer uses Astro DB.
- In `astro.config.ts`, `import.meta.env` holds only the built-ins and the `VITE_` variables. A read of `SITE_URL` there is `undefined`, which leaves `site` unset while the build still passes, so the config reads the environment through `loadEnv`.
- `src/const/locale.ts` and `src/infrastructure/cms/media.ts` import nothing. The domain imports the first, and `astro.config.ts` loads the second before `astro:env` exists. `@const/index` reads `astro:env/client`, so importing it into either would drag env access into the domain or break the config.
- `script-src` names each inline script by its sha256, with no `'unsafe-inline'`. [`inlineScriptHashes`](./src/ui/modules/core/utils/inlineScripts.ts) hashes the text each script is rendered from, so changing a script changes the policy in the same build. A hydration directive other than `load` needs its prebuilt script added there.
- A bundled `<script>` is never inlined. Astro would write a small one into the page, where no digest names it and the policy blocks it with nothing failing, so `assetsInlineLimit` refuses every script.
- The CSP has no `'unsafe-eval'`, so every zod schema is built from `z` in [`@shared/utils/zod`](./src/shared/utils/zod.ts), which turns zod's JIT off; otherwise an object schema probes `new Function` and the browser reports a violation. A Tag Manager Custom HTML tag runs as an inline script and is blocked, so the container has none. Cloudflare drops a `_headers` rule longer than 2,000 characters, and `docs/built-output.test.ts` holds the policy under it.
- Analytics are consent-gated in two ways (ADR 0013, ADR 0020). `consentBootstrapScript` sets the consent default before Google's scripts initialise, and appends them only once the page is shown, because a page prerendered on hover runs its scripts for a reader who may never open it (ADR 0025). Do not reorder that script or move Google's scripts back into `Head.astro`. Better Stack's tag has no consent mode, so it is appended only after consent, on `onConsent` and `onChange`, because `onFirstConsent` never fires for a returning visitor.
- `BETTER_STACK_TRACKING_TOKEN` is public by construction, is not the credential the log export uses, and is a **repository** variable: one RUM source serves both stages, told apart by the `environment` the tag is started with.
- Cloudflare Web Analytics is the exception and nothing here can gate it: the zone injects its beacon at the edge, so `https://static.cloudflareinsights.com` has to stay in `script-src` or the browser blocks it silently.
- Images render through EmDash's `/_image` endpoint and the `IMAGES` binding on every stage ([ADR 0024](./docs/adr/0024-images-render-through-emdashs-endpoint-and-the-images-binding.md)), with the adapter's `imageService: "cloudflare-binding"`. Astro builds a transform URL only for an absolute source that a remote pattern allows, so a component hands it the media path made absolute with `absoluteUrl`. Handed the bare path, it serves the original untransformed, with nothing failing. EmDash registers that pattern itself only when `SITE_URL` is in the process environment as the config loads, so `astro.config.ts` authorizes it. `wrangler.toml` declares `IMAGES` in every environment, because a binding is not inherited.
- `routeRules` give `IMAGE_ROUTE` the `IMAGE_CACHE` rule with no tag, because EmDash's replace keeps the storage key and purges nothing: a replaced image can show its old rendition for a day. The cache strips that rule's header, so [`src/middleware.ts`](./src/middleware.ts) sets the browser's `max-age` on a `200` itself. It also switches the route cache off for an image answer that is not a `200`, because EmDash's redirect middleware skips `/_image`.
- The release config teaches both commit-parsing plugins the `!` grammar through `parserOpts`. Without it `feat(x)!: …` is analysed with no type, the job ends green and nothing is released, while commitlint accepts the `!`. The `preset` route does not work: the notes step dies on _Missing helper_. `pnpm test:docs` holds the file equal to the configuration the sibling repositories share (the [CI/CD wiki page](./docs/wiki/CI-CD.md) says what differs).
- `minimumReleaseAge` in [`pnpm-workspace.yaml`](./pnpm-workspace.yaml) counts minutes, not days. The `# Renovate security update:` lines above its exclusions are Renovate's output, like the lockfile is pnpm's.
- `packageExtensions` in `pnpm-workspace.yaml` gives `@astrojs/astro2tsx` the `@emnapi/runtime` it leaves to its peers. Without it pnpm fills that peer with a 2.0 beta that `rolldown` brings in, which throws beside the 1.x core as `@astrojs/check` loads and fails `astro check`. Delete the entry once `astro2tsx` declares the runtime itself, and move it with the core until then.
- A public query never sees a draft. EmDash's query helpers answer published entries to any request outside a preview or edit mode, signed in or not, so the client passes no token. Only Articles have preview links, and a preview answers `private, no-store` and skips the route cache.
- EmDash's cron is named twice: `generalCron` in [`src/worker.ts`](./src/worker.ts) and the production `crons` in [`wrangler.toml`](./wrangler.toml) must be the same expression, or the scheduled handler ignores it with a warning. Development declares none, so the previews do not each run one against the database they share. It runs every minute, which is safe only while each tick's 404-log scan reads just what is new (emdash-cms/emdash#3748). Moving the `emdash` pin back before that fix needs a slower schedule.
- The content model lives in the database. [`seed/seed.json`](./seed/seed.json) is applied once, to an empty database. After that a field is added in each environment's admin, and the DTO types in `src/application/dto/*/types.ts` follow by hand. [`emdash-env.d.ts`](./emdash-env.d.ts) is regenerated by `pnpm dev` and committed, because CI's `pnpm typecheck` reads it.
- The prerendered legal pages take the site settings and menus from the DTO defaults at build time, so an editor's change reaches them on the next deploy, not on save.
- More than 33 new Tags in one save fail. EmDash inserts an entry's new term assignments in one D1 statement of three bound variables each, and D1 caps a statement at 100, so an editor who hits it saves the Tags in two goes.

## Deploy

Cloudflare Workers via wrangler: [`src/worker.ts`](./src/worker.ts) adds EmDash's scheduled handler and plugin bridge to Astro's handler. Production and the shared development stage are separate wrangler environments. The workflows, the smoke run and the rollback are on the [CI/CD wiki page](./docs/wiki/CI-CD.md).

- The Workers cache answers content pages, and a publish clears it (ADR 0022, which superseded ADR 0011's prerendering). Every route in `CONTENT_ROUTES` carries the one `CONTENT_CACHE` rule, with the tags of every collection, the `tag` taxonomy, the site settings and both menus, which EmDash purges on any write to them. Every content route carries every tag, because a page reads more than it looks like it does and a missing tag leaves a page a day stale. A route that varies per visitor stays out of `CONTENT_ROUTES`.
- The 404 of an unknown Article or Tag slug is rendered on a content route, and EmDash's redirect middleware caps it at a minute under the content tags. A signed-in editor gets the cached page without EmDash's toolbar, because the cache answers before the Worker sees the cookie. A redirect added in the admin purges nothing, so one whose source page is still cached takes effect when that page is purged or expires.
- Cloudflare keys the cache by Worker version, so every deploy starts cold. The Worker warms its own cache: on each production cron tick, `warmCache` probes `/sitemap.xml?warm` through a loopback `ctx.exports.default.fetch`, and when that misses it requests every page the sitemap lists but `/contact`, a batch per tick under the Free plan's 50 subrequests per invocation. A CI crawl would not work, because the zone answers 403 to an automated client on a datacenter address.
- EmDash lives in this Worker, so a deploy ships the CMS and its migrations. EmDash applies them on the first request after a deploy, and `wrangler rollback` does not reverse them. Every preview shares the development database and bucket. No suite touches the admin, so check the preview's `/_emdash/admin` before merging an EmDash release that promises admin changes.
- `EMDASH_SITE_URL` is the origin passkeys are bound to: `https://biancafiore.me`, and for development the stable `biancafiore-development` Worker on `workers.dev`, because a preview's own address changes with every pull request. The admin's Google sign-in needs one OAuth client per stage, whose redirect URI is that origin plus `/_emdash/api/auth/oauth/google/callback`. Without it the button reports the provider is not configured, and passkeys keep working.
- Both D1 databases have read replication on, a dashboard setting nothing here can assert. Both primaries were created by hand with `--location weur`, and `wrangler.toml` pins each `database_id`, because a database wrangler creates on a CI deploy lands near the runner in North America and a location hint applies only at creation. Leave the compatibility flag `global_fetch_strictly_public` off: it would silently break the D1 sessions.
- A stage starts from an empty database, because passkeys are bound to an origin and the seed applies only to an empty one. Deploy, run the setup wizard at the stage's address with sample content unticked, and register the byline custom fields (`job_title`, `current_company`, `social_networks`) under _Bylines_. Content pages answer 500 until an Article credited to a byline is published. Both stages were filled once from Contentful (ADR 0002) by an importer that no longer exists.
- Logs and traces leave through Cloudflare's own export, carried by `console` in [`@infrastructure/logging/logger.ts`](./src/infrastructure/logging/logger.ts) (ADR 0020). A destination belongs to the account, not to the Worker, so the stage is in its name: a development Worker that names production's destination is accepted and files preview traffic with the live site's. The top level is production's twin, so a bare `wrangler deploy` cannot reach the development source. The destinations must exist in the dashboard before a deploy. Rotating the log sink is a dashboard change, with no redeploy and no credential in this tree. Sampling is `1` on every stage and signal, as in the sibling repositories, so it changes in all three or in none.
- Beyond the four smoke cases every deploying repository shares, a fifth checks the image endpoint, because a transform the `IMAGES` binding refuses breaks every image while every page still renders. It loads `/articles` with a query of its own, so the cache cannot answer, and fetches an `/_image` source from the page, because the zone answers 403 to an automated client on a datacenter address.
- [`public/.well-known/security.txt`](./public/.well-known/security.txt) lapses unless it is renewed. `pnpm test:docs` fails 30 days before its `Expires`, reading the real clock on purpose, so `main` turns red a month ahead. The fix is to move `Expires` forward, at most two years.
- `Check` is the one context the ruleset requires, an aggregate over the gated jobs that runs under `always()`: a job that must gate a merge goes in its `needs`.
- The preview cleanup queues behind the pull request's own CI run, in the group `CI-refs/pull/<number>/merge`, which couples it to `ci.yml`'s `name:`, `CI`.
- The Worker secrets ride the deploy through `--secrets-file`, and the upload is additive: a secret the file omits is not deleted.
- The build needs every server secret, because Astro's generated `astro:env/server` evaluates each secret field as it loads and throws on the first one missing.
- Neither the build nor the deploy is retried: both fail deterministically far more often than on a flake, and wrangler retries its own API calls. A font the build cannot fetch is fixed by clearing `node_modules/.astro/fonts`.
