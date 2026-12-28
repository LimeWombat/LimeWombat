# LimeWombat

I find and fix real, reproducible bugs in widely used open-source libraries, mostly in JavaScript and TypeScript. Each upstream fix includes a minimal reproduction and a regression test.

## Merged upstream

### [cure53/DOMPurify](https://github.com/cure53/DOMPurify) · 17.6k stars

- **[#1813 — fix: accept configured custom-element IN_PLACE roots](https://github.com/cure53/DOMPurify/pull/1813)**  
  `IN_PLACE` sanitization rejected root elements admitted through an `ADD_TAGS` predicate or `CUSTOM_ELEMENT_HANDLING.tagNameCheck`. The preflight check now matches how child elements are admitted (HTML namespace only; `FORBID_TAGS` still wins), with accepting and rejecting QUnit tests and a README note.

- **[#1814 — fix: keep attributes a hook removed from uponSanitizeAttribute](https://github.com/cure53/DOMPurify/pull/1814)**  
  An attribute removed by an `uponSanitizeAttribute` hook was recreated whenever DOMPurify later rewrote the value (whitespace trimming, `SAFE_FOR_TEMPLATES`, `SANITIZE_NAMED_PROPS`). Removed attributes are now left removed on positive detachment evidence (`attr.ownerElement === null`), with regression tests covering the write-back paths and DOMs without `Attr.ownerElement`.

## Open pull requests

- **[denoland/deno #37460](https://github.com/denoland/deno/pull/37460)** — guard the 10-second desktop reveal fallback with the existing first-show atomic, so an already-revealed window isn't yanked back to the foreground.
- **[scikit-learn/scikit-learn #35875](https://github.com/scikit-learn/scikit-learn/pull/35875)** — `LabelBinarizer.inverse_transform` no longer mutates its sparse input in place.

## Links

- [GitHub PRs](https://github.com/pulls?q=is%3Apr+author%3ALimeWombat)
