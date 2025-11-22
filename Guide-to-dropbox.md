This is the complete Dropbox App Review guide for your app reviewer.

---

# SSDA – Dropbox App Review User Guide

**For Dropbox App Reviewers**

This document explains how to use the SSDA app with Dropbox, step-by-step, so that the Dropbox Review Team can verify all required behaviors:
authentication, folder creation, file creation, syncing, note editing, and file operations.

Red-highlighted buttons in screenshots indicate **important actions the reviewer must press**.

---

# 1. Language Selection

At the top-right corner of the app, you can switch the language.

**→ Please press the `EN` button to switch to English mode before testing.**

![Screen Shot 2025-11-22 at 19 48 33](https://github.com/user-attachments/assets/fcd59186-1872-44e0-9583-0ae8f4a72c36)


---

# 2. Connecting Dropbox

### Open the Settings Page

Open **Settings** from the side menu and select the **Dropbox** tab.

### Log in to Dropbox

To begin authentication:

**→ Press the blue `Login` button to start Dropbox OAuth.**

![Screen Shot 2025-11-22 at 19 50 05](https://github.com/user-attachments/assets/6eb889bb-f497-4fca-916d-866416a32121)

After login, the connection status will show **Synced**.

![Screen Shot 2025-11-22 at 20 05 54](https://github.com/user-attachments/assets/c2229541-ead5-485a-9ccd-d6d28acb0a98)

Click the dropbox icon(red-highlighted) to see your files.

# 3. File Management via Dropbox

### Files Page

The **Files** page allows you to browse and upload files into Dropbox.

Initially, if no files exist, you will see a message like “Drop files here to upload.”

![Screen Shot 2025-11-22 at 20 06 50](https://github.com/user-attachments/assets/8ab33b69-b18e-4206-a0a3-373f8ee1aec4)

### Uploaded Files & Back Navigation

Once files are uploaded, they appear in the list.

To return to the previous screen:

![Screen Shot 2025-11-22 at 20 06 56](https://github.com/user-attachments/assets/8ac6f6a4-a044-46ce-9a61-a3e9a30f3379)

**→ Press the back arrow in the top-left corner.**

# 4. Creating a New Book (Project)

Users can create new books.

### Create Book Button

**→ Press the `+ New Book` button**
or
**→ Press the `Register a new book` button**.

![Screen Shot 2025-11-22 at 20 08 51](https://github.com/user-attachments/assets/b5921e13-1d73-4d80-aed2-91d48fee9909)

### Select a Genre

Choose the book type (e.g., Novel).

![Screen Shot 2025-11-22 at 20 10 07](https://github.com/user-attachments/assets/c91a0ade-0670-4417-a6db-9afec7f72fc0)

**→ Press the `Next` button.**

### Select Storage (_Important_)

You must choose where the new book will be stored:

* SSDA Server
* **Dropbox Storage (required for review)**

![Screen Shot 2025-11-22 at 20 10 16](https://github.com/user-attachments/assets/637f8697-9396-45af-b7b1-821e74d47a88)

**→ Select `Dropbox Storage`, then press `Next`.**

### Enter Book Information

Fill in:

* Title (required)
* Summary (optional)

![Screen Shot 2025-11-22 at 20 10 29](https://github.com/user-attachments/assets/37468731-3f7e-4d3b-8061-706d51fcd914)

**→ Press the `Create` button to proceed.**

### Workspace Initialization

The app will now create the working folder structure inside Dropbox.

![Screen Shot 2025-11-22 at 20 10 58](https://github.com/user-attachments/assets/9e713b61-1c95-4a2b-bdcf-29c36bc65a9d)

During this process, the app automatically creates the directory structures like :

```
SSDA_DATABASE/
 └ WORKSPACE/
      └ <collection-id>/
          └ books/
              └ <book-id>/
```

# 5. Opening a Book

After creation, the book appears in the **My works** list.

To open your new book:

![Screen Shot 2025-11-22 at 20 11 11](https://github.com/user-attachments/assets/bc969743-5268-4720-9ab1-a434976c5ca4)

**→ Press the `Open` button.**

# 6. Loading works from Dropbox

When opening the book, the app checks several sync requirements:

When all checks are complete:

![Screen Shot 2025-11-22 at 20 13 08](https://github.com/user-attachments/assets/17ceb3b2-b5c5-45f6-817c-fe4114455095)

**→ Press the `START` button.**

# 7. Creating a New Note

Within a book, users can create notes (chapters, documents).

### Add Note Button

To add a note:

![Screen Shot 2025-11-22 at 20 13 50](https://github.com/user-attachments/assets/e1abdf8b-207d-4bc2-b1e8-650f4d92128f)


**→ Press "New note" icon in the upper area of the note panel.**

### Note Title

In the **Add Note** screen:

* Enter the Title (required)

![Screen Shot 2025-11-22 at 20 14 33](https://github.com/user-attachments/assets/d7262812-d63e-4e98-946f-48b604e7648e)

**→ Press the `Create Note` button.**

# 8. Writing Notes

The newly created note opens in an editor.

![Screen Shot 2025-11-22 at 20 15 56](https://github.com/user-attachments/assets/e974a24f-13a2-4cf7-8a7a-ee6944303dbb)

All edits are automatically saved to Dropbox as files inside the book’s `notes/` directory.

# 9. Dropbox Folder Structure Verification

Example structure:

```
Apps
 SSDA_DATABASE/
  └ WORKSPACE/
       └ test/
           └ books/
               └ <book-id>/
                   └ notes/
                       └ Test note.ssda.md
```

![Screen Shot 2025-11-22 at 20 17 33](https://github.com/user-attachments/assets/7a6f9df7-b97f-4297-894a-5b1ce7916fc6)

Please open Dropbox’s website to confirm that files appear and update correctly.

# 10. Opening the Plugin Panel (Editor Tools)

In the note editing screen, users can open the plugin side panel.

![Screen Shot 2025-11-22 at 20 19 12](https://github.com/user-attachments/assets/8dbc972b-c57c-4a14-87c9-bdce0e35cb10)

**→ Press the panel icon in the top-right corner.**

# 11. Dropbox File Panel

In the side panel, selecting **File** shows Dropbox files:

* Thumbnails
* File name
* File size
* Delete icon

![Screen Shot 2025-11-22 at 20 20 04](https://github.com/user-attachments/assets/c58ce9f4-8660-4b8c-b849-0477a1c2fc47)

Deleting a file here also deletes it directly from Dropbox.

# **End of Document**

Bye!
