# src/infrastructure

## Secrets

Never import `astro:env/server` at module top level: it breaks the Workers build and content loading. A layer reads its secrets with a lazy `import("astro:env/server")` inside the layer.

## Reading content

- `fetchEntries` owns the page cursor, and with it the promise that the answer is complete. It follows `nextCursor` (capped at 100 per request by EmDash) until EmDash stops handing one back. EmDash's default page is 50, so a query that named no limit would silently answer the first fifty, and under `orderBy: "publish_date"` the ones dropped would be the oldest writing.
- `cms/entries.ts` builds its runtime from `CmsClient.layer` across the module boundary, not inside `cms/client.ts`. The loader tests replace `CmsClient` through `vi.mock`, which a runtime closing over the client module's own binding would never see (ADR 0016).
- EmDash answers dates as `Date` objects and images as storage keys. The client turns them into ISO strings and paths on EmDash's media route, so a mapper never meets either.
- A byline credit names its avatar only by media id, without dimensions, so the client reads each distinct avatar once through EmDash's `MediaRepository`.
- `coalesce: true` on the D1 adapter sends the plain `SELECT`s a request issues in the same turn as one `batch()`. It works only on the per-request session, which is why `session` stays `"auto"`.
- A format EmDash computes no blurhash for, AVIF among them, renders without a blur placeholder.
- `db/` imports `@libsql/client/web` and `drizzle-orm/libsql/web`, the entry points that run on Workers.

## EmDash plugins

- `src/middleware.ts` leaves every route under `/_emdash` alone, because EmDash sets its own content security policy there, stricter than the site's.
- A plugin descriptor names its module by an absolute path with forward slashes, because a Windows backslash does not resolve as a Vite import.
- `editorialBlocks` cancels a publish whose body image has neither a description nor the decorative choice. The admin's block form has no required flag, so the form cannot insist. EmDash's own image block has no decorative toggle, so there a description is the only way through.
- `emailDelivery` is EmDash's email provider, through `hooks.email-transport:register` (the name that replaced the deprecated `email:provide`). Without it EmDash sends nothing, and an invitation link has to be passed on by hand.
- `bylineCache` purges the `bylines` cache tag when a byline is saved or deleted, because EmDash's byline routes purge nothing. EmDash registers a byline hook only for a plugin that holds `bylines:read`.

## Contact steps

`verifyRecaptcha` is fail-closed and assumes reCAPTCHA v3: a siteverify answer with no score is rejected. Switching to a v2 site key would fail every submission with the bot message, so this guard has to change with it.

## Logging

`logger.ts` is byte for byte the file contribKit and forever-pto carry, and `contract.ts` differs from theirs only in `LOG_SERVICE`. Keep them that way, so one Better Stack query reads all three repositories.
