[Synteum documentation](../../README.md) / [Product guide](README.md)

# Import

Bring boards into Synteum from CSV, Trello, Notion or a file that an AI chat prepared, and see what the import keeps.

Last updated: 2026-12-13

Import brings existing boards into Synteum. The import wizard shows what it will create before anything is saved.

## What you can import

![Select Import in the rail](../assets/guide/import/import.png)

- A CSV table.

  ![The import wizard](../assets/guide/import/opt-sources.png)

- A Trello board export.
- A Notion export.
- A file that an AI chat prepared with our import prompt.

## People in the file

- The wizard lists each person of a Trello, Notion or table file.
- For each person, you choose a member, an email invitation or nobody. Assignees and reporters follow your choice.
- An invited person gets their tasks when they accept the invitation.

## Before anything is saved

The import wizard shows the boards and tasks that it will create. Nothing is saved until you start the import.

## What the import keeps

- A value that has no matching field is kept as a line in the task description.
- If the wizard cannot read a value, such as a date or a priority, it keeps the value in the description and shows a note.
- The wizard lists the items that it does not import, such as a row without a title, under **Not imported**.
