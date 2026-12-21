# src/actions

`contact.ts` and `errorResponse.ts` import nothing from `astro:*`, so a unit test can run the program and, through real `Cause` values, so a unit test can run the mapping. `ActionError` comes from `astro:actions`, which does not resolve under vitest (ADR 0016), so only `index.ts` turns the plain `{ code, message }` into an `ActionError`. Keep `astro:actions` out of the other two.

- `contactErrorResponse` maps `ValidationError` → `BAD_REQUEST` and `DuplicateContactError` → `UNAUTHORIZED`. Every other tag and every defect is logged and collapses into one generic `INTERNAL_SERVER_ERROR` message, on purpose: their copy would name our infrastructure.
- A duplicate answers `UNAUTHORIZED` rather than a conflict code because `ContactForm.tsx` locks the form on a 401. A `409` would leave the form live.
- The database has no unique constraint on the address, only the cooldown index. Two submissions that race past `checkDuplicateContact` both send and both save. That is accepted: by then the second message was delivered, so "you already contacted" would be false.
- Never throw an `ActionError` inside the program. It would arrive as a defect, the mapping would find no failure, and the visitor would get the generic 500.
- The email is sent before the row is saved, because the row stores the `emailId` that only the send can produce.
- A failed `saveContact` is logged, not raised. The mail has already gone out, and failing the request would invite a retry that passes the duplicate check and mails Bianca twice.
- The email schema trims before it validates (`z.string().trim().pipe(z.email())`). Zod applies calls in chain order, so `z.email().trim()` would reject a pasted address with a space around it.
- The reply goes to the address as typed, while the duplicate check and the saved row use the normalized form (lowercased, `+alias` stripped). Normalizing before the steps would break alias delivery.
