# Design a website translation service: the system design interview breakdown

**The prompt:** "Design a service that translates a web app's content into many languages: dynamic strings, user-generated content, and keeping everything in sync as the source changes."

The interview is about **content that changes continuously**, **a cache that must not serve stale or wrong-locale text**, and **quality controls for machine translation**.

## 1. Clarify in one breath
- Actors: product engineer (source strings), translator or MT engine, the visitor of a locale, the content team.
- Objects: `project`, `locale`, `key` (string id + source text + context), `translation` (locale, value, state, provider), `release` (a snapshot of translations for a locale).
- Targets: a page load never triggers translation inline; a changed source string invalidates only its own translations; publishing a locale is atomic.

## 2. Keys, not text, as the identity
- Every translatable string has a stable key and a source text plus context (screen, screenshot, developer note). Changing the source marks its translations `stale` but keeps the old ones so the site can still render until the new translation arrives.
- ICU message format for plurals and gender; a translation that is missing a placeholder variable is invalid and never published.

## 3. Getting translations
- Machine translation gives a first draft, human review approves it. Automatic MT for user-generated content (reviews, comments) is on-demand per item, cached by `hash(text, target_locale, engine_version)` with a TTL, and never blocking the page: show the original immediately and swap or show a translate button.
- Human translations are batched by locale and context; expensive items (marketing copy, legal) are flagged `requires_human` and never overridden by MT.

## 4. Caching and edge delivery
- A locale bundle is an immutable artefact: the app fetches `/i18n/{locale}/{version}.json` with a long cache TTL, and the version pointer is in the HTML shell. Publishing a locale writes a new version atomically and busts the pointer; no cache purge per key.
- For dynamic content, cache translations in a shared store keyed by `(locale, content_hash)` and serve stale-while-revalidate; if the MT provider is down, the source text or a stale translation is served with the original as fallback.

## 5. Quality controls
- Do-not-translate lists for brand names and codes; placeholder and glossary enforcement (e.g. product terms) checked automatically before a translation becomes `approved`.
- Quality signals: acronym preservation, length limits per key (button labels break layouts), and automatic back-translation for spot checks. Flagged items go to human review, with the reviewer's decision stored on the translation version.

## 6. Operations and cost
- MT cost scales with volume; batch by locale, dedupe identical source strings, and cache aggressively by engine version. Budget alerts per project per month.
- Version everything: content hash, engine version, glossary version, prompt template if an LLM is used. A regression in quality has to be bisected by those versions.

**Trade-offs to name:** immutable locale bundles (great CDN caching, a publish step) vs per-key fetch (finer invalidation, chatty); MT with human review (quality) vs MT only (cheap, risky for legal copy); on-demand translation of UGC (fresh) vs pre-translated (fast).

## 7. Follow-up that separates candidates
"A developer edits an English string and the German page still shows the old translation for a day." Answer: the source edit marks the translation stale; the site strips stale entries from the new bundle version after a grace period and falls back to the source locale for that key, so nothing is wrong, only briefly untranslated.

Full breakdown in the repo: `system-design-translation-service.md`.
