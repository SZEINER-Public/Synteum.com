[Synteum documentation](../../README.md) / [Product guide](README.md)

# Notes

How project notes work, how folders and tags sort them, how a note password protects one note, and how AI access shares notes.

Last updated: 2026-12-15

Each project has notes for text that is not a task, such as plans, meeting notes and runbooks. Open **Notes** in the project sidebar.

## Write notes

- Every member of the project reads the notes. Owners, admins and members write them. Viewers only read.
- A note uses one of three formats: **Markdown** in the GitHub style, **Plain text** or **Blocks** (headings, text, bullets and checklists).

  ![The three formats of a note](../assets/guide/notes/opt-formats.png)

- Type `[[` in a note to link to another note, a task or a board. **Connections** shows the links of a note, a folder or the project as a map.

  ![Connections of the notes](../assets/guide/notes/opt-connections.png)

- **Add to mind map** puts a note on a project mind map. The mind map shows only the title of the note.

  ![Add to mind map on an open note](../assets/guide/notes/opt-add-to-map.png)

- The search in the top bar finds notes by title, tag and text. It finds a locked note only by title and tag.

  ![Search notes](../assets/guide/notes/opt-search.png)

- A project holds up to 1000 notes and folders.
- The buttons of an open note are icons: **Edit** (pencil), **Connections**, **Open as document**, **Copy link**, **Add to mind map** and **Set a password** (lock). Move the pointer onto an icon, or select it with the keyboard, to see its name.

## Folders and tags

- Folders sort notes. A folder can hold other folders, up to 8 levels deep.

  ![New folder in the notes](../assets/guide/notes/opt-folders.png)

- Notes and folders have tags. A note shows the tags of its folders as dashed tags and appears under them in the tag filter.

  ![Folders and tags of the notes](../assets/guide/notes/opt-tag-filter.png)

- A tag uses one of the colors of the board tags. The color of a tag is the same in the whole project.

To add a tag:

1. Select **+** next to the tags of a note or a folder.

   ![Select + next to the tags](../assets/guide/notes/tags-step-1.png)

2. Type the name of the tag.

   ![Type the name of the tag](../assets/guide/notes/tags-step-2.png)

3. Select a color.

   ![Select a color](../assets/guide/notes/tags-step-3.png)

4. Select the tick.

   ![Select the tick](../assets/guide/notes/tags-step-4.png)

## Hidden parts

The editor has three buttons that hide a part of the text:

- **Hide from AI**: people see the text. AI clients never see it.
- **Hide from people**: people see a black bar. Synteum sends the text only after a confirmation. AI clients see the text.
- **Hide from AI and people**: people see a black bar, and AI clients never see the text.

To hide a part of the text:

1. Open the note and select **Edit**.

   ![Open the note and select Edit](../assets/guide/notes/hide-step-1.png)

2. Select the text.

   ![Select the text](../assets/guide/notes/hide-step-2.png)

3. Select **Hide from AI**, **Hide from people** or **Hide from AI and people**.

   ![Select Hide from AI, Hide from people or Hide from AI and people](../assets/guide/notes/hide-step-3.png)

4. Select **Save**.

   ![Select Save](../assets/guide/notes/hide-step-4.png)

- When an AI client changes the text, it keeps each part that is hidden from it in place.

To change a part that is hidden from people:

1. Open the note.

   ![Open the note](../assets/guide/notes/hide-edit-step-1.png)

2. Select **Edit**.

   ![Select Edit](../assets/guide/notes/hide-edit-step-2.png)

3. Confirm with your password, or with a two-factor code if two-factor authentication is on.

   ![Confirm with your password](../assets/guide/notes/hide-edit-step-3.png)

4. Change the text between `{{hide:people}}` and `{{/hide}}`.

   ![Change the text between the hide markers](../assets/guide/notes/hide-edit-step-4.png)

5. Select **Save**.

   ![Select Save](../assets/guide/notes/hide-edit-step-5.png)

- After the confirmation, the editor shows each hidden part with its marks and its text.
- If you cancel the confirmation, the editor shows each part that is hidden from people as a numbered marker. Keep the marker to keep the hidden part, or delete the marker to remove it.

To show a part that is hidden from people:

1. Select the black bar.

   ![Select the black bar](../assets/guide/notes/reveal-step-1.png)

2. Confirm with your password, or with a two-factor code if two-factor authentication is on.

   ![Confirm with your password](../assets/guide/notes/reveal-step-2.png)

- A short part shows in place. A longer part opens in a panel above the text. Both have a button to copy the text and a button to cover it again.
- The text is covered again after two minutes. After 10 minutes, you confirm again.
- Each time a person shows a hidden part or opens the editor with the hidden parts, Synteum writes it into the audit log. The audit log never holds the hidden text.

## Links and document view

Each folder and each note has its own link. The address in the browser changes when you open a folder or a note, and the back button of the browser goes back to the previous one.

- A link to a folder opens the folder.
- A link to a note opens the note in its formatted view.
- A document link shows only the note, as a page that you cannot edit. The page shows the name, the project, the folder, the tags and the time of the last save.
- A link works only for members who can open the project.

To copy the link of a note:

1. Open the note.

   ![Open the note](../assets/guide/notes/copy-link-step-1.png)

2. Select **Copy link**.

   ![Select Copy link](../assets/guide/notes/copy-link-step-2.png)

To show a note as a document:

1. Open the note.

   ![Open the note](../assets/guide/notes/document-view-step-1.png)

2. Select **Open as document**.

   ![Select Open as document](../assets/guide/notes/document-view-step-2.png)

3. To go back, select **Back to the notes**.

   ![Select Back to the notes](../assets/guide/notes/document-view-step-3.png)

## Note passwords

Owners and admins can lock one note with a password. The other notes of the project stay open.

- The text of a locked note stays encrypted until a person opens it with the password. Its title, folder and tags stay visible.
- Search shows a locked note with a lock icon.
- An opened note stays open for 15 minutes without use, and for 2 hours at most. **Lock now** closes it at once. Signing out closes every opened note.
- Synteum never stores the note password, only a key that it calculates from the password. Without the password, nobody can read the text, Synteum included.

To lock a note:

1. Open the note.

   ![Open the note](../assets/guide/notes/password-step-1.png)

2. Select **Set a password**.

   ![Select Set a password](../assets/guide/notes/password-step-2.png)

3. Type a password of 8 characters or more, two times.

   ![Type a password two times](../assets/guide/notes/password-step-3.png)

4. Select **Save the password**.

   ![Select Save the password](../assets/guide/notes/password-step-4.png)

To read a locked note, type the password and select **Open the note**.

> [!WARNING]
> If all people forget the password of a note, nobody can read its text again.

## AI access

AI access lets an AI client that you connected through the AI connector, such as Claude or ChatGPT, read and edit notes. It is off for every note until an owner or admin turns it on.

- AI access on the project covers every note of the project. On a folder, it covers the folder and all folders and notes in it.

  ![AI access for all notes of the project](../assets/guide/notes/opt-ai-tree.png)

- A note in a shared folder or project shows AI access as on and locked. To stop it, turn off AI access where it was turned on.
- The AI client reads notes and changes their title, text and tags. It also creates notes in a shared folder, or at the top level of a shared project.
- The AI client moves a note into another shared folder, or to the top level of a shared project.
- The AI client merges two shared notes: it adds one note to the end of another note and removes the first note. It shows a preview first, and the merge needs two-factor authentication on your account. Synteum joins the texts on the server, so the hidden parts move with their values and the AI client never reads them.
- The AI client cannot create or move folders. It cannot delete or lock a note, and it cannot change AI access.
- A locked note stays hidden from the AI client, also when it is shared. The AI client never asks for a note password.
- Notes with AI access show a robot icon in the list.

To share notes with AI clients:

1. Open **Notes** of the project.

   ![Open Notes of the project](../assets/guide/notes/ai-access-step-1.png)

2. Select **All notes** for the whole project, or select a folder or a note.

   ![Select All notes for the whole project](../assets/guide/notes/ai-access-step-2.png)

3. Turn on **AI access**.

   ![Turn on AI access](../assets/guide/notes/ai-access-step-3.png)

