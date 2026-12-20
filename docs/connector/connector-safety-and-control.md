[Synteum documentation](../../README.md) / [AI connector and API](README.md)

# Connector safety and control

How you see and limit the AI clients that use the Synteum connector, and how the connector handles your data and sign-in.

Last updated: 2026-12-13

This page explains what you can see and change for each AI client, and how the connector handles your data and your sign-in.

![Make read-only and Disconnect on the MCP screen](../assets/connector/connector-safety-and-control/control.png)

- The **MCP** screen of the dashboard shows every connected client, with its recent calls and the AI traffic.

  ![Recent calls and AI traffic on the MCP screen](../assets/connector/connector-safety-and-control/opt-mcp-screen.png)

- You can make a client read-only with **Make read-only**, or disconnect it with **Disconnect**.

  ![Make read-only and Disconnect](../assets/connector/connector-safety-and-control/opt-readonly.png)

- The connector keeps recent calls for 24 hours.
- The connector stores no copy of your workspace content. To find a workspace by name, it keeps your list of workspaces in memory for up to 2 minutes.
- The connector reaches Synteum only through the same API that the dashboard uses.
- The connector stores the sign-in of each connection encrypted. The sign-in ends with your Synteum session.
- A security test of the connector found two issues. Both issues are fixed.

## Abuse protection

![The limits for connected apps on the MCP screen](../assets/connector/connector-safety-and-control/abuse-protection.png)

- The connector judges a signed-in client by its Synteum account, never by its network address.
- Repeated suspicious calls first pause the client for a few minutes. Next, the client becomes read-only. At last, the client is disconnected.
- A delete, an archive or the removal of a member through the connector needs two-factor authentication on your Synteum account.

  ![Set up two-factor authentication on the MCP screen](../assets/connector/connector-safety-and-control/opt-2fa.png)

- Free accounts have daily limits for changes, deletes, invitations, public links and uploads through the connector.

  ![See your daily limits on the MCP screen](../assets/connector/connector-safety-and-control/opt-limits.png)

- When you connect an AI client, the consent page marks a client that Synteum cannot confirm as an **Unverified app**.
