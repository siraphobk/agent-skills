# Read-back template

## Shape

Goal, Steps I will take, Done when, and Gaps always appear. Omit another section when it has no
content. On a revision, put `(changed)` after each item that changed.

```markdown
## Read-back

**Goal:** <one sentence: what changes, and why>

**Understanding**
<Two to five sentences: the situation, the problem, and the approach we chose. Use the project's
own terms.>

**Requirements**
- Must: <behavior the result must have>
- Must not: <behavior the result must not change>
- Constraints: <rules, limits, conventions>

**Decisions**
- <decision>. <Reason, and who settled it: you, me, or a named source.>

**Assumptions** (inferred, not confirmed)
- A1. <item>

**Steps I will take**
1. <action> in `<path>`.
2. Run `<command>`.
3. Stop for your approval before <outward action>.

(When the requested work is already complete, write: None. All requested work is complete.)

**Done when:** <observable condition. For complete work, the conditions that are already true.>

**Out of scope**
- <item>

## Gaps
1. <question>? Recommended: <answer>, because <reason>.

(When there is no gap, write: None. Every aspect is covered.)

## Improvements
- <suggestion>, because <reason>.

Approve this read-back, or correct it.
```

## Worked example

The discussion: mobile clients retry `POST /orders` and create duplicate orders. The user and the
agent agreed to honor an `Idempotency-Key` header, stored in Postgres for 24 hours.

```markdown
## Read-back

**Goal:** Stop duplicate orders when a client retries `POST /orders`, by honoring an
`Idempotency-Key` header.

**Understanding**
Mobile clients retry `POST /orders` after a 10-second timeout. The first request often succeeds
late, so the retry creates a second order. We agreed that the server stores the first response
under the client's key. Every repeat of that key gets the stored response.

**Requirements**
- Must: return the stored status and body for a repeated key within 24 hours.
- Must: return `422` when a repeated key arrives with a different request body.
- Must not: change behavior for a request without the header.
- Constraints: Postgres only, no Valkey. Adapter queries use the Bun query builder.

**Decisions**
- Store keys in a new `idempotency_keys` table. You chose Postgres so that the key and the order
  commit in one transaction.
- Keep keys for 24 hours. You took this value from the client retry window.

**Assumptions** (inferred, not confirmed)
- A1. A key belongs to one customer, so two customers can send the same key.
- A2. A repeat that arrives while the first request still runs gets `409 Conflict`.

**Steps I will take**
1. Add `migrations/0042_idempotency_keys.sql` with the table and a unique index on
   `(customer_id, key)`.
2. Add `IdempotencyStore` with `Get` and `Save` in `internal/adapter/postgres/idempotency.go`.
3. Wrap `CreateOrder` in `internal/http/orders.go`. It reads the key, checks the store, and saves
   the response in the order transaction.
4. Add table tests in `internal/http/orders_test.go`: first request, replay, replay with a
   different body, and a request without the header.
5. Run `go build ./... && go test ./...`.
6. Stop for your review before any commit.

**Done when:** a replayed key returns the first response, no second order exists, and all tests
pass.

**Out of scope**
- A cleanup job for expired keys.

## Gaps
1. Does the server store a `500` response under the key? Recommended: no, because the client must
   be able to retry a server error.
2. Is the header required for mobile clients? Recommended: optional, because older app versions
   do not send it.

## Improvements
- Store a SHA-256 hash of the request body, not the full body, because the `422` check needs only
  equality.

Approve this read-back, or correct it.
```

## Too coarse compared to right

Too coarse:

```markdown
**Goal:** Add idempotency.

**Steps I will take**
1. Add storage.
2. Update the handler.
3. Add tests.
```

This read-back gives no paths, no check, and no done condition. The user cannot see a wrong step,
so approval confirms nothing. The worked example above is the right density.
