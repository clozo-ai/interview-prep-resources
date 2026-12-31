# REST API design interview questions and answers

API design rounds look open-ended, but the same six questions come back. Here is what a strong answer sounds like for each.

## 1. "Design the endpoints for a task manager"

Start with resources, not verbs:

```
GET    /projects/{id}/tasks?status=open&cursor=...&limit=50
POST   /projects/{id}/tasks
GET    /tasks/{id}
PATCH  /tasks/{id}
DELETE /tasks/{id}
```

Then say three things unprompted:

- **Pagination is cursor-based**, not offset, because tasks get inserted at the top and offset pages skip rows.
- **Filtering and sorting** are query parameters with a documented allow-list; never pass raw column names to `ORDER BY`.
- **`PATCH` takes only the fields to change**; a `PUT` that replaces the whole object forces clients to send fields they do not own.

## 2. "How do you handle idempotency?"

For `POST`, the client sends an `Idempotency-Key` header. The server stores `key -> response` for 24 hours; a retry with the same key returns the stored response instead of creating a second task. `PUT` and `DELETE` are naturally idempotent by HTTP semantics - say that, because it shows you know the difference between "safe" and "idempotent".

## 3. "What status codes would you return?"

- `201 Created` with a `Location` header when a resource is created.
- `200` on read and on a `PATCH` that returns the updated object.
- `204` on delete.
- `400` for a malformed body, `422` for a well-formed body that fails validation.
- `401` unauthenticated, `403` authenticated but not allowed, `404` when the caller may not know the resource exists.
- `409` on a conflicting state transition, `429` with `Retry-After` when rate limited.

The senior detail: **an error body is part of the API**. Return `{ "error": { "code": "task_already_closed", "message": "...", "field": "status" } }` so clients can branch on `code` without parsing prose.

## 4. "How do you version the API?"

Version in the URL (`/v1/`) if you want the simplest routing, or a dated header if you want to keep URLs stable. Then state the policy: additive changes are not breaking; removing a field, changing a type or loosening an enum is. Keep the old version alive for a published window and count calls to it before turning it off.

## 5. "How do you design for scale and rate limits?"

- Rate limit per API key, token bucket, `X-RateLimit-Remaining` and `Retry-After` on `429`.
- List endpoints are the expensive ones: require `limit`, cap it, default it, and never let a client ask for everything.
- ETags with `If-None-Match` for polling clients so an unchanged resource is a cheap `304`.
- Long-running operations return `202 Accepted` and a job id the client polls.

## 6. "REST or GraphQL or gRPC - why?"

Give a real trade-off instead of a preference: REST for a public, cacheable, discoverable API; GraphQL when many clients need different slices of the same data and over-fetching is a measured problem; gRPC for internal service-to-service calls where latency and schema contracts matter. Then pick one for this case and defend it.

## The follow-ups interviewers like

- "What happens if the client retries a `PATCH` twice?" - same result, because the fields are set to a value not incremented.
- "How do you expose a state change?" - a `POST /tasks/{id}/close` action endpoint, or a `status` field on `PATCH`. Say which and why.
- "How do you document it?" - OpenAPI as the source of truth, generated clients, examples for every error code.

Practise saying the resource list, the pagination choice and the error contract in the first two minutes. Those three sentences make the rest of the round feel easy.

Free worked interview questions: [interview.clozo.ai/q](https://interview.clozo.ai/q/?utm_source=github&utm_medium=organic&utm_campaign=50ch&utm_content=IC-2026-12-31-36)
