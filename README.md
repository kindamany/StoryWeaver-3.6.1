# StoryWeaver-3.6.1
Updated version of the app that makes saving your work easier and more thorough. 
StoryWeaver v3.6.1 — A practical guide

A brief explanation of its writing interface, project storage, backup system, manuscript compiler, and recovery features.

In plain English, StoryWeaver is a writing studio designed primarily for organizing and writing novels, screenplays, or other complex stories. Rather than treating your work as one long document, it lets you divide it into individual pieces, arrange those pieces visually, connect related events, and then assemble them into a finished manuscript.

The most important thing to understand is that StoryWeaver has two different kinds of saving:

* Saving your active project inside the browser.

* Creating separate backup files that you can keep elsewhere, including Google Drive.

They are not the same thing.

### 1\. What the application can do

### A. Organize your writing visually

The main workspace is a visual story graph. Think of it as a large planning board containing individual cards representing parts of your story.

You can create four kinds of nodes:

| Node type     | Intended use                                   |
| ------------- | ---------------------------------------------- |
| Scene         | An actual scene or chapter section             |
| Clue / Secret | A mystery, revelation, or piece of information |
| Character Arc | A character's development or storyline         |
| World Rule    | Information about the fictional world          |

Each node can contain its own writing and descriptive information.

You can also associate nodes with:

* A title.

* A point-of-view character or subject.

* A timeline day.

* A status.

This is particularly useful for stories with several characters, parallel storylines, flashbacks, or events that happen simultaneously.

### B. Connect related story elements

The nodes can be connected to show relationships between events or story elements.

For example:

* Scene 1 leads to Scene 2.

* A clue is revealed in Scene 3.

* A character arc connects to several scenes.

* An earlier event explains something that happens later.

The connections can be edited, reversed, relabeled, or deleted.

This gives you a way to keep track of how different parts of a complicated story relate to one another.

### C. Write in Markdown

When you select a node, its writing editor opens.

The editor supports Markdown, a simple writing format that uses characters to indicate formatting.

For example:

| What you type      | What it produces  |
| ------------------ | ----------------- |
| **Important**      | Important         |
| *Emphasis*         | Emphasis          |
| ## Chapter heading | A section heading |
| > A quotation      | A block quotation |
| ---                | A scene break     |

There are three editor modes:

* Write: Just the writing area.

* Split: Writing and preview side by side.

* Preview: Shows the formatted result.

There is also a cross-reference feature. You can insert links to other story nodes using `[[Node Title]]`. This is useful for connecting character information, clues, and events without repeatedly copying information.

### D. Keep track of your story

StoryWeaver includes:

* Word counts for individual nodes.

* An overall project word count.

* Estimated reading time for individual nodes.

* Search/filter controls.

* Filtering by point of view and timeline day.

* Automatic arrangement of nodes according to timeline day.

* A Story Continuity Audit.

The Continuity Audit is intended to identify structural problems such as timeline paradoxes, disconnected story elements, and clues that aren't properly connected.

It is a planning aid, not a substitute for proofreading or checking the actual story logic.

### E. Assemble a finished manuscript

This is one of the application's most useful features.

The Novel & Manuscript Compiler can assemble your individual writing nodes into one Markdown manuscript (`.md`).

It offers three ordering methods:

| Method               | What it does                                 |
| -------------------- | -------------------------------------------- |
| Chronological Day(s) | Arranges writing according to timeline day   |
| Custom Novel Order   | Lets you choose the exact chapter sequence   |
| Story Graph Flow     | Follows the causal connections between nodes |

Custom Novel Order supports drag-and-drop rearrangement, up/down controls, and inclusion checkboxes.

You can also choose whether to:

* Include point-of-view and day headers.

* Include only Scene nodes.

The compiler displays the number of sections and total word count. You can copy the resulting manuscript or download it as a Markdown file.

### 2\. Understanding how saving works

This is the most important section if you're using StoryWeaver for serious writing.

### A. Automatic project saving

StoryWeaver saves your working project in the browser's IndexedDB storage.

When you edit a node, it schedules a save approximately 300 milliseconds after the latest edit.

You don't have to press a Save button every time you finish a paragraph.

The application also displays a save indicator. It can show:

* Saving...

* Saved, with file size and time.

* A storage-full warning.

There is also an emergency recovery mechanism that attempts to preserve a copy in localStorage when the page is hidden or closed. When the application opens again, it checks whether that emergency copy is newer than the regular saved project.

My recommendation: Let automatic saving do its job, but periodically create portable backups. Browser storage is not a substitute for an independent backup.

### B. Where your writing is actually stored

Your writing is not automatically saved into the HTML file itself.

It is stored separately in browser storage.

That distinction is extremely important.

For example:

* Opening StoryWeaver on your Android phone creates or accesses the phone's browser storage.

* Opening StoryWeaver on your iPad creates or accesses the iPad's browser storage.

These are separate environments. Copying the HTML file from your phone to your iPad does not automatically transfer your manuscript.

Similarly, deleting browser data, clearing website/file storage, or losing access to the browser's stored data could put your writing at risk.

The app attempts to request persistent browser storage to reduce automatic deletion, but the browser may not grant that request.

### C. Manual saving

There are two useful keyboard shortcuts:

| Shortcut              | Action                               |
| --------------------- | ------------------------------------ |
| Ctrl+S (or Command+S) | Save the current project             |
| Ctrl+E (or Command+E) | Toggle editor preview/split behavior |

On your touch devices, use the application controls rather than relying on keyboard shortcuts.

### 3\. The new backup system

The Project Storage area contains the backup controls.

Spend a few minutes configuring this before beginning substantial writing.

### A. Choose a backup interval

The available intervals are:

* Every 15 minutes.

* Every hour.

* Every 6 hours.

* Every 12 hours.

* Every 24 hours.

The default is one hour.

### B. Choose the backup format

There are two options.

Standard JSON (.json)

Best for simplicity

* Contains your project in readable text form.

* Can be imported back into StoryWeaver.

* Does not require a password.

* Anyone who obtains the file can potentially read its contents.

Encrypted backup (.swenc)

Best for privacy

* Compresses your project.

* Uses PBKDF2 and AES-GCM 256-bit encryption.

* Requires a passphrase to restore.

* The passphrase is not stored by StoryWeaver.

For personal writing that you might want to keep private, I recommend the encrypted option.

Use a strong passphrase of at least 10 characters, preferably several unrelated words. Keep a separate record of it somewhere safe. If you lose it, StoryWeaver cannot decrypt that backup for you.

### C. Choose when backups happen

There are four choices.

| Setting                           | What happens                                                                        |
| --------------------------------- | ----------------------------------------------------------------------------------- |
| Automatic local snapshot + prompt | Saves a local recovery point and asks whether you want to export a portable backup. |
| Automatic local snapshot only     | Saves a local recovery point without asking you to export.                          |
| Prompt me at each interval        | Reminds you to make a portable backup.                                              |
| Manual backups only               | Disables scheduled backup reminders and leaves backup creation to you.              |

One important detail: the backup timer only operates while StoryWeaver is open. Browsers can pause background tabs, so it is not a dependable alarm that will run when the app is closed.

### D. Choose how many local versions to retain

The available choices are:

* 5 versions.

* 10 versions.

* 20 versions.

* 50 versions.

The default is 10.

These are local recovery points, not copies stored in Google Drive.

### E. Identify your device

The application attempts to identify the device automatically.

It recognizes categories such as:

* iPad.

* Android Phone.

* iPhone.

* Computer.

You can change the device name manually.

Backups carry a device ID and device label, and the application displays a phone or computer icon alongside the latest version's information.

### 4\. How to make a backup properly

Here is the procedure that's recommended.

* Open Project Storage

    Find the backup schedule and version protection section.

* Choose your backup settings

    Recommended:

    * Interval: Every hour.

    * Format: Encrypted `.swenc`.

    * Timing: Automatic local snapshot + prompt.

    * Retention: 20 versions.

    * Device name: A recognizable name such as `Android Phone` or `iPad`.

* Select Save Backup Now

    StoryWeaver first attempts to create a local recovery point.

* Enter your encryption passphrase

    If you selected `.swenc`, the encryption dialog appears. Enter and confirm your passphrase.

* Save the resulting file

    The application prepares a downloadable backup file. Use the device's Files interface to save it, then copy or move it into Google Drive.

* Check the backup

    Verify that the file actually appears in Google Drive. StoryWeaver cannot verify the upload itself.

The application explicitly distinguishes a successful local snapshot from a confirmed Drive upload.

### 5\. How to restore your writing

There are two different restoration procedures.

### Restore a local recovery point

If the writing is still in the same browser:

* Open Project Storage.

* Find the local recovery-point dropdown.

* Select the version you want.

* Select Restore Version.

* Review the confirmation dialog.

The application compares the incoming version with your current draft. If they differ, it offers to create a local recovery copy of the current version before replacing it.

### Restore a Google Drive backup

If you're moving writing between your phone and iPad:

* Download the backup from Google Drive.

* Open StoryWeaver on the destination device.

* Open Project Storage.

* Select Import JSON or Import Encrypted.

* Select your downloaded backup.

* Enter your passphrase if necessary.

* Review the version-conflict warning before confirming.

This is how you transfer your manuscript between devices.

Important: Do not assume that your phone and iPad are automatically sharing one project. They aren't.

### 6\. Additional useful features

### Filename customization

StoryWeaver lets you customize backup filenames.

Its filename template supports:

| Variable  | Meaning               |
| --------- | --------------------- |
| {{title}} | Story title           |
| {{date}}  | Current date          |
| {{time}}  | Current time          |
| {{nodes}} | Number of story nodes |
| {{words}} | Total word count      |

For example:

`storyweaver-{{title}}-{{date}}`

This makes it easier to distinguish different backup files.

### Direct disk synchronization

There is also a direct disk-sync control using the browser's File System Access API.

However, the application itself says that this feature requires desktop Chrome or Edge. It should not be relied upon with iPad Safari. On your devices, portable backups are the more practical option.

### Appearance and mobile controls

The application also includes:

* Daylight, Midnight, Sepia, and Terminal themes.

* Custom background and accent colors.

* Custom text color settings.

* Adjustable editor drawer height.

* Simulated landscape rotation for portrait-oriented displays.

* A full-screen editor option.

These are convenience features rather than writing-storage features.

### 7\. The recommended everyday writing routine

Use StoryWeaver in the following way:

At the beginning of a writing session

* Open StoryWeaver.

* Confirm that your manuscript is present.

* Check the save indicator.

While writing

* Organize your story into Scene nodes.

* Use the POV and Timeline Day fields.

* Write directly into the Markdown editor.

* Connect related scenes and clues.

* Allow automatic saving to work.

At the end of a writing session

* Select Save Backup Now.

* Create an encrypted backup.

* Save the file into Google Drive.

* Verify that the backup exists.

Periodically

* Test Backup Storage.

* Check your local recovery versions.

* Make sure you can locate your encrypted backup passphrase.

* Download and test a backup occasionally.

### 8\. Important limitations to understand

There are several things I would not want you to misunderstand:

| Feature                                | Actual capability                                                                        |
| -------------------------------------- | ---------------------------------------------------------------------------------------- |
| Automatic project saving               | Yes, into browser storage.                                                               |
| Automatic local recovery points        | Yes, while the app is open and the scheduler runs.                                       |
| Automatic Google Drive synchronization | No.                                                                                      |
| Automatic upload to Google Drive       | No.                                                                                      |
| Cross-device project synchronization   | Manual export and import.                                                                |
| Conflict protection                    | Warns before replacing a different draft and offers to preserve the current one locally. |
| Local version history                  | Yes, configurable retention.                                                             |
| Portable encrypted backups             | Yes.                                                                                     |
| Automatic cloud conflict merging       | No.                                                                                      |

There is also an important security detail: the HTML's Content Security Policy sets `connect-src 'none'`, meaning the app is not configured to make network connections. It is therefore not a Google Drive-connected application.

### 9\. ChatGPT’s overall assessment

“Good writing and story-planning tool

StoryWeaver has a useful combination of features. Its strongest characteristic is that it combines a visual story-planning system with a Markdown writing environment and a manuscript compiler.

I particularly like the separation of story elements into nodes. It means you can work on a character, scene, clue, or world-building detail independently, then assemble the actual manuscript when you're ready.

For someone writing a longer novel, this can be more manageable than keeping everything in one enormous document.”

The most important operational rule is this:

Treat browser storage as your active workspace, local recovery points as your short-term safety net, and encrypted Google Drive backups as your independent protection against losing your writing.

One last recommendation: before putting a substantial manuscript into this version, perform a complete test. Create a small test project, write a few paragraphs, export an encrypted backup, and restore it on the other device. That will establish that your entire backup-and-transfer routine works before you depend on it for valuable writing.
