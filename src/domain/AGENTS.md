# src/domain

The domain imports nothing outward, and the docs test rejects a local-time `Date` API here. The `node` test project runs in `America/New_York`, so a rule's own tests run away from UTC.

- A reference to another entry is a plain `{ id, collection }` (`referenceSchema`), because the live collections the site reads do not support Astro's `reference()`.
- Portable Text is an array the domain never looks inside: the application layer prepares it and the page renders it ([ADR 0023](../../docs/adr/0023-portable-text-renders-in-the-ui-through-emdash.md)).
- A Slug and a publish date stay plain strings, without a brand ([ADR 0019](../../docs/adr/0019-three-questions-before-modelling.md)).
- `creditedSource` refuses an Original Source without the Republished flag rather than dropping it, because they are two independent CMS fields and the page shows the banner only when the flag is set.
