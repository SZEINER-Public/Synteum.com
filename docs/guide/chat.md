[Synteum documentation](../../README.md) / [Product guide](README.md)

# Chat

How the project chat works, how a chat password locks it, and how Synteum protects the messages and the password.

Last updated: 2026-12-13

Each project has a chat with channels, pinned messages and reactions. This page explains how the chat protects your messages.

![The project chat](../assets/guide/chat/chat.png)

- Every message is encrypted before it is stored.

  ![A message in the project chat](../assets/guide/chat/opt-message.png)

- You can set a chat password to lock the project chat. Each member enters it once, and Synteum remembers it for that member.

  ![Set a chat password](../assets/guide/chat/opt-password.png)

  ![The form of the chat password](../assets/guide/chat/opt-password-form.png)

- When the password changes, the other members enter the new one.
- A member who leaves the workspace must enter the password again if they come back.
- We never store the chat password itself, only a check value. Nobody can calculate the password from that value.
- If chat is briefly unavailable, your boards keep working.
- Each project chat starts with the channel general. An older project gets it when its chat opens for the first time. A deleted general channel does not come back.

  ![The channel general](../assets/guide/chat/opt-general.png)
