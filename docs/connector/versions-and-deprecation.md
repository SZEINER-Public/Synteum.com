[Synteum documentation](../../README.md) / [AI connector and API](README.md)

# Versions and deprecation

Which version of the Synteum API is current, and when the old API from before version 1 stops working.

Last updated: 2026-11-28

Synteum has one current API version. The old API from before that version still works until a fixed date.

- The current API is version 1. Synteum publishes a machine-readable OpenAPI description of it.
- The old API from before version 1 still works, but it is frozen and gets no new features.

## Action needed

The old API stops working on 1 May 2027. Every answer of the old API carries the header `Deprecation: true` and the header `Sunset: Sat, 01 May 2027 00:00:00 GMT`.

1. If your integration uses the old API, move it to API v1 before 1 May 2027.
