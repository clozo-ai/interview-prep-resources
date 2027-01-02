# Design chat translation: the system design interview breakdown

**The prompt:** "A messaging app with 50 million users wants messages translated in place when the reader's language differs from the sender's, without slowing the chat or duplicating a translation per reader. Design it."

The interview is about **a slow external dependency inside a fast path**, **who pays for what translation**, and **caching that respects privacy**.

## 1. Clarify in one breath
- Translate **per message, per target language** — not per user. Two English readers of a Hindi message share one translation.
- The sender's message appears **immediately in the original**; the translation arrives a moment later as a second state of the same bubble.
- We support **on-demand** ("tap to translate") and **auto** (translate when languages differ); auto costs more, so decide and state the default.
- Provider is external (or a mix): a hosted MT API plus maybe an on-device model for offline.

## 2. The write path must not wait on the translator
- On send: persist the message, deliver it to recipients over the socket as usual, then **enqueue a translation job** when (recipient device language set) differs from (detected message language).
- Language detection on the message text at send time; store `source_lang` on the message (user-overridable, because detection is wrong on short messages like "ok").
- Delivery is **fire-and-forget**: the translation is pushed to the room later as a **message update** event (same message id, field `translations[lang]`).

## 3. Cache and key design
- Key: **`(message_id, target_lang, source_lang, model_version)`** — content-addressed by a **hash of normalised text** works even better, because identical "Good morning!" strings translate once across millions of messages.
- Translation cache in Redis with a long TTL for popular phrases, shorter for long messages.
- **Privacy boundary**: the text leaves our systems to a third-party MT provider. Say it explicitly — per-chat opt-out, EU data residency routing, and a provider contract that doesn't train on our text. The cache key being a hash of text leaks a little (dictionary attack on short strings); salted hash or encrypt-at-rest addresses it.
- **Group chats**: one message, up to N target languages. Fan out by distinct language set, not by member count.

## 4. Latency and budget
- Target: translation shown within ~1-2 s of the original. Use a **per-language budget**: queue with priority, batch short texts, and a timeout after which the bubble shows "translation unavailable — tap to retry" rather than a spinner forever.
- **Rate limits and cost**: count characters per room per day; auto-translate only for 1:1 chats or rooms the user opted into. Cheap phrases cached hit rate should be high on greeting-heavy chat.
- **Backpressure**: if the provider is slow, queue depth grows; translate oldest first within a room and let read receipts drive priority — nobody needs a translation of a message they've already scrolled past.

## 5. Rendering and editing
- Translation is attached to the message **version**; an edited message invalidates all its translations (new hash → new key) and re-queues.
- **Media captions and link previews** translate too; voice notes go through ASR then MT — a second, slower pipeline, so show them as separate states.
- **Don't translate names, dates and amounts badly**: format numbers/dates locally *after* translation, and keep mention handles outside the translated span.
- **RTL** vs LTR: the bubble direction follows the translated language, alignment follows the original — test Arabic/Hebrew.

## 6. Failure modes
- Provider outage → original message with a "translate" affordance that retries; cache-only mode still serves everything previously translated.
- Wrong detection → user can pick "this chat is in Hindi"; that sets a **per-conversation override** and re-translates.
- Hallucinated or offensive translations: allow per-message reporting, and remember the reported provider output.

## 7. What separates a strong answer
Translating off the send path with the original delivered immediately, keying by message hash and target language so translations are shared and invalidated by edits, treating the text leaving for a third-party provider as a privacy decision with opt-outs and residency, and having an explicit cost budget (auto only where opted in) with graceful degradation when the provider is slow or down.
