# Design a recipe and meal-planning app: the system design interview breakdown

**The prompt:** "A recipe app has 50 million recipes, users save them, build a weekly meal plan, and generate a shopping list from the plan. Search must find 'quick chicken dinner with what I have'. Design it."

The interview is about **read-heavy content with a search problem**, **a plan as a small relational object**, and **a derived list that must stay honest when the plan changes**.

## 1. Clarify in one breath
- **Recipes** are public content, written by editors and users, changed rarely, read constantly.
- A **meal plan** is per user: a set of `(date, meal_slot, recipe_id, servings)` entries.
- A **shopping list** is derived from the plan plus the user's pantry, minus what they already have.
- Search is by **ingredient, cuisine, time, diet** — not by free text on the title alone.

## 2. Recipe content: static enough to cache everything
- The recipe body (ingredients with quantities, steps, nutrition, images) is a document keyed by `recipe_id`, versioned on edit.
- Serve it from a CDN: the document is immutable per version, so the URL can carry the version and the cache never needs invalidation — a new version is a new URL.
- Images go to object storage, resized variants generated on upload by a worker, served by URL.
- Edits create a new version and flip "current"; old versions are kept for a while so a cached plan that points at an old version still renders.

## 3. Search over ingredients, not just titles
- Index each recipe with a normalised ingredient list (`ingredient_id` from a canonical dictionary — "chicken thigh" and "boneless chicken thighs" are one entity plus a cut), diet flags, cuisine, total time, and a text field for the title and description.
- "Quick chicken dinner with what I have" becomes a structured query plus a text query: filter `time <= 30`, `diet` matches, `ingredient_id IN (pantry)`; rank by how much of the ingredient list the user already has — a scoring function over the index, not a join at query time.
- A dedicated search engine (or Postgres full-text plus a denormalised ingredient array with a GIN index) is fine at this size; say which and why. The awkward part is the **ingredient dictionary**: the query needs entity ids, so write-time normalisation does the hard work so read-time stays simple.

## 4. The meal plan is a small, per-user object
- `meal_plan_entry(plan_id, user_id, plan_date, slot, recipe_id, servings, recipe_version)` — a handful of rows per user per week.
- Load a week in one query by `(user_id, plan_date BETWEEN ? AND ?)`. Shard by `user_id`; nothing crosses users.
- Plan changes are edits and deletes of individual entries, so the plan never needs an event log — but the shopping list does (see below).

## 5. The shopping list is a projection that must not lie
- Ingredients for a recipe are scaled by `servings / recipe_base_servings`. Do that arithmetic with a rational or decimal type, never floats.
- The list is **derived**, but users tick things off and add their own items, so you cannot simply recompute it on every read and throw away their ticks.
- Model it as: `list_item(list_id, user_id, ingredient_id, quantity, unit, source (plan|manual), checked, plan_entry_id)`.
  - When a plan entry is added or changed, emit an event; a small handler recomputes that entry's contribution and upserts list rows tagged with `plan_entry_id`.
  - When an entry is removed, delete only the rows whose `plan_entry_id` matches and keep anything the user added or ticked manually.
- Unit conversion (cups vs grams) lives in the canonical ingredient table: convert to a base unit for storage and display in the user's preferred unit. Mixed units for the same ingredient merge into one line — that is the whole value of the feature.
- Idempotency: the handler stores `(plan_entry_id, recipe_version)` it last applied; a redelivered event is a no-op.

## 6. Pantry, and why it is optional
- The pantry (`user_id, ingredient_id, quantity, expiry`) is the same shape as the list. Subtract it when generating the list, and say that pantry is best-effort: users rarely keep it current, so never block list generation on it.

## 7. Edges worth naming
- **Serving scaling**: rounds awkwardly (2.5 eggs). Round up for shopping, state the rule.
- **Allergies** are hard filters from the user profile, applied in search and again when generating the list — a filter that runs twice is cheaper than one that misses.
- **Offline ticks**: the mobile client queues toggles with a client timestamp; last write wins per item, which is fine because ticks are not money.
- **Seasonal traffic** (New Year, Thanksgiving) is a read spike on search and recipes: cache hot queries, precompute the "popular this week" list on a schedule.

## 8. What the interviewer is listening for
- "Recipes are immutable per version, so the CDN cache needs no invalidation."
- "Search runs on normalised ingredient ids; the dictionary is the hard part."
- "The shopping list is a projection keyed by the plan entry, so removing a meal removes only its contribution and leaves the user's ticks alone."
- "Servings scaling is decimal arithmetic and an explicit rounding rule."
