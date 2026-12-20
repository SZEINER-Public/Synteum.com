[Synteum documentation](../../README.md) / [AI connector and API](README.md)

# Developer guide to API v1

How to sign in to Synteum API v1, send safe writes, read its answers and receive its webhooks.

Last updated: 2026-11-28

This guide covers the rules that every operation of Synteum API v1 follows. It explains sign-in, writes, answers and webhooks.

## Sign-in methods

- **Browser session:** a session cookie, plus a CSRF token in the `X-CSRF-Token` header on every write.
- **Signed client:** a key for one workspace, with a role and a scope. A workspace admin creates the key.
- A signed client signs each request with `Ed25519`. Each request carries a timestamp and a one-time nonce.
- Every signing failure gets the same `401` answer.
- A few public operations need no sign-in.

## Writing

- Every write needs an `Idempotency-Key` header.
- A repeat with the same key and the same body returns the first answer, for 24 hours after the first request.
- The same key with another body answers `422`.
- Versioned resources need `If-Match`. A request without it answers `428`. A request with an out-of-date copy answers `412`.

### If a resource is busy

A busy resource answers `503` with a `Retry-After` header.

1. If the API answers `503`, send the request again with the same `Idempotency-Key` after the time in `Retry-After`.

## Answers

- Errors follow RFC 9457 problem details (`application/problem+json`), with a code from a fixed list.
- The Synteum service key signs every answer. You can fetch its public keys from `GET /v1/service-key`.
- Every answer that the rate limit counts carries `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset`. A `429` answer carries them too.
- Some answers come before the rate limit check and carry no rate limit headers, for example a failed signature check.
- An unknown workspace and a workspace that you cannot see give the same `404`.

## Webhooks

- You set webhooks per workspace. A webhook address must use HTTPS.
- The service key signs each delivery.
- If a delivery fails, Synteum tries it again 10 times. The waits between tries grow from 5 seconds to 24 hours, so the last try comes about 55 hours after the first.
- Events carry ids and facts only, never the text of your tasks.
