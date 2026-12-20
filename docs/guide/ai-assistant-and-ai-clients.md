[Synteum documentation](../../README.md) / [Product guide](README.md)

# AI assistant and AI clients

Use the AI assistant in Synteum, connect Claude or ChatGPT as an AI client, and control Claude auto-connect.

Last updated: 2026-11-28

Synteum works with AI in two ways. The AI assistant changes tasks inside Synteum, and AI clients such as Claude or ChatGPT connect to Synteum from outside.

## AI assistant

- You find the AI assistant and your Anthropic API keys in **Settings**, **AI**.

  ![The AI tab of the settings](../assets/guide/ai-assistant-and-ai-clients/opt-ai-settings.png)

- The assistant reads and changes tasks with your role, through your own Anthropic API key.
- It shows every change first and changes nothing until you apply it.
- Task text is sent to the AI provider you choose, Anthropic.

## Connect Claude or ChatGPT

1. Open **MCP**.

   ![Open MCP](../assets/guide/ai-assistant-and-ai-clients/connect-step-1.png)

2. If an AI client is already connected, select **Connect another AI client**.

   ![Select Connect another AI client](../assets/guide/ai-assistant-and-ai-clients/connect-step-2.png)

3. Select **Copy link** to copy the connector link.

   ![Select Copy link to copy the connector link](../assets/guide/ai-assistant-and-ai-clients/connect-step-3.png)

4. In Claude or ChatGPT, add a custom connector.
5. Paste the link into the custom connector.
6. Sign in with your Synteum account.

   ![Sign in with your Synteum account](../assets/guide/ai-assistant-and-ai-clients/connect-step-6.png)

- **Connected AI clients** shows your connected clients. **Recent calls** and **AI traffic** show their calls.

  ![Connected AI clients and their recent calls on the MCP screen](../assets/guide/ai-assistant-and-ai-clients/opt-clients.png)

- You can disconnect a client or make it read-only at any time, with **Disconnect** or **Make read-only**.

  ![Make read-only and Disconnect](../assets/guide/ai-assistant-and-ai-clients/opt-readonly.png)

- Cards that an AI client is working on show an **AI working** label.

  ![A task card with the AI working label](../assets/guide/ai-assistant-and-ai-clients/opt-ai-working.png)

- The section [AI connector and API](../connector/README.md) has the details.

## Claude auto-connect

- A member can allow Claude to sign them in to one workspace without a password. It is off by default.

  ![Trust a Claude organization for auto-connect](../assets/guide/ai-assistant-and-ai-clients/opt-auto-connect.png)

- Such a session sees only that one workspace. It cannot do actions that need your password.
- Auto-connect never creates an account or a membership.
