[Synteum documentation](../../README.md) / [Security, privacy and platform](README.md)

# How your data is protected

How Synteum encrypts your text, records changes, signs API answers and protects passwords, keys and workspaces.

Last updated: 2026-12-13

Synteum protects your data with encryption, an audit log and strict access rules. This page lists each protection.

## Encrypted text

- Synteum encrypts task titles, descriptions, comments and other text that you write. It uses a key of your workspace and encrypts the text before it stores it.
- Synteum never writes this text to logs or error messages.
- Synteum finds your email address through a keyed index. The index itself does not reveal your address.
- Each note has its own key. Synteum protects the keys of the project notes with ML-KEM-768 and X25519, a method that also resists future quantum computers.

## Audit log and signed answers

- Every change in a workspace goes into an audit log. The log shows if someone altered it.
- Synteum signs every answer of its API, so a client can check that the answer came from Synteum.

## Access to workspaces

- A workspace that you do not belong to looks exactly like a workspace that does not exist.

## Passwords and keys

- Synteum stores account passwords only as strong one-way hashes.
- Synteum never stores chat passwords or vault keys in readable form.
- Synteum never stores note passwords. It calculates the key of a locked note from the password with Argon2id.

## Protection against abuse

- Synteum slows down repeated failed or suspicious requests and blocks them for a while.
