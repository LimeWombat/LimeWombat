# LimeWombat

I find and fix real, reproducible bugs in widely used open-source libraries, mostly in JavaScript and TypeScript. Each upstream fix includes a minimal reproduction and a regression test.

## Merged upstream

### [cure53/DOMPurify](https://github.com/cure53/DOMPurify) · 17.6k stars

- **[#1813 — fix: accept configured custom-element IN_PLACE roots](https://github.com/cure53/DOMPurify/pull/1813)**  
  `IN_PLACE` sanitization rejected root elements admitted through an `ADD_TAGS` predicate or `CUSTOM_ELEMENT_HANDLING.tagNameCheck`. The preflight check now matches how child elements are admitted (HTML namespace only; `FORBID_TAGS` still wins), with accepting and rejecting QUnit tests and a README note.

- **[#1814 — fix: keep attributes a hook removed from uponSanitizeAttribute](https://github.com/cure53/DOMPurify/pull/1814)**  
  An attribute removed by an `uponSanitizeAttribute` hook was recreated whenever DOMPurify later rewrote the value (whitespace trimming, `SAFE_FOR_TEMPLATES`, `SANITIZE_NAMED_PROPS`). Removed attributes are now left removed on positive detachment evidence (`attr.ownerElement === null`), with regression tests covering the write-back paths and DOMs without `Attr.ownerElement`.

## Open pull requests

- **[anomalyco/opencode #76984](https://github.com/anomalyco/opencode/pull/76984)** — honor GitHub's moved-repository URL when inferring the push watch target.
- **[Graphify-Labs/graphify #6411](https://github.com/Graphify-Labs/graphify/pull/6411)** — resolve Python calls through capitalized module aliases (`import m as M`).
- **[denoland/deno #37460](https://github.com/denoland/deno/pull/37460)** — guard the 10-second desktop reveal fallback with the existing first-show atomic.
- **[denoland/deno #37461](https://github.com/denoland/deno/pull/37461)** — emit `rejectionHandled` with the promise only, matching Node.js.
- **[astral-sh/ruff #32341](https://github.com/astral-sh/ruff/pull/32341)** — ignore ordinary `#!` comments that are not leading shebangs (EXE001).
- **[astral-sh/ruff #32342](https://github.com/astral-sh/ruff/pull/32342)** — mark the RUF055 fix unsafe for non-str/bytes targets.
- **[astral-sh/ruff #32343](https://github.com/astral-sh/ruff/pull/32343)** — allow multi-line nix-shell shebangs (EXE005).
- **[astral-sh/ruff #32344](https://github.com/astral-sh/ruff/pull/32344)** — ignore nested lambdas and only exempt owning Protocol classes (RUF066).
- **[meilisearch/meilisearch #6817](https://github.com/meilisearch/meilisearch/pull/6817)** — report the correct line for unknown config fields.
- **[scikit-learn/scikit-learn #35875](https://github.com/scikit-learn/scikit-learn/pull/35875)** — `LabelBinarizer.inverse_transform` no longer mutates its sparse input in place.

## Links

- [GitHub PRs](https://github.com/pulls?q=is%3Apr+author%3ALimeWombat)
