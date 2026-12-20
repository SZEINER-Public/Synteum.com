[Synteum documentation](../../README.md) / [AI connector and API](README.md)

# What the connector can do

The Synteum data that Claude, ChatGPT and other AI clients can read and change through the connector, and how it guards deletes.

Last updated: 2026-12-15

Within your role, the connector can do almost everything that you can do in the dashboard. This page lists what it can do and how it asks before an action that cannot be undone.

![The tools that the AI clients used, on the MCP screen](../assets/connector/what-the-connector-can-do/tools.png)

- Accounts and workspaces: list them, choose a default workspace and switch accounts.
- Workspaces, members, invitations and join codes: create, change, invite and remove.
- Projects, boards and columns: create, rename, move and delete. Projects can also be archived, and boards can be exported and imported.
- Tasks: list, search, create one or many, change, move, archive, restore and delete.
- Comments, checklists, tags, links between tasks, logged time and timeframes.
- Mind maps: read, edit and see who is present.
- Project chat: list the channels, read messages and send a message within your chat level.
- Notes: list, read, create, edit, move and merge the notes that an owner or admin shared with AI, with a link to each note. See [Notes](../guide/notes.md).
- Notifications, alerts and activity.
- Files: list, read, upload, rename and delete.
- Task Graph: answers how tasks connect, for example what blocks a task, the critical path of a board or what slips when a task slips.
- Link suggestions: lists links that Synteum guesses, and accepts or rejects the suggestion that you choose.
- Task style: titles follow the style that your workspace chose (Standard, Game development, Conventional, Plain or Prompt formula).
- An interactive task board view and a picture panel inside Claude and ChatGPT.

## Files and pictures

- The connector uploads text files, code files and pictures of up to 25 MiB to a task. The storage limit of your workspace applies.
- The connector refuses programs, scripts, libraries and archives.
- In ChatGPT on the web and on the desktop, the connector takes a file that you attach in the chat directly.
- In Claude and in the ChatGPT mobile apps, the connector gives you an upload link. You open the link in a browser and drop one file. The link works one time and for 15 minutes.
- The picture panel shows the pictures of a task as thumbnails with file name and size. A click on a thumbnail opens the picture.
- When Claude reads a PNG, JPEG, GIF or WebP picture of up to 3.5 MiB, Claude sees the picture and can describe it. ChatGPT does not see the picture.
- Each picture also gets a view link that opens it in a browser. The link works for 15 minutes. Anyone who has the link can open the picture during this time.

## Safety

- Before a delete or another action that cannot be undone, the connector shows a preview. It acts only after you confirm the preview.
- If the data changed after the preview, nothing happens.
- Task Graph shows only the boards that you can see.
- The connector never takes a chat password or a note password. A locked chat or a locked note stays closed to it.
- The connector cannot read a part of a note that is hidden from AI or from both people and AI. It tells your AI client how many parts are hidden, and gives you the link of the note, so you can see them in Synteum.
