[Synteum documentation](../../README.md) / [Product guide](README.md)

# Files, Drive and storage

How task files are stored and protected, how Google Drive keeps description images and imports, and how sharing decides who opens task files.

Last updated: 2026-11-28

You can attach files to tasks, keep some files in your own Google Drive, and decide who can open task files.

## Task files

- You can attach files to a task. Files are stored encrypted on Synteum servers, and everyone who can read the task can open them.

  ![A file attached to a task](../assets/guide/files-drive-and-storage/opt-attach.png)

- When **Protect new files with my vault** is on, your browser encrypts new files before upload. Then our servers hold only encrypted data.

  ![Protect new files with my vault](../assets/guide/files-drive-and-storage/opt-protect.png)

- **Settings**, **Storage** shows the space that a project uses against its limit. Each uploader and each project has a limit.

  ![The Storage tab of the settings](../assets/guide/files-drive-and-storage/opt-storage.png)

- Text and Markdown files open in the viewer, as source or as formatted text.

  ![A Markdown file in the viewer](../assets/guide/files-drive-and-storage/opt-viewer.png)

- The viewer never loads remote images and never runs content from the file.

## Google Drive

![The Drive screen](../assets/guide/files-drive-and-storage/drive.png)

- When you connect your own Google account in Account settings, description images and imports go to your Google Drive.

  ![Connect a Google account on the Profile tab](../assets/guide/files-drive-and-storage/opt-google.png)

- Synteum never changes the sharing settings of your Google Drive.

## Sharing

![The Sharing tab of the settings](../assets/guide/files-drive-and-storage/sharing.png)

- **Settings**, **Sharing** decides who can open task files.
- Each level takes the access of the level above, unless it sets its own. A cap limits how open the levels below can be.

  ![The cap for the levels below](../assets/guide/files-drive-and-storage/opt-sharing-cap.png)

- Synteum checks access on every download.
