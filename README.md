# StoryWeaver-3.6.1 Code starts at line 498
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

## Important
Confirmed working on Android 10+ and should work on Android 8 or 9. It is unlikely to work well without heavy modification on Android 7 and older.

### 9\. ChatGPT’s overall assessment

“Good writing and story-planning tool

StoryWeaver has a useful combination of features. Its strongest characteristic is that it combines a visual story-planning system with a Markdown writing environment and a manuscript compiler.

I particularly like the separation of story elements into nodes. It means you can work on a character, scene, clue, or world-building detail independently, then assemble the actual manuscript when you're ready.

For someone writing a longer novel, this can be more manageable than keeping everything in one enormous document.”

The most important operational rule is this:

Treat browser storage as your active workspace, local recovery points as your short-term safety net, and encrypted Google Drive backups as your independent protection against losing your writing.

One last recommendation: before putting a substantial manuscript into this version, perform a complete test. Create a small test project, write a few paragraphs, export an encrypted backup, and restore it on the other device. That will establish that your entire backup-and-transfer routine works before you depend on it for valuable writing.

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'sha256-B7c8zQ5Od/b6noW+NfGu8fqs43LSYumh/nW4vGCHvgY='; style-src 'unsafe-inline'; font-src data:; img-src data: blob:; connect-src 'none'; base-uri 'none'; form-action 'none'; object-src 'none'; frame-src 'none'" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, interactive-widget=resizes-content" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="StoryWeaver" />
  <meta name="mobile-web-app-capable" content="yes" />
  <title>StoryWeaver v3.6.1 — Hybrid Node-Graph & Markdown Story Studio</title>
  <meta name="referrer" content="no-referrer" />
  <style id="embedded-fonts">
@font-face{font-family:'Inter';font-style:normal;font-weight:400;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Inter';font-style:normal;font-weight:500;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Inter';font-style:normal;font-weight:600;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Inter';font-style:normal;font-weight:700;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Crimson Text';font-style:normal;font-weight:400;font-display:swap;size-adjust:108%;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Crimson Text';font-style:italic;font-weight:400;font-display:swap;size-adjust:108%;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Crimson Text';font-style:normal;font-weight:600;font-display:swap;size-adjust:108%;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Crimson Text';font-style:normal;font-weight:700;font-display:swap;size-adjust:108%;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Liberation Mono';font-style:normal;font-weight:400;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
@font-face{font-family:'Liberation Mono';font-style:normal;font-weight:700;font-display:swap;src:url(data:font/woff;base64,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) format('woff');}
</style>
  <style id="tailwind-local">
/*! tailwindcss v4.3.3 | MIT License | https://tailwindcss.com */
@layer properties;
@layer theme, base, components, utilities;
@layer theme {
  :root, :host {
    --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', 'Noto Sans', Arial,
    sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
    --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New',
    monospace;
    --color-red-500: oklch(63.7% 0.237 25.331);
    --color-amber-400: oklch(82.8% 0.189 84.429);
    --color-amber-500: oklch(76.9% 0.188 70.08);
    --color-emerald-500: oklch(69.6% 0.17 162.48);
    --color-sky-400: oklch(74.6% 0.16 232.661);
    --color-sky-500: oklch(68.5% 0.169 237.323);
    --color-black: #000;
    --color-white: #fff;
    --spacing: 0.25rem;
    --container-xs: 20rem;
    --container-sm: 24rem;
    --container-md: 28rem;
    --container-lg: 32rem;
    --container-xl: 36rem;
    --container-5xl: 64rem;
    --text-xs: 0.75rem;
    --text-xs--line-height: calc(1 / 0.75);
    --text-sm: 0.875rem;
    --text-sm--line-height: calc(1.25 / 0.875);
    --text-base: 1rem;
    --text-base--line-height: calc(1.5 / 1);
    --text-lg: 1.125rem;
    --text-lg--line-height: calc(1.75 / 1.125);
    --font-weight-medium: 500;
    --font-weight-semibold: 600;
    --font-weight-bold: 700;
    --tracking-tight: -0.025em;
    --tracking-wider: 0.05em;
    --leading-snug: 1.375;
    --leading-relaxed: 1.625;
    --radius-md: 0.375rem;
    --radius-lg: 0.5rem;
    --radius-xl: 0.75rem;
    --radius-2xl: 1rem;
    --animate-pulse: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
    --default-transition-duration: 150ms;
    --default-transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
    --default-font-family: var(--font-sans);
    --default-mono-font-family: var(--font-mono);
  }
}
@layer base {
  *, ::after, ::before, ::backdrop, ::file-selector-button {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    border: 0 solid;
  }
  html, :host {
    line-height: 1.5;
    -webkit-text-size-adjust: 100%;
    tab-size: 4;
    font-family: var(--default-font-family, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', 'Noto Sans', Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji');
    font-feature-settings: var(--default-font-feature-settings, normal);
    font-variation-settings: var(--default-font-variation-settings, normal);
    -webkit-tap-highlight-color: transparent;
  }
  hr {
    height: 0;
    color: inherit;
    border-top-width: 1px;
  }
  abbr:where([title]) {
    -webkit-text-decoration: underline dotted;
    text-decoration: underline dotted;
  }
  h1, h2, h3, h4, h5, h6 {
    font-size: inherit;
    font-weight: inherit;
  }
  a {
    color: inherit;
    -webkit-text-decoration: inherit;
    text-decoration: inherit;
  }
  b, strong {
    font-weight: bolder;
  }
  code, kbd, samp, pre {
    font-family: var(--default-mono-font-family, ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', 'Courier New', monospace);
    font-feature-settings: var(--default-mono-font-feature-settings, normal);
    font-variation-settings: var(--default-mono-font-variation-settings, normal);
    font-size: 1em;
  }
  small {
    font-size: 80%;
  }
  sub, sup {
    font-size: 75%;
    line-height: 0;
    position: relative;
    vertical-align: baseline;
  }
  sub {
    bottom: -0.25em;
  }
  sup {
    top: -0.5em;
  }
  table {
    text-indent: 0;
    border-color: inherit;
    border-collapse: collapse;
  }
  :-moz-focusring:where(:not(iframe)) {
    outline: auto;
  }
  progress {
    vertical-align: baseline;
  }
  summary {
    display: list-item;
  }
  ol, ul, menu {
    list-style: none;
  }
  img, svg, video, canvas, audio, iframe, embed, object {
    display: block;
    vertical-align: middle;
  }
  img, video {
    max-width: 100%;
    height: auto;
  }
  button, input, select, optgroup, textarea, ::file-selector-button {
    font: inherit;
    font-feature-settings: inherit;
    font-variation-settings: inherit;
    letter-spacing: inherit;
    color: inherit;
    border-radius: 0;
    background-color: transparent;
    opacity: 1;
  }
  :where(select:is([multiple], [size])) optgroup {
    font-weight: bolder;
  }
  :where(select:is([multiple], [size])) optgroup option {
    padding-inline-start: 20px;
  }
  ::file-selector-button {
    margin-inline-end: 4px;
  }
  ::placeholder {
    opacity: 1;
  }
  @supports (not (-webkit-appearance: -apple-pay-button))  or (contain-intrinsic-size: 1px) {
    ::placeholder {
      color: currentcolor;
      @supports (color: color-mix(in lab, red, red)) {
        color: color-mix(in oklab, currentcolor 50%, transparent);
      }
    }
  }
  textarea {
    resize: vertical;
  }
  ::-webkit-search-decoration {
    -webkit-appearance: none;
  }
  ::-webkit-date-and-time-value {
    min-height: 1lh;
    text-align: inherit;
  }
  ::-webkit-datetime-edit {
    display: inline-flex;
  }
  ::-webkit-datetime-edit-fields-wrapper {
    padding: 0;
  }
  ::-webkit-datetime-edit, ::-webkit-datetime-edit-year-field, ::-webkit-datetime-edit-month-field, ::-webkit-datetime-edit-day-field, ::-webkit-datetime-edit-hour-field, ::-webkit-datetime-edit-minute-field, ::-webkit-datetime-edit-second-field, ::-webkit-datetime-edit-millisecond-field, ::-webkit-datetime-edit-meridiem-field {
    padding-block: 0;
  }
  ::-webkit-calendar-picker-indicator {
    line-height: 1;
  }
  :-moz-ui-invalid {
    box-shadow: none;
  }
  button, input:where([type='button'], [type='reset'], [type='submit']), ::file-selector-button {
    appearance: button;
  }
  ::-webkit-inner-spin-button, ::-webkit-outer-spin-button {
    height: auto;
  }
  [hidden]:where(:not([hidden='until-found'])) {
    display: none !important;
  }
}
@layer utilities {
  .pointer-events-auto {
    pointer-events: auto;
  }
  .pointer-events-none {
    pointer-events: none;
  }
  .absolute {
    position: absolute;
  }
  .fixed {
    position: fixed;
  }
  .relative {
    position: relative;
  }
  .inset-0 {
    inset: 0px;
  }
  .top-0 {
    top: 0px;
  }
  .top-1\/2 {
    top: calc(1 / 2 * 100%);
  }
  .top-2\.5 {
    top: calc(var(--spacing) * 2.5);
  }
  .-right-\[8px\] {
    right: calc(8px * -1);
  }
  .right-2\.5 {
    right: calc(var(--spacing) * 2.5);
  }
  .bottom-2\.5 {
    bottom: calc(var(--spacing) * 2.5);
  }
  .bottom-16 {
    bottom: calc(var(--spacing) * 16);
  }
  .-left-\[8px\] {
    left: calc(8px * -1);
  }
  .left-0 {
    left: 0px;
  }
  .left-1\/2 {
    left: calc(1 / 2 * 100%);
  }
  .left-2\.5 {
    left: calc(var(--spacing) * 2.5);
  }
  .z-30 {
    z-index: 30;
  }
  .z-40 {
    z-index: 40;
  }
  .z-50 {
    z-index: 50;
  }
  .container {
    width: 100%;
    @media (width >= 40rem) {
      max-width: 40rem;
    }
    @media (width >= 48rem) {
      max-width: 48rem;
    }
    @media (width >= 64rem) {
      max-width: 64rem;
    }
    @media (width >= 80rem) {
      max-width: 80rem;
    }
    @media (width >= 96rem) {
      max-width: 96rem;
    }
  }
  .mx-1\.5 {
    margin-inline: calc(var(--spacing) * 1.5);
  }
  .mt-0\.5 {
    margin-top: calc(var(--spacing) * 0.5);
  }
  .mr-1 {
    margin-right: var(--spacing);
  }
  .mb-0\.5 {
    margin-bottom: calc(var(--spacing) * 0.5);
  }
  .mb-1 {
    margin-bottom: var(--spacing);
  }
  .mb-1\.5 {
    margin-bottom: calc(var(--spacing) * 1.5);
  }
  .mb-2 {
    margin-bottom: calc(var(--spacing) * 2);
  }
  .mb-2\.5 {
    margin-bottom: calc(var(--spacing) * 2.5);
  }
  .mb-3 {
    margin-bottom: calc(var(--spacing) * 3);
  }
  .ml-1 {
    margin-left: var(--spacing);
  }
  .ml-2 {
    margin-left: calc(var(--spacing) * 2);
  }
  .ml-auto {
    margin-left: auto;
  }
  .line-clamp-2 {
    overflow: hidden;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 2;
  }
  .block {
    display: block;
  }
  .flex {
    display: flex;
  }
  .grid {
    display: grid;
  }
  .hidden {
    display: none;
  }
  .inline-block {
    display: inline-block;
  }
  .inline-flex {
    display: inline-flex;
  }
  .h-0\.5 {
    height: calc(var(--spacing) * 0.5);
  }
  .h-1 {
    height: var(--spacing);
  }
  .h-1\.5 {
    height: calc(var(--spacing) * 1.5);
  }
  .h-2 {
    height: calc(var(--spacing) * 2);
  }
  .h-3\.5 {
    height: calc(var(--spacing) * 3.5);
  }
  .h-4 {
    height: calc(var(--spacing) * 4);
  }
  .h-5 {
    height: calc(var(--spacing) * 5);
  }
  .h-6 {
    height: calc(var(--spacing) * 6);
  }
  .h-7 {
    height: calc(var(--spacing) * 7);
  }
  .h-8 {
    height: calc(var(--spacing) * 8);
  }
  .h-11 {
    height: calc(var(--spacing) * 11);
  }
  .h-full {
    height: 100%;
  }
  .max-h-56 {
    max-height: calc(var(--spacing) * 56);
  }
  .max-h-\[34vh\] {
    max-height: 34vh;
  }
  .max-h-\[82vh\] {
    max-height: 82vh;
  }
  .max-h-\[90vh\] {
    max-height: 90vh;
  }
  .max-h-\[92vh\] {
    max-height: 92vh;
  }
  .min-h-0 {
    min-height: 0px;
  }
  .min-h-\[28px\] {
    min-height: 28px;
  }
  .min-h-\[50px\] {
    min-height: 50px;
  }
  .min-h-\[180px\] {
    min-height: 180px;
  }
  .min-h-\[210px\] {
    min-height: 210px;
  }
  .w-0\.5 {
    width: calc(var(--spacing) * 0.5);
  }
  .w-1\.5 {
    width: calc(var(--spacing) * 1.5);
  }
  .w-2 {
    width: calc(var(--spacing) * 2);
  }
  .w-3\.5 {
    width: calc(var(--spacing) * 3.5);
  }
  .w-4 {
    width: calc(var(--spacing) * 4);
  }
  .w-5 {
    width: calc(var(--spacing) * 5);
  }
  .w-6 {
    width: calc(var(--spacing) * 6);
  }
  .w-7 {
    width: calc(var(--spacing) * 7);
  }
  .w-10 {
    width: calc(var(--spacing) * 10);
  }
  .w-11 {
    width: calc(var(--spacing) * 11);
  }
  .w-20 {
    width: calc(var(--spacing) * 20);
  }
  .w-full {
    width: 100%;
  }
  .max-w-5xl {
    max-width: var(--container-5xl);
  }
  .max-w-\[90vw\] {
    max-width: 90vw;
  }
  .max-w-\[92px\] {
    max-width: 92px;
  }
  .max-w-\[108px\] {
    max-width: 108px;
  }
  .max-w-\[126px\] {
    max-width: 126px;
  }
  .max-w-\[130px\] {
    max-width: 130px;
  }
  .max-w-\[165px\] {
    max-width: 165px;
  }
  .max-w-lg {
    max-width: var(--container-lg);
  }
  .max-w-md {
    max-width: var(--container-md);
  }
  .max-w-sm {
    max-width: var(--container-sm);
  }
  .max-w-xl {
    max-width: var(--container-xl);
  }
  .max-w-xs {
    max-width: var(--container-xs);
  }
  .min-w-0 {
    min-width: 0px;
  }
  .flex-1 {
    flex: 1;
  }
  .shrink-0 {
    flex-shrink: 0;
  }
  .origin-top-left {
    transform-origin: 0 0;
  }
  .-translate-x-1\/2 {
    --tw-translate-x: calc(calc(1 / 2 * 100%) * -1);
    translate: var(--tw-translate-x) var(--tw-translate-y);
  }
  .-translate-y-1\/2 {
    --tw-translate-y: calc(calc(1 / 2 * 100%) * -1);
    translate: var(--tw-translate-x) var(--tw-translate-y);
  }
  .transform {
    transform: var(--tw-rotate-x,) var(--tw-rotate-y,) var(--tw-rotate-z,) var(--tw-skew-x,) var(--tw-skew-y,);
  }
  .animate-pulse {
    animation: var(--animate-pulse);
  }
  .cursor-grab {
    cursor: grab;
  }
  .cursor-pointer {
    cursor: pointer;
  }
  .resize {
    resize: both;
  }
  .resize-none {
    resize: none;
  }
  .grid-cols-1 {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }
  .grid-cols-2 {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .flex-col {
    flex-direction: column;
  }
  .flex-wrap {
    flex-wrap: wrap;
  }
  .items-center {
    align-items: center;
  }
  .items-start {
    align-items: flex-start;
  }
  .justify-between {
    justify-content: space-between;
  }
  .justify-center {
    justify-content: center;
  }
  .justify-end {
    justify-content: flex-end;
  }
  .gap-0\.5 {
    gap: calc(var(--spacing) * 0.5);
  }
  .gap-1 {
    gap: var(--spacing);
  }
  .gap-1\.5 {
    gap: calc(var(--spacing) * 1.5);
  }
  .gap-2 {
    gap: calc(var(--spacing) * 2);
  }
  .gap-3 {
    gap: calc(var(--spacing) * 3);
  }
  .gap-3\.5 {
    gap: calc(var(--spacing) * 3.5);
  }
  :where(.space-y-1 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(var(--spacing) * var(--tw-space-y-reverse));
    margin-block-end: calc(var(--spacing) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-1\.5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 1.5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 1.5) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-2 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 2) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 2) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-2\.5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 2.5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 2.5) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-3 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 3) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 3) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-3\.5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 3.5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 3.5) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-4 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 4) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 4) * calc(1 - var(--tw-space-y-reverse)));
  }
  :where(.space-y-5 > :not(:last-child)) {
    --tw-space-y-reverse: 0;
    margin-block-start: calc(calc(var(--spacing) * 5) * var(--tw-space-y-reverse));
    margin-block-end: calc(calc(var(--spacing) * 5) * calc(1 - var(--tw-space-y-reverse)));
  }
  .truncate {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .overflow-hidden {
    overflow: hidden;
  }
  .overflow-visible {
    overflow: visible;
  }
  .overflow-y-auto {
    overflow-y: auto;
  }
  .rounded {
    border-radius: 0.25rem;
  }
  .rounded-2xl {
    border-radius: var(--radius-2xl);
  }
  .rounded-full {
    border-radius: calc(infinity * 1px);
  }
  .rounded-lg {
    border-radius: var(--radius-lg);
  }
  .rounded-md {
    border-radius: var(--radius-md);
  }
  .rounded-xl {
    border-radius: var(--radius-xl);
  }
  .border {
    border-style: var(--tw-border-style);
    border-width: 1px;
  }
  .border-0 {
    border-style: var(--tw-border-style);
    border-width: 0px;
  }
  .border-b {
    border-bottom-style: var(--tw-border-style);
    border-bottom-width: 1px;
  }
  .border-b-2 {
    border-bottom-style: var(--tw-border-style);
    border-bottom-width: 2px;
  }
  .border-dashed {
    --tw-border-style: dashed;
    border-style: dashed;
  }
  .border-dotted {
    --tw-border-style: dotted;
    border-style: dotted;
  }
  .border-transparent {
    border-color: transparent;
  }
  .border-white\/40 {
    border-color: color-mix(in srgb, #fff 40%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      border-color: color-mix(in oklab, var(--color-white) 40%, transparent);
    }
  }
  .bg-amber-500 {
    background-color: var(--color-amber-500);
  }
  .bg-amber-500\/15 {
    background-color: color-mix(in srgb, oklch(76.9% 0.188 70.08) 15%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-500) 15%, transparent);
    }
  }
  .bg-amber-500\/20 {
    background-color: color-mix(in srgb, oklch(76.9% 0.188 70.08) 20%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-amber-500) 20%, transparent);
    }
  }
  .bg-black\/50 {
    background-color: color-mix(in srgb, #000 50%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-black) 50%, transparent);
    }
  }
  .bg-black\/55 {
    background-color: color-mix(in srgb, #000 55%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-black) 55%, transparent);
    }
  }
  .bg-black\/60 {
    background-color: color-mix(in srgb, #000 60%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-black) 60%, transparent);
    }
  }
  .bg-emerald-500 {
    background-color: var(--color-emerald-500);
  }
  .bg-emerald-500\/15 {
    background-color: color-mix(in srgb, oklch(69.6% 0.17 162.48) 15%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-emerald-500) 15%, transparent);
    }
  }
  .bg-red-500\/15 {
    background-color: color-mix(in srgb, oklch(63.7% 0.237 25.331) 15%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-red-500) 15%, transparent);
    }
  }
  .bg-sky-500\/15 {
    background-color: color-mix(in srgb, oklch(68.5% 0.169 237.323) 15%, transparent);
    @supports (color: color-mix(in lab, red, red)) {
      background-color: color-mix(in oklab, var(--color-sky-500) 15%, transparent);
    }
  }
  .bg-transparent {
    background-color: transparent;
  }
  .p-0\.5 {
    padding: calc(var(--spacing) * 0.5);
  }
  .p-1 {
    padding: var(--spacing);
  }
  .p-1\.5 {
    padding: calc(var(--spacing) * 1.5);
  }
  .p-2 {
    padding: calc(var(--spacing) * 2);
  }
  .p-2\.5 {
    padding: calc(var(--spacing) * 2.5);
  }
  .p-3 {
    padding: calc(var(--spacing) * 3);
  }
  .p-3\.5 {
    padding: calc(var(--spacing) * 3.5);
  }
  .p-4 {
    padding: calc(var(--spacing) * 4);
  }
  .p-5 {
    padding: calc(var(--spacing) * 5);
  }
  .p-6 {
    padding: calc(var(--spacing) * 6);
  }
  .px-0\.5 {
    padding-inline: calc(var(--spacing) * 0.5);
  }
  .px-1\.5 {
    padding-inline: calc(var(--spacing) * 1.5);
  }
  .px-2 {
    padding-inline: calc(var(--spacing) * 2);
  }
  .px-2\.5 {
    padding-inline: calc(var(--spacing) * 2.5);
  }
  .px-3 {
    padding-inline: calc(var(--spacing) * 3);
  }
  .px-3\.5 {
    padding-inline: calc(var(--spacing) * 3.5);
  }
  .px-4 {
    padding-inline: calc(var(--spacing) * 4);
  }
  .py-0\.5 {
    padding-block: calc(var(--spacing) * 0.5);
  }
  .py-1 {
    padding-block: var(--spacing);
  }
  .py-1\.5 {
    padding-block: calc(var(--spacing) * 1.5);
  }
  .py-2 {
    padding-block: calc(var(--spacing) * 2);
  }
  .py-2\.5 {
    padding-block: calc(var(--spacing) * 2.5);
  }
  .pt-0\.5 {
    padding-top: calc(var(--spacing) * 0.5);
  }
  .pt-1 {
    padding-top: var(--spacing);
  }
  .pt-1\.5 {
    padding-top: calc(var(--spacing) * 1.5);
  }
  .pt-2 {
    padding-top: calc(var(--spacing) * 2);
  }
  .pb-0\.5 {
    padding-bottom: calc(var(--spacing) * 0.5);
  }
  .text-center {
    text-align: center;
  }
  .text-left {
    text-align: left;
  }
  .text-base {
    font-size: var(--text-base);
    line-height: var(--tw-leading, var(--text-base--line-height));
  }
  .text-sm {
    font-size: var(--text-sm);
    line-height: var(--tw-leading, var(--text-sm--line-height));
  }
  .text-xs {
    font-size: var(--text-xs);
    line-height: var(--tw-leading, var(--text-xs--line-height));
  }
  .text-\[10px\] {
    font-size: 10px;
  }
  .text-\[11px\] {
    font-size: 11px;
  }
  .leading-relaxed {
    --tw-leading: var(--leading-relaxed);
    line-height: var(--leading-relaxed);
  }
  .leading-snug {
    --tw-leading: var(--leading-snug);
    line-height: var(--leading-snug);
  }
  .font-bold {
    --tw-font-weight: var(--font-weight-bold);
    font-weight: var(--font-weight-bold);
  }
  .font-medium {
    --tw-font-weight: var(--font-weight-medium);
    font-weight: var(--font-weight-medium);
  }
  .font-semibold {
    --tw-font-weight: var(--font-weight-semibold);
    font-weight: var(--font-weight-semibold);
  }
  .tracking-tight {
    --tw-tracking: var(--tracking-tight);
    letter-spacing: var(--tracking-tight);
  }
  .tracking-wider {
    --tw-tracking: var(--tracking-wider);
    letter-spacing: var(--tracking-wider);
  }
  .text-amber-400 {
    color: var(--color-amber-400);
  }
  .text-amber-500 {
    color: var(--color-amber-500);
  }
  .text-emerald-500 {
    color: var(--color-emerald-500);
  }
  .text-red-500 {
    color: var(--color-red-500);
  }
  .text-sky-400 {
    color: var(--color-sky-400);
  }
  .text-white {
    color: var(--color-white);
  }
  .uppercase {
    text-transform: uppercase;
  }
  .italic {
    font-style: italic;
  }
  .opacity-50 {
    opacity: 50%;
  }
  .opacity-60 {
    opacity: 60%;
  }
  .opacity-70 {
    opacity: 70%;
  }
  .opacity-90 {
    opacity: 90%;
  }
  .shadow-2xl {
    --tw-shadow: 0 25px 50px -12px var(--tw-shadow-color, rgb(0 0 0 / 0.25));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-lg {
    --tw-shadow: 0 10px 15px -3px var(--tw-shadow-color, rgb(0 0 0 / 0.1)), 0 4px 6px -4px var(--tw-shadow-color, rgb(0 0 0 / 0.1));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-md {
    --tw-shadow: 0 4px 6px -1px var(--tw-shadow-color, rgb(0 0 0 / 0.1)), 0 2px 4px -2px var(--tw-shadow-color, rgb(0 0 0 / 0.1));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .shadow-sm {
    --tw-shadow: 0 1px 2px 0 var(--tw-shadow-color, rgb(0 0 0 / 0.05));
    box-shadow: var(--tw-inset-shadow), var(--tw-inset-ring-shadow), var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow);
  }
  .grayscale {
    --tw-grayscale: grayscale(100%);
    filter: var(--tw-blur,) var(--tw-brightness,) var(--tw-contrast,) var(--tw-grayscale,) var(--tw-hue-rotate,) var(--tw-invert,) var(--tw-saturate,) var(--tw-sepia,) var(--tw-drop-shadow,);
  }
  .sepia {
    --tw-sepia: sepia(100%);
    filter: var(--tw-blur,) var(--tw-brightness,) var(--tw-contrast,) var(--tw-grayscale,) var(--tw-hue-rotate,) var(--tw-invert,) var(--tw-saturate,) var(--tw-sepia,) var(--tw-drop-shadow,);
  }
  .backdrop-blur-\[1px\] {
    --tw-backdrop-blur: blur(1px);
    -webkit-backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
    backdrop-filter: var(--tw-backdrop-blur,) var(--tw-backdrop-brightness,) var(--tw-backdrop-contrast,) var(--tw-backdrop-grayscale,) var(--tw-backdrop-hue-rotate,) var(--tw-backdrop-invert,) var(--tw-backdrop-opacity,) var(--tw-backdrop-saturate,) var(--tw-backdrop-sepia,);
  }
  .transition {
    transition-property: color, background-color, border-color, outline-color, text-decoration-color, fill, stroke, --tw-gradient-from, --tw-gradient-via, --tw-gradient-to, opacity, box-shadow, transform, translate, scale, rotate, filter, -webkit-backdrop-filter, backdrop-filter, display, content-visibility, overlay, pointer-events;
    transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
    transition-duration: var(--tw-duration, var(--default-transition-duration));
  }
  .transition-opacity {
    transition-property: opacity;
    transition-timing-function: var(--tw-ease, var(--default-transition-timing-function));
    transition-duration: var(--tw-duration, var(--default-transition-duration));
  }
  .select-none {
    -webkit-user-select: none;
    user-select: none;
  }
  @media (hover: hover) {
    .hover\:bg-black\/5:hover {
      background-color: color-mix(in srgb, #000 5%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .hover\:bg-black\/5:hover {
        background-color: color-mix(in oklab, var(--color-black) 5%, transparent);
      }
    }
    .hover\:bg-red-500\/10:hover {
      background-color: color-mix(in srgb, oklch(63.7% 0.237 25.331) 10%, transparent);
    }
    @supports (color: color-mix(in lab, red, red)) {
      .hover\:bg-red-500\/10:hover {
        background-color: color-mix(in oklab, var(--color-red-500) 10%, transparent);
      }
    }
    .hover\:underline:hover {
      text-decoration-line: underline;
    }
    .hover\:opacity-80:hover {
      opacity: 80%;
    }
    .hover\:opacity-90:hover {
      opacity: 90%;
    }
    .hover\:opacity-95:hover {
      opacity: 95%;
    }
    .hover\:opacity-100:hover {
      opacity: 100%;
    }
  }
  .focus\:border-current:focus {
    border-color: currentcolor;
  }
  .focus\:underline:focus {
    text-decoration-line: underline;
  }
  .focus\:outline-none:focus {
    --tw-outline-style: none;
    outline-style: none;
  }
  .disabled\:opacity-30:disabled {
    opacity: 30%;
  }
  @media (width >= 40rem) {
    .sm\:flex {
      display: flex;
    }
    .sm\:inline {
      display: inline;
    }
    .sm\:inline-block {
      display: inline-block;
    }
    .sm\:h-8 {
      height: calc(var(--spacing) * 8);
    }
    .sm\:w-8 {
      width: calc(var(--spacing) * 8);
    }
    .sm\:w-36 {
      width: calc(var(--spacing) * 36);
    }
    .sm\:max-w-\[230px\] {
      max-width: 230px;
    }
    .sm\:max-w-none {
      max-width: none;
    }
    .sm\:grid-cols-2 {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }
    .sm\:grid-cols-4 {
      grid-template-columns: repeat(4, minmax(0, 1fr));
    }
    .sm\:gap-1 {
      gap: var(--spacing);
    }
    .sm\:gap-1\.5 {
      gap: calc(var(--spacing) * 1.5);
    }
    .sm\:gap-2 {
      gap: calc(var(--spacing) * 2);
    }
    .sm\:p-3\.5 {
      padding: calc(var(--spacing) * 3.5);
    }
    .sm\:p-4 {
      padding: calc(var(--spacing) * 4);
    }
    .sm\:p-6 {
      padding: calc(var(--spacing) * 6);
    }
    .sm\:px-2\.5 {
      padding-inline: calc(var(--spacing) * 2.5);
    }
    .sm\:px-3 {
      padding-inline: calc(var(--spacing) * 3);
    }
    .sm\:px-4 {
      padding-inline: calc(var(--spacing) * 4);
    }
    .sm\:text-base {
      font-size: var(--text-base);
      line-height: var(--tw-leading, var(--text-base--line-height));
    }
    .sm\:text-lg {
      font-size: var(--text-lg);
      line-height: var(--tw-leading, var(--text-lg--line-height));
    }
    .sm\:text-\[11px\] {
      font-size: 11px;
    }
    .sm\:text-\[13px\] {
      font-size: 13px;
    }
  }
  @media (width >= 48rem) {
    .md\:flex {
      display: flex;
    }
    .md\:hidden {
      display: none;
    }
    .md\:inline-flex {
      display: inline-flex;
    }
    .md\:w-\[46\%\] {
      width: 46%;
    }
  }
  @media (width >= 64rem) {
    .lg\:col-span-5 {
      grid-column: span 5 / span 5;
    }
    .lg\:col-span-7 {
      grid-column: span 7 / span 7;
    }
    .lg\:flex {
      display: flex;
    }
    .lg\:inline {
      display: inline;
    }
    .lg\:max-h-none {
      max-height: none;
    }
    .lg\:w-\[44\%\] {
      width: 44%;
    }
    .lg\:grid-cols-12 {
      grid-template-columns: repeat(12, minmax(0, 1fr));
    }
  }
  @media (width >= 80rem) {
    .xl\:flex {
      display: flex;
    }
    .xl\:inline {
      display: inline;
    }
  }
  @media (prefers-color-scheme: dark) {
    @media (hover: hover) {
      .dark\:hover\:bg-white\/5:hover {
        background-color: color-mix(in srgb, #fff 5%, transparent);
      }
      @supports (color: color-mix(in lab, red, red)) {
        .dark\:hover\:bg-white\/5:hover {
          background-color: color-mix(in oklab, var(--color-white) 5%, transparent);
        }
      }
    }
  }
}
@layer base {
  *, ::after, ::before, ::backdrop, ::file-selector-button {
    border-color: #e5e7eb;
  }
  button:not(:disabled), [role="button"]:not(:disabled) {
    cursor: pointer;
  }
  input::placeholder, textarea::placeholder {
    color: #9ca3af;
  }
}
@property --tw-translate-x {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-translate-y {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-translate-z {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-rotate-x {
  syntax: "*";
  inherits: false;
}
@property --tw-rotate-y {
  syntax: "*";
  inherits: false;
}
@property --tw-rotate-z {
  syntax: "*";
  inherits: false;
}
@property --tw-skew-x {
  syntax: "*";
  inherits: false;
}
@property --tw-skew-y {
  syntax: "*";
  inherits: false;
}
@property --tw-space-y-reverse {
  syntax: "*";
  inherits: false;
  initial-value: 0;
}
@property --tw-border-style {
  syntax: "*";
  inherits: false;
  initial-value: solid;
}
@property --tw-leading {
  syntax: "*";
  inherits: false;
}
@property --tw-font-weight {
  syntax: "*";
  inherits: false;
}
@property --tw-tracking {
  syntax: "*";
  inherits: false;
}
@property --tw-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-inset-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-inset-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-inset-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-ring-color {
  syntax: "*";
  inherits: false;
}
@property --tw-ring-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-inset-ring-color {
  syntax: "*";
  inherits: false;
}
@property --tw-inset-ring-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-ring-inset {
  syntax: "*";
  inherits: false;
}
@property --tw-ring-offset-width {
  syntax: "<length>";
  inherits: false;
  initial-value: 0px;
}
@property --tw-ring-offset-color {
  syntax: "*";
  inherits: false;
  initial-value: #fff;
}
@property --tw-ring-offset-shadow {
  syntax: "*";
  inherits: false;
  initial-value: 0 0 #0000;
}
@property --tw-blur {
  syntax: "*";
  inherits: false;
}
@property --tw-brightness {
  syntax: "*";
  inherits: false;
}
@property --tw-contrast {
  syntax: "*";
  inherits: false;
}
@property --tw-grayscale {
  syntax: "*";
  inherits: false;
}
@property --tw-hue-rotate {
  syntax: "*";
  inherits: false;
}
@property --tw-invert {
  syntax: "*";
  inherits: false;
}
@property --tw-opacity {
  syntax: "*";
  inherits: false;
}
@property --tw-saturate {
  syntax: "*";
  inherits: false;
}
@property --tw-sepia {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow-color {
  syntax: "*";
  inherits: false;
}
@property --tw-drop-shadow-alpha {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 100%;
}
@property --tw-drop-shadow-size {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-blur {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-brightness {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-contrast {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-grayscale {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-hue-rotate {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-invert {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-opacity {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-saturate {
  syntax: "*";
  inherits: false;
}
@property --tw-backdrop-sepia {
  syntax: "*";
  inherits: false;
}
@keyframes pulse {
  50% {
    opacity: 0.5;
  }
}
@layer properties {
  @supports ((-webkit-hyphens: none) and (not (margin-trim: inline))) or ((-moz-orient: inline) and (not (color:rgb(from red r g b)))) {
    *, ::before, ::after, ::backdrop {
      --tw-translate-x: 0;
      --tw-translate-y: 0;
      --tw-translate-z: 0;
      --tw-rotate-x: initial;
      --tw-rotate-y: initial;
      --tw-rotate-z: initial;
      --tw-skew-x: initial;
      --tw-skew-y: initial;
      --tw-space-y-reverse: 0;
      --tw-border-style: solid;
      --tw-leading: initial;
      --tw-font-weight: initial;
      --tw-tracking: initial;
      --tw-shadow: 0 0 #0000;
      --tw-shadow-color: initial;
      --tw-shadow-alpha: 100%;
      --tw-inset-shadow: 0 0 #0000;
      --tw-inset-shadow-color: initial;
      --tw-inset-shadow-alpha: 100%;
      --tw-ring-color: initial;
      --tw-ring-shadow: 0 0 #0000;
      --tw-inset-ring-color: initial;
      --tw-inset-ring-shadow: 0 0 #0000;
      --tw-ring-inset: initial;
      --tw-ring-offset-width: 0px;
      --tw-ring-offset-color: #fff;
      --tw-ring-offset-shadow: 0 0 #0000;
      --tw-blur: initial;
      --tw-brightness: initial;
      --tw-contrast: initial;
      --tw-grayscale: initial;
      --tw-hue-rotate: initial;
      --tw-invert: initial;
      --tw-opacity: initial;
      --tw-saturate: initial;
      --tw-sepia: initial;
      --tw-drop-shadow: initial;
      --tw-drop-shadow-color: initial;
      --tw-drop-shadow-alpha: 100%;
      --tw-drop-shadow-size: initial;
      --tw-backdrop-blur: initial;
      --tw-backdrop-brightness: initial;
      --tw-backdrop-contrast: initial;
      --tw-backdrop-grayscale: initial;
      --tw-backdrop-hue-rotate: initial;
      --tw-backdrop-invert: initial;
      --tw-backdrop-opacity: initial;
      --tw-backdrop-saturate: initial;
      --tw-backdrop-sepia: initial;
    }
  }
}

</style>
  <style>
    :root {
      --bg-app: #F6F4EF;
      --bg-surface: #FDFBF7;
      --bg-elevated: #FFFFFF;
      --bg-muted: #ECE8DF;
      --border-subtle: #DCD6C8;
      --border-strong: #B8B09E;
      --text-primary: #1F1D1A;
      --text-secondary: #5C574E;
      --text-muted: #8A8377;
      --accent-primary: #2D5A4C;
      --accent-soft: rgba(45, 90, 76, 0.14);
      --grid-dot: #CFC8B8;
      --edge-leads: #2D5A4C;
      --edge-reveals: #0E7490;
      --edge-blocks: #B91C1C;
      --edge-parallel: #B45309;
      --shadow-card: 0 2px 8px rgba(0, 0, 0, 0.08), 0 1px 2px rgba(0, 0, 0, 0.05);
      --shadow-selected: 0 0 0 2px var(--accent-primary), 0 10px 24px rgba(0, 0, 0, 0.16);
      --safe-top: env(safe-area-inset-top, 0px);
      --safe-right: env(safe-area-inset-right, 0px);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
      --safe-left: env(safe-area-inset-left, 0px);
      --app-height: 100dvh;
      --app-width: 100vw;
      --portrait-drawer-h: 56%;
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      margin: 0;
      padding: 0;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-app);
      color: var(--text-primary);
      overflow: hidden;
      height: var(--app-height);
      width: var(--app-width);
      max-width: 100vw;
      user-select: none;
      overscroll-behavior: none;
    }

    .font-serif-prose { font-family: 'Crimson Text', Georgia, serif; }
    .font-mono-code { font-family: 'Liberation Mono', monospace; }

    #appShell {
      height: var(--app-height);
      width: var(--app-width);
      padding-top: var(--safe-top);
      padding-left: var(--safe-left);
      padding-right: var(--safe-right);
      background-color: var(--bg-app);
      position: relative;
    }

    /* Simulated 90-degree Landscape Mode for Portrait-Locked iOS WebView Wrappers */
    #appShell.rotated-landscape {
      position: fixed;
      top: 0;
      left: 0;
      width: var(--app-height);
      height: var(--app-width);
      transform: rotate(90deg) translateY(-100%);
      transform-origin: top left;
      padding-top: max(4px, var(--safe-left));
      padding-bottom: max(4px, var(--safe-right));
      padding-left: max(6px, var(--safe-top));
      padding-right: max(6px, var(--safe-bottom));
      z-index: 30;
    }

    /* Infinite Canvas Dot Grid */
    #canvas-viewport {
      background-color: var(--bg-app);
      background-image: radial-gradient(var(--grid-dot) 1.3px, transparent 1.3px);
      background-size: 24px 24px;
      cursor: grab;
      touch-action: none;
    }
    #canvas-viewport.panning { cursor: grabbing; }

    /* Node Cards */
    .story-node {
      position: absolute;
      width: 248px;
      background-color: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 11px;
      box-shadow: var(--shadow-card);
      transition: box-shadow 0.15s ease, opacity 0.2s ease, border-color 0.15s ease;
      cursor: grab;
      touch-action: none;
      z-index: 10;
    }
    .story-node:hover { border-color: var(--border-strong); z-index: 15; }
    .story-node.selected {
      box-shadow: var(--shadow-selected);
      border-color: var(--accent-primary);
      z-index: 20;
    }
    .story-node.dimmed { opacity: 0.24; filter: grayscale(0.4); }
    .story-node.connect-target-hover {
      box-shadow: 0 0 0 2.5px var(--edge-reveals), var(--shadow-card);
    }

    /* Port Handles */
    .port-handle {
      width: 16px;
      height: 16px;
      border-radius: 9999px;
      background-color: var(--bg-elevated);
      border: 2.5px solid var(--accent-primary);
      cursor: crosshair;
      touch-action: none;
      transition: transform 0.12s ease, background-color 0.12s ease;
      z-index: 25;
    }
    .port-handle::after {
      content: "";
      position: absolute;
      inset: -11px;
      border-radius: 9999px;
    }
    .port-handle:hover {
      transform: scale(1.25);
      background-color: var(--accent-primary);
    }

    /* SVG Edges */
    .edge-hit-area { fill: none; stroke: transparent; stroke-width: 18px; cursor: pointer; }
    .edge-path { fill: none; stroke-width: 2.25px; transition: stroke-width 0.15s ease, opacity 0.2s ease; pointer-events: none; }
    .edge-group:hover .edge-path { stroke-width: 3.5px; }
    .edge-group.dimmed { opacity: 0.18; }
    .edge-label-pill { cursor: pointer; transition: transform 0.12s ease; }

    /* Custom Sliders */
    input[type="range"].studio-slider {
      -webkit-appearance: none;
      appearance: none;
      height: 10px;
      border-radius: 9999px;
      outline: none;
      cursor: pointer;
      border: 1px solid var(--border-subtle);
    }
    input[type="range"].studio-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 18px;
      height: 18px;
      border-radius: 9999px;
      background: #FFFFFF;
      border: 2.5px solid var(--accent-primary);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.35);
      cursor: pointer;
    }
    input[type="range"].studio-slider::-moz-range-thumb {
      width: 18px;
      height: 18px;
      border-radius: 9999px;
      background: #FFFFFF;
      border: 2.5px solid var(--accent-primary);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.35);
      cursor: pointer;
    }
    .hue-gradient {
      background: linear-gradient(to right, #ff0000 0%, #ffff00 17%, #00ff00 33%, #00ffff 50%, #0000ff 67%, #ff00ff 83%, #ff0000 100%);
    }

    /* Scrollbars */
    ::-webkit-scrollbar { width: 7px; height: 7px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--border-strong); border-radius: 9999px; }

    /* Editor & Preview Split Container + Word Wrap Fixes */
    #editor-body-container {
      min-width: 0;
      max-width: 100%;
    }

    #markdown-textarea,
    #markdown-preview-pane {
      min-width: 0;
      max-width: 100%;
      overflow-wrap: anywhere;
      word-wrap: break-word;
      word-break: break-word;
    }

    #editor-body-container.split-active #markdown-textarea:not(.hidden),
    #editor-body-container.split-active #markdown-preview-pane:not(.hidden) {
      flex: 1 1 50%;
      width: 50%;
      max-width: 50%;
    }

    #editor-body-container:not(.split-active) #markdown-textarea:not(.hidden),
    #editor-body-container:not(.split-active) #markdown-preview-pane:not(.hidden) {
      flex: 1 1 100%;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
    }

    /* Markdown Preview Prose Styling */
    .md-preview {
      font-family: 'Crimson Text', Georgia, serif;
      font-size: 1.125rem;
      line-height: 1.75;
      color: var(--text-primary);
      overflow-x: hidden;
      overflow-wrap: anywhere;
      word-wrap: break-word;
      word-break: break-word;
      hyphens: auto;
      user-select: text;
      -webkit-user-select: text;
    }
    .md-preview h1 {
      font-family: 'Inter', sans-serif;
      font-size: 1.6rem;
      font-weight: 700;
      margin: 0.5rem 0 1rem;
      letter-spacing: -0.02em;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 0.4rem;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .md-preview h2 {
      font-family: 'Inter', sans-serif;
      font-size: 1.28rem;
      font-weight: 600;
      margin: 1.2rem 0 0.6rem;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .md-preview h3 {
      font-family: 'Inter', sans-serif;
      font-size: 1.08rem;
      font-weight: 600;
      margin: 1rem 0 0.5rem;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .md-preview p {
      margin: 0 0 1rem;
      max-width: 100%;
      overflow-wrap: anywhere;
      word-wrap: break-word;
      word-break: break-word;
    }
    .md-preview blockquote {
      border-left: 3px solid var(--accent-primary);
      padding-left: 1rem;
      margin: 1rem 0;
      color: var(--text-secondary);
      font-style: italic;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .md-preview ul {
      margin: 0.5rem 0 1rem 1.4rem;
      list-style-type: disc;
      max-width: 100%;
    }
    .md-preview li {
      margin-bottom: 0.35rem;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .md-preview hr { border: none; text-align: center; margin: 1.75rem 0; }
    .md-preview hr::after { content: "* * *"; letter-spacing: 0.6em; color: var(--text-muted); font-size: 0.95rem; }
    .md-preview code {
      font-family: 'Liberation Mono', monospace;
      font-size: 0.85em;
      background-color: var(--bg-muted);
      padding: 0.15rem 0.35rem;
      border-radius: 4px;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .wiki-link-chip {
      display: inline-flex;
      align-items: center;
      gap: 3px;
      font-family: 'Inter', sans-serif;
      font-size: 0.82rem;
      font-weight: 500;
      padding: 1px 7px;
      border-radius: 5px;
      background-color: var(--accent-soft);
      color: var(--accent-primary);
      border: 1px solid var(--border-subtle);
      cursor: pointer;
      max-width: 100%;
      overflow-wrap: anywhere;
      word-break: break-word;
    }
    .wiki-link-missing {
      background-color: rgba(185, 28, 28, 0.14);
      color: #EF4444;
      border-color: rgba(239, 68, 68, 0.35);
    }

    #markdown-textarea { user-select: text; -webkit-user-select: text; }

    /* Compile Sequence Items */
    .compile-seq-item {
      transition: transform 0.12s ease, border-color 0.12s ease, opacity 0.12s ease;
    }
    .compile-seq-item.dragging-seq {
      opacity: 0.5;
      border-color: var(--accent-primary) !important;
    }
    .compile-seq-item.drag-over-seq {
      border-top: 2.5px solid var(--accent-primary) !important;
    }

    /* Desktop / Landscape Vertical Split Resizer */
    #desktopResizer {
      width: 8px;
      cursor: col-resize;
      background-color: var(--border-subtle);
      transition: background-color 0.15s ease;
      touch-action: none;
      z-index: 30;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    #desktopResizer:hover, #desktopResizer.resizing { background-color: var(--accent-primary); }

    /* Portrait Horizontal Top-Edge Drawer Resizer */
    #portraitResizer {
      height: 26px;
      cursor: row-resize;
      touch-action: none;
      background-color: var(--bg-muted);
      border-bottom: 1px solid var(--border-subtle);
      transition: background-color 0.15s ease;
    }
    #portraitResizer.resizing {
      background-color: var(--accent-soft);
    }

    /* Portrait / Narrow Viewport Layout (< 768px when NOT simulated-rotated) */
    @media (max-width: 767px) {
      #appShell:not(.rotated-landscape) .story-node { width: 214px; }
      #appShell:not(.rotated-landscape) #desktopResizer { display: none !important; }
      #appShell:not(.rotated-landscape) #editor-drawer {
        position: absolute;
        left: 0;
        right: 0;
        bottom: 0;
        width: 100% !important;
        height: var(--portrait-drawer-h);
        min-height: 140px;
        max-height: 88%;
        border-left: none !important;
        border-top: 2px solid var(--accent-primary);
        border-top-left-radius: 16px;
        border-top-right-radius: 16px;
        box-shadow: 0 -10px 28px rgba(0, 0, 0, 0.22);
        z-index: 35;
      }
      #appShell:not(.rotated-landscape) #editor-drawer.resizing-active {
        transition: none !important;
      }
    }

    /* Simulated 90° Landscape Mode Overrides on Narrow Screens */
    #appShell.rotated-landscape #portraitResizer { display: none !important; }
    #appShell.rotated-landscape #desktopResizer { display: flex !important; }
    #appShell.rotated-landscape #btn-mobile-open-editor { display: none !important; }
    #appShell.rotated-landscape #editor-drawer {
      position: relative !important;
      width: 48%;
      height: 100% !important;
      max-height: 100% !important;
      border-top: none !important;
      border-left: 1px solid var(--border-subtle) !important;
      border-radius: 0 !important;
      box-shadow: none !important;
    }
    #appShell.rotated-landscape .story-node { width: 218px; }

    @media (min-width: 768px) {
      #portraitResizer { display: none !important; }
      #editor-drawer { width: 46%; }
    }

    @media (min-width: 1440px) {
      .story-node { width: 268px; }
      #editor-drawer { max-width: none; }
      .md-preview { font-size: 1.2rem; }
    }
      /* v3.6.1: utilities used by the Backup panel that the offline Tailwind build lacks */
    .gap-2\.5 { gap: calc(var(--spacing) * 2.5); }
    @media (width >= 40rem) {
      .sm\:col-span-2 { grid-column: span 2 / span 2; }
      .sm\:grid-cols-\[1fr_auto\] { grid-template-columns: 1fr auto; }
    }
    #confirm-message { white-space: pre-line; }
</style>
</head>
<body>
  <div id="appShell" class="flex flex-col overflow-hidden">

    <!-- TOP HEADER BAR -->
    <header style="background-color: var(--bg-surface); border-bottom: 1px solid var(--border-subtle);" class="min-h-[50px] px-2 sm:px-4 py-1 flex items-center justify-between gap-1.5 shrink-0 z-40">
      <!-- Brand & Project Title -->
      <div class="flex items-center gap-2 min-w-0">
        <div style="background-color: var(--accent-primary);" class="w-7 h-7 sm:w-8 sm:h-8 rounded-lg flex items-center justify-center text-white shrink-0 shadow-sm" title="StoryWeaver Studio">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="6" cy="6" r="3"></circle>
            <circle cx="18" cy="18" r="3"></circle>
            <circle cx="18" cy="6" r="3"></circle>
            <path d="M8.5 7.5L15.5 16.5"></path>
            <path d="M9 6h6"></path>
          </svg>
        </div>
        <div class="min-w-0">
          <input id="project-title-input" type="text" value="Untitled Manuscript" aria-label="Project Title"
            style="color: var(--text-primary);"
            class="bg-transparent font-semibold text-xs sm:text-base tracking-tight focus:outline-none focus:underline truncate max-w-[108px] sm:max-w-[230px]" />
          <div class="flex items-center gap-1 text-[10px] sm:text-[11px] truncate" style="color: var(--text-muted);">
            <span id="save-status-indicator" class="flex items-center gap-1 shrink-0">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 inline-block"></span>
              <span id="save-status-text">IndexedDB ready</span>
            </span>
            <span class="hidden sm:inline">•</span>
            <span id="total-words-badge" class="hidden sm:inline shrink-0">0 words</span>
          </div>
        </div>
      </div>

      <!-- Right Controls -->
      <div class="flex items-center gap-1 sm:gap-1.5 shrink-0">
        <!-- Rotate 90° Simulated Landscape Toggle (for Portrait-Locked iPhone Apps) -->
        <button id="btnRotateView" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="px-2 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1 hover:opacity-90 transition shadow-sm"
          title="Rotate workspace 90° into side-by-side landscape mode (fixes portrait-locked iPhone apps)">
          <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12a9 9 0 1 1-9-9c2.52 0 4.93 1 6.74 2.74L21 8"></path>
            <path d="M21 3v5h-5"></path>
          </svg>
          <span id="rotate-view-label" class="hidden sm:inline">Rotate 90°</span>
        </button>

        <!-- Continuity Audit -->
        <button id="btn-continuity-audit" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="px-2 sm:px-2.5 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1 hover:opacity-90 transition shadow-sm"
          title="Scan graph for plot holes, timeline paradoxes, and orphaned beats">
          <svg class="w-3.5 h-3.5 text-amber-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"></path>
            <line x1="12" y1="9" x2="12" y2="13"></line>
            <line x1="12" y1="17" x2="12.01" y2="17"></line>
          </svg>
          <span class="hidden lg:inline">Continuity</span>
          <span id="audit-badge-count" class="px-1.5 py-0.2 rounded-full text-[10px] font-semibold bg-amber-500/15 text-amber-500">0</span>
        </button>

        <!-- Compile Manuscript (.md) -->
        <button id="btn-compile-md" type="button"
          style="background-color: var(--accent-primary); color: #FFFFFF;"
          class="px-2 sm:px-2.5 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1 hover:opacity-95 transition shadow-sm"
          title="Order scenes by day or custom sequence and export a complete Markdown novel">
          <svg class="w-3.5 h-3.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path>
            <polyline points="14 2 14 8 20 8"></polyline>
          </svg>
          <span class="hidden sm:inline">Compile .md</span>
        </button>

        <!-- Encrypted Snapshot Export (.swenc) Quick Button -->
        <button id="btn-quick-encrypt" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="hidden md:flex px-2.5 py-1.5 rounded-lg text-xs font-medium items-center gap-1 hover:opacity-90 transition shadow-sm"
          title="Export compressed, passphrase-encrypted .swenc snapshot">
          <svg class="w-3.5 h-3.5 shrink-0" style="color: var(--accent-primary);" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
            <path d="M7 11V7a5 5 0 0 1 10 0v4"></path>
          </svg>
          <span class="hidden lg:inline">Encrypted</span>
        </button>

        <!-- Disk Sync (Desktop Chromium) -->
        <button id="btn-file-sync" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="hidden xl:flex px-2.5 py-1.5 rounded-lg text-xs font-medium items-center gap-1 hover:opacity-90 transition"
          title="Link a local .json file on disk for direct auto-saving">
          <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="17 8 12 3 7 8"></polyline>
            <line x1="12" y1="3" x2="12" y2="15"></line>
          </svg>
          <span id="file-sync-label">Disk Sync</span>
        </button>

        <!-- Theme & Color Studio Button -->
        <button id="btn-color-studio" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="px-2 sm:px-2.5 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1.5 hover:opacity-90 transition shadow-sm"
          title="Customize Canvas Background, Accent, and Text Colors">
          <span id="color-swatch-preview" class="w-3.5 h-3.5 rounded-full border border-white/40 shrink-0" style="background: var(--accent-primary);"></span>
          <span class="hidden lg:inline">Colors</span>
        </button>

        <!-- Fullscreen Toggle -->
        <button id="btn-fullscreen-toggle" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="hidden sm:flex p-1.5 rounded-lg text-xs font-medium items-center gap-1 hover:opacity-90 transition"
          title="Toggle Fullscreen Mode">
          <svg id="icon-fs-enter" class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="15 3 21 3 21 9"></polyline>
            <polyline points="9 21 3 21 3 15"></polyline>
            <line x1="21" y1="3" x2="14" y2="10"></line>
            <line x1="3" y1="21" x2="10" y2="14"></line>
          </svg>
          <svg id="icon-fs-exit" class="w-4 h-4 shrink-0 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="4 14 10 14 10 20"></polyline>
            <polyline points="20 10 14 10 14 4"></polyline>
            <line x1="14" y1="10" x2="21" y2="3"></line>
            <line x1="3" y1="21" x2="10" y2="14"></line>
          </svg>
        </button>

        <!-- Project & Backups Modal Trigger -->
        <button id="btn-project-hub" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="px-2 sm:px-2.5 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1 hover:opacity-90 transition"
          title="Backups, Filename Templates, Encrypted Snapshots & Storage Info">
          <span>Project</span>
          <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="6 9 12 15 18 9"></polyline>
          </svg>
        </button>

        <!-- Toggle Writer Drawer -->
        <button id="btn-toggle-drawer" type="button"
          style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="p-1.5 rounded-lg hover:opacity-90 transition" title="Show/Hide Markdown Writing Drawer">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="18" height="18" rx="2" ry="2"></rect>
            <line x1="15" y1="3" x2="15" y2="21"></line>
          </svg>
        </button>
      </div>
    </header>

    <!-- MAIN WORKSPACE SPLIT CONTAINER -->
    <main id="workspace-main" class="flex-1 flex overflow-hidden relative w-full h-full">

      <!-- LEFT / TOP PANE: INFINITE NODE-GRAPH CANVAS -->
      <section id="graph-pane" class="flex-1 relative overflow-hidden flex flex-col min-w-0 h-full">

        <!-- Top Floating Filter & Continuity Bar -->
        <div class="absolute top-2.5 left-2.5 right-2.5 z-30 flex flex-wrap items-center justify-between gap-1.5 pointer-events-none">
          <div style="background-color: var(--bg-surface); border: 1px solid var(--border-subtle);"
            class="pointer-events-auto flex items-center gap-1 p-1 rounded-xl shadow-sm">
            <button id="btn-add-node" type="button"
              style="background-color: var(--accent-primary); color: #FFF;"
              class="px-2.5 py-1.5 rounded-lg text-xs font-medium flex items-center gap-1 hover:opacity-95 transition">
              <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                <line x1="12" y1="5" x2="12" y2="19"></line>
                <line x1="5" y1="12" x2="19" y2="12"></line>
              </svg>
              <span>Add Beat</span>
            </button>
            <button id="btn-auto-layout" type="button"
              style="color: var(--text-secondary);"
              class="px-2 py-1.5 rounded-lg text-xs font-medium hover:opacity-80 transition"
              title="Arrange nodes chronologically by Timeline Day">
              Auto-Align
            </button>
          </div>

          <div style="background-color: var(--bg-surface); border: 1px solid var(--border-subtle);"
            class="pointer-events-auto flex items-center gap-1 p-1 rounded-xl shadow-sm flex-wrap">
            <input id="filter-search" type="text" placeholder="Filter..."
              style="background-color: var(--bg-app); color: var(--text-primary); border: 1px solid var(--border-subtle);"
              class="text-xs rounded-lg px-2 py-1 w-20 sm:w-36 focus:outline-none" />
            <select id="filter-pov" aria-label="Filter by POV"
              style="background-color: var(--bg-app); color: var(--text-primary); border: 1px solid var(--border-subtle);"
              class="text-xs rounded-lg px-1.5 py-1 focus:outline-none max-w-[92px] sm:max-w-none">
              <option value="ALL">All POVs</option>
            </select>
            <select id="filter-day" aria-label="Filter by Timeline Day"
              style="background-color: var(--bg-app); color: var(--text-primary); border: 1px solid var(--border-subtle);"
              class="text-xs rounded-lg px-1.5 py-1 focus:outline-none">
              <option value="ALL">All Days</option>
            </select>
            <button id="btn-clear-filters" type="button"
              style="color: var(--text-muted);"
              class="hidden text-xs px-1.5 py-1 hover:underline">
              Reset
            </button>
          </div>
        </div>

        <!-- Infinite Canvas Viewport -->
        <div id="canvas-viewport" class="flex-1 w-full h-full relative overflow-hidden">
          <div id="canvas-world" class="absolute top-0 left-0 origin-top-left" style="width: 1px; height: 1px;">
            <svg id="edges-svg" class="overflow-visible absolute top-0 left-0 pointer-events-auto" style="width: 1px; height: 1px;">
              <defs>
                <marker id="arrow-leads" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                  <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="var(--edge-leads)" />
                </marker>
                <marker id="arrow-reveals" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                  <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="var(--edge-reveals)" />
                </marker>
                <marker id="arrow-blocks" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                  <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="var(--edge-blocks)" />
                </marker>
                <marker id="arrow-parallel" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
                  <path d="M 0 1.5 L 10 5 L 0 8.5 z" fill="var(--edge-parallel)" />
                </marker>
              </defs>
              <g id="edges-layer"></g>
              <path id="temp-connection-line" d="" fill="none" stroke="var(--accent-primary)" stroke-width="2.5" stroke-dasharray="5,5" class="hidden pointer-events-none" />
            </svg>
            <div id="nodes-layer" class="absolute top-0 left-0"></div>
          </div>
        </div>

        <!-- Bottom Canvas Legend & Zoom Controls -->
        <div style="padding-bottom: max(0px, var(--safe-bottom));" class="absolute bottom-2.5 left-2.5 right-2.5 z-30 flex items-center justify-between gap-2 pointer-events-none">
          <div style="background-color: var(--bg-surface); border: 1px solid var(--border-subtle); color: var(--text-secondary);"
            class="pointer-events-auto hidden lg:flex items-center gap-3 px-3 py-1.5 rounded-xl text-[11px] shadow-sm">
            <span class="flex items-center gap-1.5"><span class="w-4 h-0.5 inline-block" style="background: var(--edge-leads);"></span>Leads to</span>
            <span class="flex items-center gap-1.5"><span class="w-4 h-0.5 inline-block border-b-2 border-dashed" style="border-color: var(--edge-reveals);"></span>Reveals to</span>
            <span class="flex items-center gap-1.5"><span class="w-4 h-0.5 inline-block border-b-2 border-dashed" style="border-color: var(--edge-blocks);"></span>Blocks</span>
            <span class="flex items-center gap-1.5"><span class="w-4 h-0.5 inline-block border-b-2 border-dotted" style="border-color: var(--edge-parallel);"></span>Parallel</span>
          </div>

          <button id="btn-mobile-open-editor" type="button"
            style="background-color: var(--accent-primary); color: #FFF;"
            class="pointer-events-auto md:hidden px-3 py-1.5 rounded-xl text-xs font-medium shadow-md flex items-center gap-1.5">
            <span>Open Writer</span>
          </button>

          <div style="background-color: var(--bg-surface); border: 1px solid var(--border-subtle); color: var(--text-primary);"
            class="pointer-events-auto flex items-center gap-1 p-1 rounded-xl shadow-sm ml-auto">
            <span class="text-[11px] px-2 hidden xl:inline" style="color: var(--text-muted);">Pinch/wheel zoom • Drag right dot to link</span>
            <button id="btn-zoom-out" type="button" class="w-7 h-7 rounded-lg flex items-center justify-center text-sm font-semibold" title="Zoom Out">−</button>
            <span id="zoom-level-text" class="text-xs font-mono-code w-11 text-center">100%</span>
            <button id="btn-zoom-in" type="button" class="w-7 h-7 rounded-lg flex items-center justify-center text-sm font-semibold" title="Zoom In">+</button>
            <button id="btn-zoom-reset" type="button" class="px-2 h-7 rounded-lg text-[11px] font-medium" title="Reset View">Fit</button>
          </div>
        </div>
      </section>

      <!-- DESKTOP / LANDSCAPE VERTICAL SPLIT RESIZER -->
      <div id="desktopResizer" class="hidden md:flex shrink-0" title="Drag left/right to resize editor drawer">
        <div class="w-0.5 h-8 rounded-full opacity-50" style="background-color: var(--text-muted);"></div>
      </div>

      <!-- RIGHT / BOTTOM PANE: MARKDOWN EDITOR DRAWER -->
      <aside id="editor-drawer" style="background-color: var(--bg-surface); border-left: 1px solid var(--border-subtle);"
        class="w-full md:w-[46%] lg:w-[44%] flex flex-col h-full shrink-0 z-30">

        <!-- PORTRAIT HORIZONTAL TOP-EDGE RESIZER BAR (Visible on < 768px Portrait) -->
        <div id="portraitResizer" class="md:hidden px-3 flex items-center justify-between shrink-0 select-none"
          title="Drag up or down to resize editor drawer height">
          <button id="btn-portrait-snap" type="button" class="text-[11px] font-medium px-1.5 py-0.5 rounded" style="color: var(--text-secondary);">
            Snap ↕ <span id="portrait-height-pct" class="font-mono-code text-[10px]">56%</span>
          </button>
          <div class="flex flex-col items-center justify-center gap-0.5 pointer-events-none">
            <span class="w-10 h-1 rounded-full" style="background-color: var(--border-strong);"></span>
            <span class="w-6 h-0.5 rounded-full opacity-60" style="background-color: var(--border-strong);"></span>
          </div>
          <button id="btn-mobile-hide-drawer" type="button" class="text-xs font-semibold px-2 py-0.5 rounded" style="color: var(--text-primary);">
            Graph ↓
          </button>
        </div>

        <!-- Empty State -->
        <div id="drawer-empty-state" class="flex-1 flex flex-col items-center justify-center p-6 text-center">
          <div style="background-color: var(--bg-muted); color: var(--text-secondary);" class="w-11 h-11 rounded-2xl flex items-center justify-center mb-2.5">
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8">
              <path d="M12 20h9"></path>
              <path d="M16.5 3.5a2.121 2.121 0 0 1 3 3L7 19l-4 1 1-4L16.5 3.5z"></path>
            </svg>
          </div>
          <h3 class="font-semibold text-sm sm:text-base mb-1">Select a Story Node to Write</h3>
          <p class="text-xs max-w-xs leading-relaxed mb-3" style="color: var(--text-secondary);">
            Tap any scene, clue, or character beat on the graph to edit its metadata and draft its Markdown prose.
          </p>
          <button id="btn-empty-create" type="button"
            style="background-color: var(--accent-primary); color: #FFF;"
            class="px-3.5 py-2 rounded-lg text-xs font-medium shadow-sm hover:opacity-95">
            + Create New Scene Node
          </button>
        </div>

        <!-- Active Node Editor -->
        <div id="drawer-active-editor" class="hidden flex-1 flex flex-col h-full overflow-hidden">
          <div style="border-bottom: 1px solid var(--border-subtle); background-color: var(--bg-surface);" class="p-2.5 sm:p-3.5 shrink-0 space-y-2">
            <div class="flex items-center justify-between gap-2">
              <input id="node-title-input" type="text" placeholder="Scene or Beat Title..."
                style="color: var(--text-primary);"
                class="flex-1 bg-transparent text-sm sm:text-lg font-bold tracking-tight focus:outline-none border-b border-transparent focus:border-current pb-0.5 min-w-0" />
              <div class="flex items-center gap-1 shrink-0">
                <button id="btn-focus-mode" type="button"
                  style="color: var(--text-secondary); border: 1px solid var(--border-subtle);"
                  class="hidden md:inline-flex px-2 py-1 rounded-md text-[11px] font-medium">
                  Expand
                </button>
                <button id="btn-delete-node" type="button"
                  class="p-1.5 rounded-md text-red-500 hover:bg-red-500/10 transition"
                  title="Delete this node">
                  <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <polyline points="3 6 5 6 21 6"></polyline>
                    <path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
                  </svg>
                </button>
              </div>
            </div>

            <!-- Metadata Grid -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-1.5 sm:gap-2 text-xs">
              <div>
                <label class="block text-[10px] uppercase tracking-wider font-semibold mb-0.5" style="color: var(--text-muted);">Type</label>
                <select id="node-type-select"
                  style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
                  class="w-full rounded-md px-2 py-1 text-xs focus:outline-none">
                  <option value="Scene">Scene</option>
                  <option value="Clue">Clue / Secret</option>
                  <option value="Character">Character Arc</option>
                  <option value="World">World Rule</option>
                </select>
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider font-semibold mb-0.5" style="color: var(--text-muted);">POV / Subject</label>
                <input id="node-pov-input" type="text" placeholder="e.g. Elena" list="pov-suggestions"
                  style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
                  class="w-full rounded-md px-2 py-1 text-xs focus:outline-none" />
                <datalist id="pov-suggestions"></datalist>
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider font-semibold mb-0.5" style="color: var(--text-muted);">Timeline Day</label>
                <input id="node-day-input" type="number" step="0.5" placeholder="1"
                  style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
                  class="w-full rounded-md px-2 py-1 text-xs focus:outline-none" />
              </div>
              <div>
                <label class="block text-[10px] uppercase tracking-wider font-semibold mb-0.5" style="color: var(--text-muted);">Status</label>
                <select id="node-status-select"
                  style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
                  class="w-full rounded-md px-2 py-1 text-xs focus:outline-none">
                  <option value="Idea">Idea</option>
                  <option value="Drafting">Drafting</option>
                  <option value="Revised">Revised</option>
                  <option value="Locked">Locked</option>
                </select>
              </div>
            </div>

            <div id="node-connections-bar" class="flex items-center gap-1.5 flex-wrap pt-0.5 text-[11px]"></div>
          </div>

          <!-- Markdown Formatting & Mode Toolbar -->
          <div style="border-bottom: 1px solid var(--border-subtle); background-color: var(--bg-muted);"
            class="px-2.5 sm:px-3 py-1 flex items-center justify-between gap-2 shrink-0 flex-wrap">
            <div class="flex items-center gap-0.5 sm:gap-1">
              <button type="button" data-md-action="bold" class="md-tool-btn px-2 py-1 rounded text-xs font-bold" title="Bold">B</button>
              <button type="button" data-md-action="italic" class="md-tool-btn px-2 py-1 rounded text-xs italic font-serif-prose" title="Italic">I</button>
              <button type="button" data-md-action="h2" class="md-tool-btn px-2 py-1 rounded text-xs font-semibold" title="Heading">H2</button>
              <button type="button" data-md-action="quote" class="md-tool-btn px-2 py-1 rounded text-xs" title="Blockquote">“”</button>
              <button type="button" data-md-action="hr" class="md-tool-btn px-2 py-1 rounded text-xs" title="Scene Break">---</button>
              <button type="button" id="btn-insert-wikilink"
                style="background-color: var(--accent-soft); color: var(--accent-primary);"
                class="px-2 py-1 rounded text-[11px] font-medium hover:opacity-90 ml-1"
                title="Insert [[Node Title]] cross-reference link">
                + [[Link]]
              </button>
            </div>

            <div style="background-color: var(--bg-surface); border: 1px solid var(--border-subtle);" class="flex rounded-lg p-0.5 text-[11px] font-medium">
              <button type="button" data-view-mode="write" class="view-mode-btn px-2 py-0.5 rounded-md">Write</button>
              <button type="button" data-view-mode="split" class="view-mode-btn px-2 py-0.5 rounded-md hidden sm:inline-block">Split</button>
              <button type="button" data-view-mode="preview" class="view-mode-btn px-2 py-0.5 rounded-md">Preview</button>
            </div>
          </div>

          <!-- Editor & Live Preview Area -->
          <div id="editor-body-container" class="flex-1 flex overflow-hidden relative min-h-0" style="background-color: var(--bg-elevated);">
            <textarea id="markdown-textarea"
              placeholder="Write your scene prose, dialogue, clues, or beat notes in Markdown...&#10;&#10;Tip: Use [[Node Title]] to link directly to any other beat or clue in your story."
              style="color: var(--text-primary); background-color: var(--bg-elevated);"
              class="flex-1 h-full p-3.5 sm:p-6 resize-none focus:outline-none font-serif-prose text-base sm:text-lg leading-relaxed"></textarea>

            <div id="markdown-preview-pane"
              style="border-left: 1px solid var(--border-subtle); background-color: var(--bg-surface);"
              class="hidden flex-1 h-full p-3.5 sm:p-6 overflow-y-auto md-preview">
            </div>
          </div>

          <!-- Drawer Footer Stats -->
          <div style="border-top: 1px solid var(--border-subtle); background-color: var(--bg-surface); color: var(--text-muted); padding-bottom: max(6px, var(--safe-bottom));"
            class="px-4 py-1 text-[11px] flex items-center justify-between shrink-0">
            <div class="flex items-center gap-3">
              <span id="node-word-count">0 words</span>
              <span id="node-read-time">0 min read</span>
            </div>
            <span class="hidden sm:inline">Ctrl+E preview • Ctrl+S save</span>
          </div>
        </div>
      </aside>
    </main>
  </div>

  <!-- MODAL: THEME & COLOR STUDIO -->
  <div id="color-studio-modal" class="hidden fixed inset-0 bg-black/55 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
      class="w-full max-w-lg rounded-2xl shadow-2xl flex flex-col max-h-[90vh] overflow-hidden">
      <div style="border-bottom: 1px solid var(--border-subtle);" class="p-4 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base">Theme & Color Studio</h3>
          <p class="text-xs" style="color: var(--text-secondary);">Tune canvas background hue/lightness, accent highlights, and custom text colors.</p>
        </div>
        <button id="btn-close-color-studio" class="p-1 text-sm opacity-70 hover:opacity-100">✕</button>
      </div>

      <div class="p-4 overflow-y-auto space-y-5 text-xs flex-1">
        <!-- Quick Presets -->
        <div>
          <label class="block text-[11px] uppercase tracking-wider font-semibold mb-2" style="color: var(--text-muted);">Quick Atmosphere Presets</label>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
            <button type="button" data-theme-preset="daylight" style="border: 1px solid var(--border-subtle); background: #F6F4EF; color: #1F1D1A;"
              class="p-2 rounded-xl font-semibold text-left flex items-center gap-2 shadow-sm">
              <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background: #2D5A4C;"></span>
              <span>Daylight</span>
            </button>
            <button type="button" data-theme-preset="midnight" style="border: 1px solid var(--border-subtle); background: #141517; color: #ECEAE4;"
              class="p-2 rounded-xl font-semibold text-left flex items-center gap-2 shadow-sm">
              <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background: #529E86;"></span>
              <span>Midnight</span>
            </button>
            <button type="button" data-theme-preset="sepia" style="border: 1px solid var(--border-subtle); background: #EFE3CE; color: #2E2115;"
              class="p-2 rounded-xl font-semibold text-left flex items-center gap-2 shadow-sm">
              <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background: #9A4D1E;"></span>
              <span>Sepia Paper</span>
            </button>
            <button type="button" data-theme-preset="terminal" style="border: 1px solid var(--border-subtle); background: #0B1410; color: #86EFAC;"
              class="p-2 rounded-xl font-semibold text-left flex items-center gap-2 shadow-sm">
              <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background: #22C55E;"></span>
              <span>Forest Term</span>
            </button>
          </div>
        </div>

        <!-- Background / Canvas HSL Sliders -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-3">
          <div class="flex items-center justify-between">
            <span class="font-semibold text-xs">Canvas & Surface Background (HSL)</span>
            <span id="bg-hsl-readout" class="font-mono-code text-[11px]" style="color: var(--text-muted);">H 40° · S 22% · L 95%</span>
          </div>

          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span>Background Hue (0°–360°)</span>
              <span id="val-bg-hue" class="font-mono-code">40°</span>
            </div>
            <input id="slider-bg-hue" type="range" min="0" max="360" value="40" class="studio-slider hue-gradient w-full" />
          </div>

          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span>Background Saturation (0%–65%)</span>
              <span id="val-bg-sat" class="font-mono-code">22%</span>
            </div>
            <input id="slider-bg-sat" type="range" min="0" max="65" value="22" class="studio-slider w-full" />
          </div>

          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span>Background Lightness (6% Dark → 97% Light)</span>
              <span id="val-bg-light" class="font-mono-code">95%</span>
            </div>
            <input id="slider-bg-light" type="range" min="6" max="97" value="95" class="studio-slider w-full" />
          </div>
        </div>

        <!-- Accent Color Controls -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-2.5">
          <div class="flex items-center justify-between">
            <span class="font-semibold text-xs">Primary Accent & Highlight Color</span>
            <input id="picker-accent-color" type="color" value="#2D5A4C" class="w-7 h-6 rounded cursor-pointer border-0 bg-transparent" title="Pick exact accent color" />
          </div>
          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span>Accent Hue Slider</span>
              <span id="val-accent-hue" class="font-mono-code">161°</span>
            </div>
            <input id="slider-accent-hue" type="range" min="0" max="360" value="161" class="studio-slider hue-gradient w-full" />
          </div>
        </div>

        <!-- Text Color Controls & WCAG Contrast Checker -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-3">
          <div class="flex items-center justify-between flex-wrap gap-2">
            <span class="font-semibold text-xs">Prose & UI Text Color</span>
            <div class="flex items-center gap-2">
              <span id="wcag-contrast-badge" class="px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-500/15 text-emerald-500">Contrast 12.4:1 (AAA)</span>
              <input id="picker-text-color" type="color" value="#1F1D1A" class="w-7 h-6 rounded cursor-pointer border-0 bg-transparent" title="Pick custom text color" />
            </div>
          </div>

          <div class="flex flex-wrap gap-1.5">
            <button type="button" data-text-preset="auto" style="border: 1px solid var(--border-subtle); background: var(--bg-elevated);"
              class="px-2 py-1 rounded-md text-[11px] font-medium">Auto-Contrast</button>
            <button type="button" data-text-preset="#FFFFFF" style="background: #18181B; color: #FFFFFF;"
              class="px-2 py-1 rounded-md text-[11px]">Crisp White</button>
            <button type="button" data-text-preset="#F5EFE6" style="background: #27221E; color: #F5EFE6;"
              class="px-2 py-1 rounded-md text-[11px]">Warm Ivory</button>
            <button type="button" data-text-preset="#CBD5E1" style="background: #0F172A; color: #CBD5E1;"
              class="px-2 py-1 rounded-md text-[11px]">Soft Silver</button>
            <button type="button" data-text-preset="#1F1D1A" style="background: #F6F4EF; color: #1F1D1A; border: 1px solid #D6D3CD;"
              class="px-2 py-1 rounded-md text-[11px]">Charcoal Ink</button>
            <button type="button" data-text-preset="#09090B" style="background: #FFFFFF; color: #09090B; border: 1px solid #D4D4D8;"
              class="px-2 py-1 rounded-md text-[11px]">Pure Black</button>
            <button type="button" data-text-preset="#FBBF24" style="background: #1C1917; color: #FBBF24;"
              class="px-2 py-1 rounded-md text-[11px]">Amber Phosphor</button>
            <button type="button" data-text-preset="#6EE7B7" style="background: #06140E; color: #6EE7B7;"
              class="px-2 py-1 rounded-md text-[11px]">Emerald Term</button>
          </div>

          <div>
            <div class="flex justify-between text-[11px] mb-1">
              <span>Secondary / Metadata Text Contrast</span>
              <span id="val-muted-strength" class="font-mono-code">65%</span>
            </div>
            <input id="slider-muted-strength" type="range" min="35" max="90" value="65" class="studio-slider w-full" />
          </div>
        </div>
      </div>

      <div style="border-top: 1px solid var(--border-subtle);" class="p-3.5 flex items-center justify-between">
        <button id="btn-reset-colors" type="button" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg text-xs font-medium">
          Reset Default
        </button>
        <button id="btn-done-color-studio" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg text-xs font-medium">
          Done
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL: PROJECT, STORAGE, FILENAME TEMPLATES & ENCRYPTED BACKUPS -->
  <div id="project-hub-modal" class="hidden fixed inset-0 bg-black/55 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
      class="w-full max-w-xl rounded-2xl shadow-2xl flex flex-col max-h-[90vh] overflow-hidden">
      <div style="border-bottom: 1px solid var(--border-subtle);" class="p-4 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base">Project Storage, Templates & Cloud-Ready Snapshots</h3>
          <p class="text-xs" style="color: var(--text-secondary);">IndexedDB auto-save, custom filename templates, and passphrase-encrypted <code class="font-mono-code">.swenc</code> bundles.</p>
        </div>
        <button id="btn-close-project-hub" class="p-1 text-sm opacity-70 hover:opacity-100">✕</button>
      </div>

      <div class="p-4 overflow-y-auto space-y-4 text-xs flex-1">
        <!-- Storage Telemetry Banner -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3 rounded-xl flex items-center justify-between gap-2 flex-wrap">
          <div>
            <div class="font-semibold">Active Live Storage Engine</div>
            <div id="storage-telemetry-detail" style="color: var(--text-secondary);">IndexedDB (storyweaver_db) · Calculating size...</div>
          </div>
          <span class="px-2.5 py-1 rounded-full text-[11px] font-semibold" style="background: var(--accent-soft); color: var(--accent-primary);">
            Multi-Volume Ready
          </span>
        </div>

        <!-- Custom Default Filename Template -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-2">
          <div class="flex items-center justify-between">
            <label for="filename-template-input" class="font-semibold">Default Export Filename Template</label>
            <span class="text-[10px]" style="color: var(--text-muted);">Applies to .json, .swenc & .md</span>
          </div>
          <input id="filename-template-input" type="text" value="storyweaver-{{title}}-{{date}}"
            style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
            class="w-full rounded-lg px-3 py-2 font-mono-code text-xs focus:outline-none" />
          <div class="flex items-center justify-between flex-wrap gap-1 text-[11px]" style="color: var(--text-secondary);">
            <span>Tokens: <code class="font-mono-code">{{title}}</code>, <code class="font-mono-code">{{date}}</code>, <code class="font-mono-code">{{time}}</code>, <code class="font-mono-code">{{nodes}}</code>, <code class="font-mono-code">{{words}}</code></span>
          </div>
          <div class="text-[11px] pt-0.5" style="color: var(--accent-primary);">
            Preview: <span id="filename-template-preview" class="font-mono-code font-medium">storyweaver-untitled-manuscript-2026-12-03.swenc</span>
          </div>
        </div>

        <!-- Encrypted Cloud-Folder Snapshots (.swenc) -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-2.5">
          <div>
            <div class="font-semibold">Compressed, Passphrase-Encrypted Snapshots (.swenc)</div>
            <p class="mt-0.5 leading-relaxed" style="color: var(--text-secondary);">
              Compresses your entire manuscript & graph with Gzip and locks it in-browser using PBKDF2 + AES-GCM (256-bit) so you can drop backups straight into Proton Drive or Google Drive.
            </p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <button id="hub-export-encrypted" type="button"
              style="background-color: var(--accent-primary); color: #FFF;"
              class="px-3 py-2 rounded-lg font-medium flex items-center justify-center gap-1.5 hover:opacity-95 shadow-sm">
              <span>Encrypted Export (.swenc)</span>
            </button>
            <button id="hub-import-encrypted" type="button"
              style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
              class="px-3 py-2 rounded-lg font-medium flex items-center justify-center gap-1.5 hover:opacity-90">
              <span>Import Encrypted (.swenc)</span>
            </button>
            <input id="file-import-encrypted-input" type="file" accept=".swenc,.json" class="hidden" />
          </div>
        </div>

        <!-- Backup schedule, local version history, and device identity -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-3">
          <div>
            <div class="font-semibold">Backup Schedule & Version Protection</div>
            <p class="mt-0.5 leading-relaxed" style="color: var(--text-secondary);">StoryWeaver can retain dated recovery points in this browser, then remind you to export a portable backup for Google Drive. The timer runs only while StoryWeaver is open; browsers may pause background tabs. Browser downloads and cloud transfers still require your approval.</p>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <div>
              <label for="backup-interval" class="block font-medium mb-1">Backup interval</label>
              <select id="backup-interval" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);">
                <option value="15">Every 15 minutes</option><option value="60" selected>Every hour</option><option value="360">Every 6 hours</option><option value="720">Every 12 hours</option><option value="1440">Every 24 hours</option>
              </select>
            </div>
            <div>
              <label for="backup-method" class="block font-medium mb-1">Portable backup format</label>
              <select id="backup-method" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);">
                <option value="json">Standard JSON (.json)</option><option value="swenc">Encrypted (.swenc)</option>
              </select>
            </div>
            <div class="sm:col-span-2">
              <label for="backup-timing" class="block font-medium mb-1">When should backups happen?</label>
              <select id="backup-timing" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);">
                <option value="auto_prompt">Automatic local snapshot + prompt to export</option>
                <option value="auto_silent">Automatic local snapshot only</option>
                <option value="prompt">Prompt me at each interval</option>
                <option value="manual">Manual backups only</option>
              </select>
            </div>
            <div>
              <label for="backup-retention" class="block font-medium mb-1">Keep local versions</label>
              <select id="backup-retention" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);">
                <option value="5">5 versions</option><option value="10" selected>10 versions</option><option value="20">20 versions</option><option value="50">50 versions</option>
              </select>
            </div>
            <div>
              <label for="backup-device-label" class="block font-medium mb-1">This device's name</label>
              <input id="backup-device-label" type="text" maxlength="40" placeholder="e.g. Android Phone" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);" />
            </div>
          </div>
          <div class="rounded-lg p-2.5 space-y-1" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);">
            <div class="font-semibold">Backup health</div>
            <div id="backup-status" aria-live="polite" style="color:var(--text-secondary);">Checking local backup history…</div>
            <div id="backup-last-device" style="color:var(--text-muted);"></div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <button id="btn-backup-now" type="button" style="background:var(--accent-primary);color:#fff;" class="px-3 py-2 rounded-lg font-semibold">Save Backup Now</button>
            <button id="btn-backup-test" type="button" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);" class="px-3 py-2 rounded-lg">Test Backup Storage</button>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-[1fr_auto] gap-2">
            <select id="backup-restore-select" aria-label="Choose a local backup to restore" class="w-full rounded-lg px-2.5 py-2" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);color:var(--text-primary);">
              <option value="">No local recovery points yet</option>
            </select>
            <button id="btn-restore-local-backup" type="button" style="background:var(--bg-elevated);border:1px solid var(--border-subtle);" class="px-3 py-2 rounded-lg">Restore Version</button>
          </div>
          <p class="leading-relaxed" style="color:var(--text-muted);">Local recovery points live in this browser's StoryWeaver storage. They are not automatically copied to Google Drive. For encrypted portable backups, you will enter your passphrase when exporting; it is never stored by StoryWeaver.</p>
        </div>

        <!-- Standard JSON Snapshot Export / Import -->
        <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3.5 rounded-xl space-y-2.5">
          <div class="font-semibold">Standard Plain-Text JSON Snapshots (.json)</div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
            <button id="hub-export-json" type="button"
              style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);"
              class="px-3 py-2 rounded-lg font-medium hover:opacity-90">
              Export Snapshot (.json)
            </button>
            <button id="hub-import-json" type="button"
              style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);"
              class="px-3 py-2 rounded-lg font-medium hover:opacity-90">
              Import Snapshot (.json)
            </button>
            <input id="file-import-input" type="file" accept=".json" class="hidden" />
          </div>
        </div>

        <!-- Workspace Actions & Mobile Guide -->
        <div class="flex items-center justify-between flex-wrap gap-2 pt-1">
          <div class="flex gap-2">
            <button id="hub-load-sample" type="button" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg font-medium">
              Load Sample Mystery
            </button>
            <button id="hub-fullscreen-guide" type="button" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg font-medium">
              iPhone / iPad Guide
            </button>
          </div>
          <button id="hub-clear-blank" type="button" class="px-3 py-1.5 rounded-lg font-medium text-red-500 hover:bg-red-500/10">
            Clear Canvas
          </button>
        </div>
      </div>

      <div style="border-top: 1px solid var(--border-subtle);" class="p-3 flex justify-end">
        <button id="btn-done-project-hub" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg text-xs font-medium">
          Close
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL: PASSPHRASE PROMPT FOR .SWENC ENCRYPT / DECRYPT -->
  <div id="passphrase-modal" class="hidden fixed inset-0 bg-black/60 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
      class="w-full max-w-sm rounded-2xl shadow-2xl p-5 space-y-4 text-xs">
      <div class="flex items-center justify-between">
        <h3 id="passphrase-modal-title" class="font-bold text-sm">Encrypt Snapshot (.swenc)</h3>
        <button id="btn-close-passphrase" class="opacity-70 hover:opacity-100">✕</button>
      </div>
      <p id="passphrase-modal-desc" style="color: var(--text-secondary);" class="leading-relaxed">
        Enter a strong passphrase (10+ characters) to compress and encrypt your project with AES-GCM (256-bit). Keep this passphrase safe—it cannot be recovered.
      </p>
      <div class="space-y-2.5">
        <div>
          <label class="block font-medium mb-1">Passphrase</label>
          <input id="passphrase-input" type="password" autocomplete="new-password" placeholder="At least 10 characters..."
            style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
            class="w-full rounded-lg px-3 py-2 text-xs focus:outline-none" />
        </div>
        <div id="passphrase-confirm-wrap">
          <label class="block font-medium mb-1">Confirm Passphrase</label>
          <input id="passphrase-confirm-input" type="password" autocomplete="new-password" placeholder="Re-enter passphrase..."
            style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
            class="w-full rounded-lg px-3 py-2 text-xs focus:outline-none" />
        </div>
        <p id="passphrase-error" class="hidden text-red-500 font-medium"></p>
      </div>
      <div class="flex justify-end gap-2 pt-1">
        <button id="btn-cancel-passphrase" type="button" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg font-medium">Cancel</button>
        <button id="btn-submit-passphrase" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg font-medium">
          Encrypt & Download
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL: IPHONE / IPAD / ANDROID FULLSCREEN GUIDE -->
  <div id="fullscreen-guide-modal" class="hidden fixed inset-0 bg-black/55 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);" class="w-full max-w-md rounded-2xl shadow-2xl p-5 space-y-3.5 text-xs">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-base">iPhone, iPad & Android Display Guide</h3>
        <button id="btn-close-fs-guide" class="p-1 text-sm opacity-60 hover:opacity-100">✕</button>
      </div>
      <div class="space-y-2.5">
        <div style="background: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3 rounded-xl">
          <div class="font-semibold mb-1">iPhone (HTML Viewer Q / Portrait-Locked Wrappers)</div>
          <p style="color: var(--text-secondary);">In portrait mode, drag the top pill bar on the editor drawer up or down to resize it freely. If your wrapper app locks rotation to portrait, tap <strong>Rotate 90°</strong> in the top bar for side-by-side landscape split mode.</p>
        </div>
        <div style="background: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3 rounded-xl">
          <div class="font-semibold mb-1">iPad / iPhone (Safari Standalone)</div>
          <p style="color: var(--text-secondary);">Open in Safari and tap <strong>Share → Add to Home Screen</strong> to launch StoryWeaver as a full-screen web app with native auto-rotation.</p>
        </div>
      </div>
      <div class="flex justify-end pt-1">
        <button id="btn-done-fs-guide" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg font-medium">Got It</button>
      </div>
    </div>
  </div>

  <!-- MODAL: EDGE EDITOR -->
  <div id="edge-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);" class="w-full max-w-sm rounded-2xl shadow-2xl p-5 space-y-4">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-sm">Edit Story Connection</h3>
        <button id="btn-close-edge-modal" class="text-xs opacity-60 hover:opacity-100">✕</button>
      </div>
      <div class="text-xs p-2.5 rounded-lg" style="background-color: var(--bg-app); color: var(--text-secondary);">
        <span id="edge-modal-from" class="font-semibold" style="color: var(--text-primary);"></span>
        <span class="mx-1.5">→</span>
        <span id="edge-modal-to" class="font-semibold" style="color: var(--text-primary);"></span>
      </div>
      <div>
        <label class="block text-xs font-medium mb-1.5">Relationship Type</label>
        <select id="edge-type-select"
          style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="w-full rounded-lg px-3 py-2 text-xs focus:outline-none">
          <option value="leads">Leads to (Chronological / Causal Sequence)</option>
          <option value="reveals">Reveals to (Clue / Knowledge Transfer)</option>
          <option value="blocks">Blocks / Conflicts (Obstacle / Contradiction)</option>
          <option value="parallel">Parallel / Same Time (Multi-POV Sync)</option>
        </select>
      </div>
      <div>
        <label class="block text-xs font-medium mb-1">Custom Label (Optional)</label>
        <input id="edge-custom-label" type="text" placeholder="e.g. '3 hours later' or 'proves alibi false'"
          style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
          class="w-full rounded-lg px-3 py-2 text-xs focus:outline-none" />
      </div>
      <div class="flex items-center justify-between pt-2">
        <button id="btn-delete-edge" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium text-red-500 hover:bg-red-500/10">
          Delete Link
        </button>
        <div class="flex gap-2">
          <button id="btn-swap-edge" type="button" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg text-xs font-medium">
            Reverse
          </button>
          <button id="btn-save-edge" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-3.5 py-1.5 rounded-lg text-xs font-medium">
            Save
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: CONTINUITY AUDIT -->
  <div id="audit-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);" class="w-full max-w-lg rounded-2xl shadow-2xl flex flex-col max-h-[82vh]">
      <div style="border-bottom: 1px solid var(--border-subtle);" class="p-4 flex items-center justify-between">
        <div>
          <h3 class="font-bold text-base">Story Continuity Audit</h3>
          <p class="text-xs" style="color: var(--text-secondary);">Automated structural check for timeline paradoxes, orphaned beats, and unlinked clues.</p>
        </div>
        <button id="btn-close-audit" class="p-1 text-sm opacity-60 hover:opacity-100">✕</button>
      </div>
      <div id="audit-results-list" class="p-4 overflow-y-auto space-y-2.5 text-xs flex-1"></div>
      <div style="border-top: 1px solid var(--border-subtle);" class="p-3 flex justify-end">
        <button id="btn-done-audit" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg text-xs font-medium">Done</button>
      </div>
    </div>
  </div>

  <!-- MODAL: MANUSCRIPT COMPILER (.MD) WITH DAY ORDER & CUSTOM SEQUENCE BUILDER -->
  <div id="compile-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 flex items-center justify-center p-3 sm:p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-primary);"
      class="w-full max-w-5xl rounded-2xl shadow-2xl flex flex-col max-h-[92vh] overflow-hidden">
      <!-- Modal Header -->
      <div style="border-bottom: 1px solid var(--border-subtle);" class="p-3.5 sm:p-4 flex items-center justify-between gap-2 flex-wrap shrink-0">
        <div>
          <h3 class="font-bold text-base">Novel & Manuscript Compiler (.md)</h3>
          <p class="text-xs" style="color: var(--text-secondary);">Order chapters chronologically by Timeline Day or arrange a custom sequence for non-linear / flashback storytelling.</p>
        </div>
        <div class="flex items-center gap-3 text-xs flex-wrap">
          <label class="flex items-center gap-1.5 cursor-pointer">
            <input id="compile-include-meta" type="checkbox" checked class="rounded" />
            <span>POV & Day headers</span>
          </label>
          <label class="flex items-center gap-1.5 cursor-pointer">
            <input id="compile-scenes-only" type="checkbox" checked class="rounded" />
            <span>Scene nodes only</span>
          </label>
          <button id="btn-close-compile" class="p-1 text-sm opacity-60 hover:opacity-100">✕</button>
        </div>
      </div>

      <!-- Ordering Strategy Bar -->
      <div style="border-bottom: 1px solid var(--border-subtle); background-color: var(--bg-surface);"
        class="px-3.5 sm:px-4 py-2.5 flex items-center justify-between gap-2 flex-wrap shrink-0 text-xs">
        <div class="flex items-center gap-1.5 flex-wrap">
          <span class="font-semibold text-[11px] uppercase tracking-wider mr-1" style="color: var(--text-muted);">Order By:</span>
          <button type="button" data-compile-order="day"
            class="compile-order-btn px-2.5 py-1 rounded-lg font-medium border transition"
            title="Sort strictly by Timeline Day ascending (Day 1, Day 1.5, Day 2...)">
            Chronological Day(s)
          </button>
          <button type="button" data-compile-order="custom"
            class="compile-order-btn px-2.5 py-1 rounded-lg font-medium border transition"
            title="Use your saved custom chapter sequence (drag or use ▲/▼ arrows)">
            Custom Novel Order
          </button>
          <button type="button" data-compile-order="graph"
            class="compile-order-btn px-2.5 py-1 rounded-lg font-medium border transition"
            title="Follow 'Leads to' causal chains on the story graph">
            Story Graph Flow
          </button>
        </div>

        <div id="custom-order-tools" class="hidden flex items-center gap-1.5 flex-wrap">
          <button id="btn-seed-custom-from-day" type="button"
            style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-secondary);"
            class="px-2 py-1 rounded-lg text-[11px] font-medium hover:opacity-90"
            title="Reset custom sequence to start from Timeline Day order">
            Reset to Day Order
          </button>
          <button id="btn-seed-custom-from-graph" type="button"
            style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: var(--text-secondary);"
            class="px-2 py-1 rounded-lg text-[11px] font-medium hover:opacity-90"
            title="Reset custom sequence to start from Story Graph Flow">
            Reset to Graph Order
          </button>
        </div>
      </div>

      <!-- Two-Column Body: Chapter Sequence List + Live Compiled Markdown -->
      <div class="p-3.5 sm:p-4 flex-1 overflow-hidden grid grid-cols-1 lg:grid-cols-12 gap-3.5 min-h-0">
        <!-- Left Column: Ordered Chapter / Scene List -->
        <div class="lg:col-span-5 flex flex-col min-h-[180px] max-h-[34vh] lg:max-h-none overflow-hidden rounded-xl"
          style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);">
          <div style="border-bottom: 1px solid var(--border-subtle); background-color: var(--bg-surface);"
            class="px-3 py-2 flex items-center justify-between text-[11px] shrink-0">
            <span class="font-semibold" id="compile-sequence-heading">Chapter Sequence</span>
            <span id="compile-order-hint" style="color: var(--text-muted);">Sorted by Timeline Day</span>
          </div>
          <div id="compile-sequence-list" class="p-2 overflow-y-auto space-y-1.5 flex-1 text-xs"></div>
        </div>

        <!-- Right Column: Compiled Markdown Preview -->
        <div class="lg:col-span-7 flex flex-col min-h-[210px] overflow-hidden">
          <div class="flex items-center justify-between text-[11px] mb-1.5 px-0.5 shrink-0" style="color: var(--text-secondary);">
            <span class="font-semibold">Compiled Novel Markdown Output</span>
            <span class="font-mono-code text-[10px]" style="color: var(--text-muted);">Ready for .md export</span>
          </div>
          <textarea id="compiled-markdown-output" readonly
            style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
            class="w-full flex-1 p-3.5 rounded-xl font-mono-code text-xs leading-relaxed resize-none focus:outline-none"></textarea>
        </div>
      </div>

      <!-- Footer -->
      <div style="border-top: 1px solid var(--border-subtle);" class="p-3.5 flex items-center justify-between gap-2 flex-wrap shrink-0">
        <span id="compile-stats-label" class="text-xs" style="color: var(--text-secondary);"></span>
        <div class="flex items-center gap-2">
          <button id="btn-copy-compiled" type="button" style="border: 1px solid var(--border-subtle);" class="px-3.5 py-1.5 rounded-lg text-xs font-medium">
            Copy to Clipboard
          </button>
          <button id="btn-download-compiled" type="button" style="background-color: var(--accent-primary); color: #FFF;" class="px-4 py-1.5 rounded-lg text-xs font-medium shadow-sm">
            Download .md File
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL: WIKI-LINK PICKER -->
  <div id="wikilink-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);" class="w-full max-w-sm rounded-2xl shadow-2xl p-4 space-y-3">
      <div class="flex items-center justify-between">
        <h3 class="font-bold text-sm">Insert Cross-Reference Link</h3>
        <button id="btn-close-wikilink" class="text-xs opacity-60 hover:opacity-100">✕</button>
      </div>
      <input id="wikilink-search" type="text" placeholder="Search node title..."
        style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-primary);"
        class="w-full rounded-lg px-3 py-1.5 text-xs focus:outline-none" />
      <div id="wikilink-list" class="max-h-56 overflow-y-auto space-y-1 text-xs"></div>
    </div>
  </div>

  <!-- MODAL: CONFIRMATION -->
  <div id="confirm-modal" class="hidden fixed inset-0 bg-black/50 backdrop-blur-[1px] z-50 flex items-center justify-center p-4">
    <div style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);" class="w-full max-w-sm rounded-2xl shadow-2xl p-5 space-y-4">
      <h3 id="confirm-title" class="font-bold text-sm">Are you sure?</h3>
      <p id="confirm-message" class="text-xs leading-relaxed" style="color: var(--text-secondary);"></p>
      <div class="flex justify-end gap-2">
        <button id="btn-confirm-cancel" style="border: 1px solid var(--border-subtle);" class="px-3 py-1.5 rounded-lg text-xs font-medium">Cancel</button>
        <button id="btn-confirm-ok" style="background-color: var(--accent-primary); color: #FFF;" class="px-3.5 py-1.5 rounded-lg text-xs font-medium">Confirm</button>
      </div>
    </div>
  </div>

  <div id="toast-banner" style="background-color: var(--text-primary); color: var(--bg-elevated);"
    class="hidden fixed bottom-16 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-full text-xs font-medium shadow-lg transition-opacity max-w-[90vw] text-center">
  </div>

  <script>
    /**
     * StoryWeaver — Single-File Hybrid Node-Graph & Markdown Story Studio
     * Features:
     *  - Novel & Manuscript Compiler (.md) supporting:
     *      1) Chronological Day(s) order (strictly sorted by Timeline Day, then canvas X/Y)
     *      2) Custom Novel Order (persistent drag-and-drop & ▲/▼ chapter reordering + inclusion checkboxes)
     *      3) Story Graph Flow ('Leads to' topological chain)
     *  - Fixed Preview word-wrap in Split and Preview modes (#editor-body-container & .md-preview)
     *  - Touch-draggable Portrait Horizontal Drawer Resizer (#portraitResizer) with snap presets
     *  - Rotate 90° Simulated Landscape View (#btnRotateView) for portrait-locked iOS WebView apps
     *  - IndexedDB primary auto-save ('storyweaver_db') + legacy localStorage migration
     *  - Custom filename templates & Gzip + AES-GCM passphrase-encrypted .swenc snapshots
     *  - Continuous HSL Background & Accent sliders + Custom Text Color Studio
     */

    const IDB_NAME = 'storyweaver_db';
    const IDB_STORE = 'projects';
    const IDB_BACKUP_STORE = 'project_backups';
    const IDB_KEY = 'current_project';
    const LEGACY_STORAGE_KEYS = ['storyweaver_project_v1', 'storyweaver_v1'];

    const DEFAULT_THEME_CONFIG = {
      bgHue: 40,
      bgSat: 22,
      bgLight: 95,
      accentHex: '#2D5A4C',
      accentHue: 161,
      textMode: 'auto',
      customTextHex: '#1F1D1A',
      mutedStrength: 65
    };

    const THEME_PRESETS = {
      daylight: { bgHue: 40, bgSat: 22, bgLight: 95, accentHex: '#2D5A4C', accentHue: 161, textMode: 'auto', customTextHex: '#1F1D1A', mutedStrength: 65 },
      midnight: { bgHue: 220, bgSat: 10, bgLight: 9, accentHex: '#529E86', accentHue: 161, textMode: 'auto', customTextHex: '#ECEAE4', mutedStrength: 65 },
      sepia: { bgHue: 36, bgSat: 48, bgLight: 87, accentHex: '#9A4D1E', accentHue: 23, textMode: 'custom', customTextHex: '#2E2115', mutedStrength: 68 },
      terminal: { bgHue: 152, bgSat: 32, bgLight: 7, accentHex: '#22C55E', accentHue: 142, textMode: 'custom', customTextHex: '#86EFAC', mutedStrength: 65 }
    };

    function createSampleProject() {
      return {
        title: "The Glass Meridian",
        updatedAt: new Date().toISOString(),
        filenameTemplate: "storyweaver-{{title}}-{{date}}",
        portraitDrawerPct: 56,
        compileOrderMode: "day",
        customNodeOrder: ["n1", "n2", "n3", "n4", "n5", "n6"],
        excludedCompileIds: [],
        themeConfig: { ...DEFAULT_THEME_CONFIG },
        viewport: { x: 60, y: 80, zoom: 0.92 },
        nodes: [
          {
            id: "n1",
            title: "1. The Lighthouse Signal",
            type: "Scene",
            pov: "Elena",
            day: 1,
            status: "Revised",
            x: 60,
            y: 120,
            content: "## 04:15 AM — Outer Shoals\n\nThe optical relay wasn't supposed to transmit during a geomagnetic blackout, yet the amber pulse cut cleanly through the fog every eleven seconds.\n\nElena adjusted the brass vernier on her receiver. Someone inside **Sector 4** was using an obsolete maritime cipher—the same one her brother had taught her before the [[2. The Missing Manifest]].\n\n---\n\n\"Log the bearing,\" she told the helm, keeping her voice steady. \"And don't broadcast our position to Harbor Control.\""
          },
          {
            id: "n2",
            title: "2. The Missing Manifest",
            type: "Clue",
            pov: "Shared",
            day: 1,
            status: "Locked",
            x: 370,
            y: 40,
            content: "### Key Evidence: Dockyard Ledger #409\n\n* **Origin:** Sub-level Vault B\n* **Discrepancy:** Three crates of *resonance quartz* signed out under Inspector Vance's seal at 23:40.\n* **Continuity Note:** Vance claims he was aboard the ferry at that hour (see [[3. Vance's Alibi]])."
          },
          {
            id: "n3",
            title: "3. Vance's Alibi",
            type: "Scene",
            pov: "Marcus",
            day: 1,
            status: "Drafting",
            x: 370,
            y: 250,
            content: "## Midnight Ferry Crossing\n\nMarcus watched Inspector Vance order a third black coffee from the galley steward. The ferry's chronometer read **23:45**.\n\nIf Vance was genuinely crossing the strait at midnight, he couldn't have stamped [[2. The Missing Manifest]] at the dockyard. Either the ledger was forged, or Vance has an accomplice with his cipher key."
          },
          {
            id: "n4",
            title: "4. Quartz Resonance Rule",
            type: "World",
            pov: "Lore",
            day: 1,
            status: "Locked",
            x: 690,
            y: 40,
            content: "### World Constraint: Acoustic Quartz\n\nUnshielded resonance quartz hums at **432 Hz** whenever brought within fifty meters of seawater.\n\n> *Writer reminder:* Any character smuggling the crates by boat will be detectable by acoustic hydrophones unless lined with lead foil."
          },
          {
            id: "n5",
            title: "5. Confrontation at Pier 9",
            type: "Scene",
            pov: "Elena",
            day: 2,
            status: "Drafting",
            x: 690,
            y: 240,
            content: "## Day 2 — Low Tide\n\nElena cornered the harbor master beside the rusted drydock gates, holding the carbon copy of [[2. The Missing Manifest]].\n\nBefore he could answer, a low metallic hum vibrated through the wet planks beneath their boots—432 Hz, rising from the bilge of the trawler moored below ([[4. Quartz Resonance Rule]])."
          },
          {
            id: "n6",
            title: "6. Marcus Intercepts the Trawler",
            type: "Scene",
            pov: "Marcus",
            day: 2.5,
            status: "Idea",
            x: 1010,
            y: 150,
            content: "## Evening — The Narrows\n\nActing on Elena's radio flare from [[5. Confrontation at Pier 9]], Marcus cuts off the trawler before it reaches open water.\n\n* **Goal:** Recover the crates and uncover who forged Vance's seal."
          }
        ],
        edges: [
          { id: "e1", from: "n1", to: "n3", type: "parallel", label: "Same night" },
          { id: "e2", from: "n2", to: "n3", type: "blocks", label: "Contradicts alibi" },
          { id: "e3", from: "n1", to: "n5", type: "leads", label: "Leads to" },
          { id: "e4", from: "n2", to: "n5", type: "reveals", label: "Proves theft" },
          { id: "e5", from: "n4", to: "n5", type: "reveals", label: "Exposes cargo" },
          { id: "e6", from: "n3", to: "n5", type: "leads", label: "Joins investigation" },
          { id: "e7", from: "n5", to: "n6", type: "leads", label: "Leads to" }
        ]
      };
    }

    let state = createSampleProject();
    let storageBackend = 'IndexedDB';
    let lastSavedBytes = 0;

    let selectedNodeId = null;
    let editingEdgeId = null;
    let editorViewMode = 'split';
    let isEditorExpanded = false;
    let isDrawerOpen = true;
    let isSimulatedLandscape = false;
    let saveTimeout = null;
    let fileHandle = null;
    let passphraseModalMode = 'encrypt';
    let pendingEncryptedEnvelope = null;
    let pendingBackupExport = false;
    let backupCheckTimer = null;
    let draggedSeqNodeId = null;

    // Pointer & Multi-Touch Pinch/Pan/Resize State
    let isPanning = false;
    let panStart = { x: 0, y: 0 };
    let draggingNode = null;
    let dragOffset = { x: 0, y: 0 };
    let connectingFromNodeId = null;
    let isResizingDesktopPane = false;
    let isResizingPortraitPane = false;
    const activePointers = new Map();
    let pinchStartDist = null;
    let pinchStartZoom = 1;
    let pinchMidpoint = null;

    const appShell = document.getElementById('appShell');
    const canvasViewport = document.getElementById('canvas-viewport');
    const canvasWorld = document.getElementById('canvas-world');
    const nodesLayer = document.getElementById('nodes-layer');
    const edgesLayer = document.getElementById('edges-layer');
    const tempConnectionLine = document.getElementById('temp-connection-line');
    const editorDrawer = document.getElementById('editor-drawer');
    const graphPane = document.getElementById('graph-pane');
    const workspaceMain = document.getElementById('workspace-main');

    function clientToAppCoords(clientX, clientY) {
      if (!isSimulatedLandscape) {
        return { x: clientX, y: clientY };
      }
      const screenW = window.innerWidth;
      return {
        x: clientY,
        y: screenW - clientX
      };
    }

    function isPortraitNarrowLayout() {
      return !isSimulatedLandscape && window.innerWidth < 768;
    }

    function screenToWorld(clientX, clientY) {
      const appPt = clientToAppCoords(clientX, clientY);
      const vpRect = canvasViewport.getBoundingClientRect();
      const vpLocalLeft = isSimulatedLandscape ? vpRect.top : vpRect.left;
      const vpLocalTop = isSimulatedLandscape ? (window.innerWidth - vpRect.right) : vpRect.top;

      return {
        x: (appPt.x - vpLocalLeft - state.viewport.x) / state.viewport.zoom,
        y: (appPt.y - vpLocalTop - state.viewport.y) / state.viewport.zoom
      };
    }

    function setPortraitDrawerHeightPct(pct, shouldSave = false) {
      const clamped = Math.min(Math.max(pct, 22), 88);
      state.portraitDrawerPct = Math.round(clamped * 10) / 10;
      document.documentElement.style.setProperty('--portrait-drawer-h', `${state.portraitDrawerPct}%`);
      const pctLabel = document.getElementById('portrait-height-pct');
      if (pctLabel) pctLabel.textContent = `${Math.round(state.portraitDrawerPct)}%`;
      if (shouldSave) scheduleAutoSave();
    }

    function cyclePortraitSnapHeight() {
      const presets = [42, 66, 86];
      const cur = state.portraitDrawerPct || 56;
      const next = presets.find(p => p > cur + 4) || presets[0];
      setPortraitDrawerHeightPct(next, true);
    }

    function toggleRotatedLandscapeMode() {
      isSimulatedLandscape = !isSimulatedLandscape;
      appShell.classList.toggle('rotated-landscape', isSimulatedLandscape);

      const btn = document.getElementById('btnRotateView');
      const label = document.getElementById('rotate-view-label');
      if (isSimulatedLandscape) {
        btn.style.backgroundColor = 'var(--accent-primary)';
        btn.style.color = '#FFFFFF';
        label.textContent = 'Exit 90°';
        isDrawerOpen = true;
        editorDrawer.classList.remove('hidden');
        if (!selectedNodeId && state.nodes.length > 0) {
          selectNode(state.nodes[0].id);
        }
        showToast("90° Landscape mode active — drag center divider to resize");
      } else {
        btn.style.backgroundColor = 'var(--bg-elevated)';
        btn.style.color = 'var(--text-primary)';
        label.textContent = 'Rotate 90°';
        editorDrawer.style.width = '';
        applyResponsiveDrawerDefaults();
        showToast("Returned to standard orientation");
      }

      syncViewportMetrics();
      renderAll();
    }

    let storyDbPromise = null;
    function openStoryDatabase() {
      if (storyDbPromise) return storyDbPromise;
      storyDbPromise = new Promise((resolve, reject) => {
        if (!window.indexedDB) {
          reject(new Error("IndexedDB not supported"));
          return;
        }
        const request = indexedDB.open(IDB_NAME, 2);
        request.onupgradeneeded = (event) => {
          const db = event.target.result;
          if (!db.objectStoreNames.contains(IDB_STORE)) {
            db.createObjectStore(IDB_STORE);
          }
          if (!db.objectStoreNames.contains(IDB_BACKUP_STORE)) {
            db.createObjectStore(IDB_BACKUP_STORE);
          }
        };
        request.onblocked = () => {
          // An older StoryWeaver tab/app window still holds the v1 database open.
          showToast('Storage upgrade waiting: close other StoryWeaver tabs or windows.');
        };
        request.onsuccess = () => {
          const db = request.result;
          db.onversionchange = () => { db.close(); storyDbPromise = null; };
          db.onclose = () => { storyDbPromise = null; };
          resolve(db);
        };
        request.onerror = () => reject(request.error || new Error("IndexedDB open failed"));
      });
      storyDbPromise.catch(() => { storyDbPromise = null; });
      return storyDbPromise;
    }

    async function idbGetProject() {
      const db = await openStoryDatabase();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_STORE, 'readonly');
        const store = tx.objectStore(IDB_STORE);
        const req = store.get(IDB_KEY);
        req.onsuccess = () => resolve(req.result || null);
        req.onerror = () => reject(req.error);
      });
    }

    async function idbPutProject(projectObj) {
      const db = await openStoryDatabase();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_STORE, 'readwrite');
        const store = tx.objectStore(IDB_STORE);
        const req = store.put(projectObj, IDB_KEY);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    const SAFE_ID_RE = /^[A-Za-z0-9_.:-]{1,80}$/;

    // Cleans imported/restored project data so nothing untrusted reaches the DOM as markup.
    function sanitizeGraph(raw, base) {
      const rawNodes = Array.isArray(raw.nodes) ? raw.nodes : base.nodes;
      const rawEdges = Array.isArray(raw.edges) ? raw.edges : base.edges;
      const TYPES = ['Scene', 'Clue', 'Character', 'World'];
      const STATUSES = ['Idea', 'Drafting', 'Revised', 'Locked'];
      const EDGE_TYPES = ['leads', 'reveals', 'blocks', 'parallel'];
      const num = (v, d) => (Number.isFinite(Number(v)) && v !== '' && v !== null ? Number(v) : d);
      const freshId = (p, i) => p + '_' + Date.now().toString(36) + '_' + i + '_' + Math.random().toString(36).slice(2, 6);

      const idMap = new Map();
      const used = new Set();
      const nodes = [];
      rawNodes.forEach((n, i) => {
        if (!n || typeof n !== 'object') return;
        let id = (typeof n.id === 'string' && SAFE_ID_RE.test(n.id)) ? n.id : '';
        if (!id || used.has(id)) id = freshId('n', i);
        used.add(id);
        if (typeof n.id === 'string' && !idMap.has(n.id)) idMap.set(n.id, id);
        nodes.push({
          ...n,
          id,
          title: String(n.title ?? ''),
          type: TYPES.includes(n.type) ? n.type : 'Scene',
          pov: String(n.pov ?? ''),
          day: num(n.day, 1),
          status: STATUSES.includes(n.status) ? n.status : 'Idea',
          x: num(n.x, 0),
          y: num(n.y, 0),
          content: String(n.content ?? '')
        });
      });

      const mapId = v => (typeof v === 'string' ? idMap.get(v) : undefined);
      const usedEdge = new Set();
      const edges = [];
      rawEdges.forEach((e, i) => {
        if (!e || typeof e !== 'object') return;
        const from = mapId(e.from), to = mapId(e.to);
        if (!from || !to) return;
        let id = (typeof e.id === 'string' && SAFE_ID_RE.test(e.id)) ? e.id : '';
        if (!id || usedEdge.has(id)) id = freshId('e', i);
        usedEdge.add(id);
        edges.push({ ...e, id, from, to, type: EDGE_TYPES.includes(e.type) ? e.type : 'leads', label: String(e.label ?? '') });
      });

      const cleanIds = arr => Array.from(new Set((Array.isArray(arr) ? arr : []).map(mapId).filter(Boolean)));
      return { nodes, edges, custom: cleanIds(raw.customNodeOrder), excluded: cleanIds(raw.excludedCompileIds) };
    }

    function normalizeProjectState(raw) {
      const base = createSampleProject();
      const cleaned = sanitizeGraph(raw, base);
      const nodes = cleaned.nodes;
      const existingCustom = cleaned.custom;
      const missingIds = nodes
        .filter(n => !existingCustom.includes(n.id))
        .sort((a, b) => (Number(a.day) || 0) - (Number(b.day) || 0))
        .map(n => n.id);

      return {
        title: raw.title || "Untitled Manuscript",
        updatedAt: raw.updatedAt || new Date().toISOString(),
        filenameTemplate: raw.filenameTemplate || "storyweaver-{{title}}-{{date}}",
        portraitDrawerPct: typeof raw.portraitDrawerPct === 'number' ? raw.portraitDrawerPct : 56,
        compileOrderMode: ['day', 'custom', 'graph'].includes(raw.compileOrderMode) ? raw.compileOrderMode : 'day',
        customNodeOrder: [...existingCustom, ...missingIds],
        excludedCompileIds: cleaned.excluded,
        themeConfig: { ...DEFAULT_THEME_CONFIG, ...(raw.themeConfig || {}) },
        viewport: { x: 60, y: 80, zoom: 1, ...(raw.viewport || {}) },
        nodes,
        edges: cleaned.edges
      };
    }

    function syncCustomNodeOrderWithNodes() {
      const validIds = new Set(state.nodes.map(n => n.id));
      if (!Array.isArray(state.customNodeOrder)) state.customNodeOrder = [];
      state.customNodeOrder = state.customNodeOrder.filter(id => validIds.has(id));
      state.nodes.forEach(n => {
        if (!state.customNodeOrder.includes(n.id)) {
          state.customNodeOrder.push(n.id);
        }
      });
      if (!Array.isArray(state.excludedCompileIds)) state.excludedCompileIds = [];
      state.excludedCompileIds = state.excludedCompileIds.filter(id => validIds.has(id));
    }

    async function loadProjectFromStorage() {
      try {
        let idbData = await idbGetProject();
        const emergency = readEmergencyCopy();
        if (emergency && (!idbData || typeof idbData.updatedAt !== 'string' || emergency.updatedAt > idbData.updatedAt)) {
          idbData = emergency;
          recoveredFromEmergency = true;
        }
        storageBackend = 'IndexedDB';
        if (idbData && Array.isArray(idbData.nodes)) {
          state = normalizeProjectState(idbData);
          if (recoveredFromEmergency) {
            recoveredFromEmergency = false;
            setTimeout(() => showToast('Recovered edits saved just before the app closed'), 900);
          }
          await saveProjectNow(true);
          return;
        }
      } catch (err) {
        console.warn("IndexedDB unavailable, falling back to localStorage:", err);
        storageBackend = 'localStorage';
      }

      for (const key of LEGACY_STORAGE_KEYS) {
        try {
          const legacyRaw = localStorage.getItem(key);
          if (legacyRaw) {
            const parsed = JSON.parse(legacyRaw);
            if (parsed && Array.isArray(parsed.nodes)) {
              state = normalizeProjectState(parsed);
              await saveProjectNow(true);
              showToast(`Migrated existing story into ${storageBackend}`);
              return;
            }
          }
        } catch (e) {
          console.warn("Legacy migration skipped:", e);
        }
      }

      state = createSampleProject();
      await saveProjectNow(true);
    }

    function scheduleAutoSave() {
      unsavedChanges = true;
      state.updatedAt = new Date().toISOString();
      updateSaveIndicator("Saving...", true);
      if (saveTimeout) clearTimeout(saveTimeout);
      saveTimeout = setTimeout(() => {
        saveProjectNow(false);
      }, 300);
    }

    const EMERGENCY_KEY = 'storyweaver_emergency_v1';
    let unsavedChanges = false;
    let recoveredFromEmergency = false;

    // Synchronous last-chance copy: runs when the app is hidden/closed, before async IndexedDB can finish.
    function writeEmergencyCopy() {
      try {
        localStorage.setItem(EMERGENCY_KEY, JSON.stringify(state));
      } catch (e) { /* quota full or blocked: the IndexedDB save below is still attempted */ }
    }

    function readEmergencyCopy() {
      try {
        const raw = localStorage.getItem(EMERGENCY_KEY);
        if (!raw) return null;
        const parsed = JSON.parse(raw);
        return (parsed && Array.isArray(parsed.nodes) && typeof parsed.updatedAt === 'string') ? parsed : null;
      } catch (e) { return null; }
    }

    // Remove the emergency copy only if the save that just finished is at least as new as it.
    function clearEmergencyCopy(savedAt) {
      try {
        const em = readEmergencyCopy();
        if (!em || em.updatedAt <= savedAt) localStorage.removeItem(EMERGENCY_KEY);
      } catch (e) { /* ignore */ }
    }

    function flushPendingSave() {
      if (!unsavedChanges && !saveTimeout) return;
      if (saveTimeout) { clearTimeout(saveTimeout); saveTimeout = null; }
      writeEmergencyCopy();
      saveProjectNow(false);
    }

    async function saveProjectNow(isInitial = false) {
      state.updatedAt = new Date().toISOString();
      const savedAt = state.updatedAt;
      unsavedChanges = false;
      const serialized = JSON.stringify(state);
      lastSavedBytes = new TextEncoder().encode(serialized).length;
      const sizeStr = formatByteSize(lastSavedBytes);
      const timeStr = new Date().toTimeString().slice(0, 5);

      try {
        if (storageBackend === 'IndexedDB') {
          await idbPutProject(state);
          clearEmergencyCopy(savedAt);
        } else {
          localStorage.setItem(LEGACY_STORAGE_KEYS[0], serialized);
        }
        updateSaveIndicator(`Saved · ${sizeStr} · ${timeStr}`, false);
      } catch (err) {
        try {
          localStorage.setItem(LEGACY_STORAGE_KEYS[0], serialized);
          storageBackend = 'localStorage';
          updateSaveIndicator(`Saved · ${sizeStr} · ${timeStr}`, false);
        } catch (lsErr) {
          unsavedChanges = true;
          updateSaveIndicator("Storage full — Export .swenc!", true);
        }
      }

      updateStorageTelemetryUI();
      updateTotalWordCount();
      updateAuditBadge();

      if (!isInitial && fileHandle) {
        try {
          const writable = await fileHandle.createWritable();
          await writable.write(JSON.stringify(state, null, 2));
          await writable.close();
          updateSaveIndicator(`Synced · Disk + ${storageBackend}`, false);
        } catch (fsErr) {
          console.warn("Disk sync interrupted:", fsErr);
        }
      }
    }

    function formatByteSize(bytes) {
      if (bytes < 1024) return `${bytes} B`;
      if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
      return `${(bytes / (1024 * 1024)).toFixed(2)} MB`;
    }

    function updateSaveIndicator(text, isPending = false) {
      const label = document.getElementById('save-status-text');
      const dot = document.querySelector('#save-status-indicator span:first-child');
      label.textContent = text;
      dot.className = isPending
        ? "w-1.5 h-1.5 rounded-full bg-amber-500 inline-block animate-pulse"
        : "w-1.5 h-1.5 rounded-full bg-emerald-500 inline-block";
    }

    const MIN_PASSPHRASE_LENGTH = 10;

    // Returns a message if the passphrase is too weak to encrypt with, or '' if acceptable.
    // (Only used when encrypting; older backups made with short passphrases can still be opened.)
    function getPassphraseWeakness(pass) {
      if (pass.length < MIN_PASSPHRASE_LENGTH) {
        return `Use at least ${MIN_PASSPHRASE_LENGTH} characters. A few random words strung together works well.`;
      }
      if (new Set(pass.toLowerCase()).size < 5) {
        return "That passphrase repeats too few different characters. Try a longer phrase of several words.";
      }
      if (/^(password|passphrase|12345|qwerty|letmein|storyweaver)/i.test(pass)) {
        return "That passphrase is too easy to guess. Try a few unrelated words instead.";
      }
      return '';
    }

    // --- Persistent storage: asks the browser not to auto-clear IndexedDB when space runs low ---
    let storagePersisted = null;

    async function requestPersistentStorage() {
      try {
        if (!navigator.storage || !navigator.storage.persist) { storagePersisted = null; return; }
        storagePersisted = (await navigator.storage.persisted()) || (await navigator.storage.persist());
      } catch (e) {
        storagePersisted = null;
      }
      updateStorageTelemetryUI();
    }

    function updateStorageTelemetryUI() {
      const el = document.getElementById('storage-telemetry-detail');
      if (!el) return;
      const totalWords = state.nodes.reduce((sum, n) => sum + countWords(n.content), 0);
      const protection = storagePersisted === true ? ' · Protected from auto-clear'
        : storagePersisted === false ? ' · Not protected (export backups!)' : '';
      el.textContent = `${storageBackend} (${IDB_NAME}) · ${formatByteSize(lastSavedBytes)} · ${state.nodes.length} nodes · ${totalWords.toLocaleString()} words${protection}`;
    }

    // --- Local recovery snapshots and portable backup settings ---
    const BACKUP_SETTINGS_KEY = 'storyweaver_backup_settings_v1';
    const BACKUP_LAST_SUCCESS_KEY = 'storyweaver_backup_last_success_v1';
    const BACKUP_DEVICE_ID_KEY = 'storyweaver_backup_device_id_v1';
    const BACKUP_NEXT_DUE_KEY = 'storyweaver_backup_next_due_v1';

    function detectDeviceLabel() {
      const ua = navigator.userAgent || '';
      if (/iPad/i.test(ua) || (/Macintosh/i.test(ua) && navigator.maxTouchPoints > 1)) return 'iPad';
      if (/Android/i.test(ua)) return 'Android Phone';
      if (/iPhone/i.test(ua)) return 'iPhone';
      return 'Computer';
    }

    function getBackupDeviceId() {
      let id = localStorage.getItem(BACKUP_DEVICE_ID_KEY);
      if (!id) {
        id = 'device-' + (crypto.randomUUID ? crypto.randomUUID() : Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 10));
        localStorage.setItem(BACKUP_DEVICE_ID_KEY, id);
      }
      return id;
    }

    function getBackupSettings() {
      const defaults = { interval: 60, method: 'json', timing: 'auto_prompt', retention: 10, deviceLabel: detectDeviceLabel() };
      try { return { ...defaults, ...(JSON.parse(localStorage.getItem(BACKUP_SETTINGS_KEY) || '{}')) }; }
      catch (e) { return defaults; }
    }

    function saveBackupSettingsFromUI() {
      const settings = {
        interval: Number(document.getElementById('backup-interval').value) || 60,
        method: document.getElementById('backup-method').value === 'swenc' ? 'swenc' : 'json',
        timing: document.getElementById('backup-timing').value,
        retention: Number(document.getElementById('backup-retention').value) || 10,
        deviceLabel: (document.getElementById('backup-device-label').value.trim() || detectDeviceLabel()).slice(0, 40)
      };
      localStorage.setItem(BACKUP_SETTINGS_KEY, JSON.stringify(settings));
      document.getElementById('backup-device-label').value = settings.deviceLabel;
      if (!localStorage.getItem(BACKUP_NEXT_DUE_KEY)) {
        localStorage.setItem(BACKUP_NEXT_DUE_KEY, String(Date.now() + settings.interval * 60000));
      }
      return settings;
    }

    function initializeBackupSettingsUI() {
      const settings = getBackupSettings();
      document.getElementById('backup-interval').value = String(settings.interval);
      document.getElementById('backup-method').value = settings.method;
      document.getElementById('backup-timing').value = settings.timing;
      document.getElementById('backup-retention').value = String(settings.retention);
      document.getElementById('backup-device-label').value = settings.deviceLabel || detectDeviceLabel();
      if (!localStorage.getItem(BACKUP_NEXT_DUE_KEY)) {
        localStorage.setItem(BACKUP_NEXT_DUE_KEY, String(Date.now() + settings.interval * 60000));
      }
      refreshBackupHealthUI();
    }

    function openBackupDatabase() { return openStoryDatabase(); }

    async function createLocalBackup(reason = 'Scheduled recovery point') {
      const settings = getBackupSettings();
      const createdAt = new Date().toISOString();
      const projectCopy = JSON.parse(JSON.stringify(state));
      const record = {
        id: 'backup-' + Date.now() + '-' + Math.random().toString(36).slice(2, 7),
        createdAt,
        reason,
        deviceId: getBackupDeviceId(),
        deviceLabel: settings.deviceLabel || detectDeviceLabel(),
        projectTitle: state.title || 'Untitled Manuscript',
        projectUpdatedAt: state.updatedAt || createdAt,
        project: projectCopy
      };
      const db = await openBackupDatabase();
      await new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_BACKUP_STORE, 'readwrite');
        const req = tx.objectStore(IDB_BACKUP_STORE).put(record, record.id);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
      await pruneLocalBackups(settings.retention);
      localStorage.setItem(BACKUP_LAST_SUCCESS_KEY, createdAt);
      await refreshBackupHealthUI();
      return record;
    }

    async function getLocalBackups() {
      const db = await openBackupDatabase();
      return new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_BACKUP_STORE, 'readonly');
        const req = tx.objectStore(IDB_BACKUP_STORE).getAll();
        req.onsuccess = () => resolve((req.result || []).sort((a, b) => String(b.createdAt).localeCompare(String(a.createdAt))));
        req.onerror = () => reject(req.error);
      });
    }

    async function pruneLocalBackups(keepCount) {
      const backups = await getLocalBackups();
      const stale = backups.slice(Math.max(1, keepCount));
      if (!stale.length) return;
      const db = await openBackupDatabase();
      await new Promise((resolve, reject) => {
        const tx = db.transaction(IDB_BACKUP_STORE, 'readwrite');
        const store = tx.objectStore(IDB_BACKUP_STORE);
        stale.forEach(item => store.delete(item.id));
        tx.oncomplete = resolve;
        tx.onerror = () => reject(tx.error);
      });
    }

    async function refreshBackupHealthUI() {
      const status = document.getElementById('backup-status');
      if (!status) return;
      try {
        const backups = await getLocalBackups();
        const last = localStorage.getItem(BACKUP_LAST_SUCCESS_KEY);
        status.textContent = backups.length
          ? `${backups.length} local recovery point(s) · Last local snapshot: ${last ? new Date(last).toLocaleString() : 'not recorded'} · A Drive upload is not confirmed by this app` 
          : 'No local recovery points yet. Use Save Backup Now or wait for the selected schedule.';
        const newest = backups[0];
        document.getElementById('backup-last-device').textContent = newest
          ? `Most recent version: ${backupDeviceIcon(newest.deviceLabel)} ${newest.deviceLabel} · ${new Date(newest.createdAt).toLocaleString()}`
          : `This device: ${getBackupSettings().deviceLabel || detectDeviceLabel()}`;
        const select = document.getElementById('backup-restore-select');
        const previous = select.value;
        select.innerHTML = '';
        if (!backups.length) {
          const opt = document.createElement('option'); opt.value = ''; opt.textContent = 'No local recovery points yet'; select.appendChild(opt);
        } else {
          backups.forEach(item => {
            const opt = document.createElement('option'); opt.value = item.id;
            opt.textContent = `${new Date(item.createdAt).toLocaleString()} · ${item.deviceLabel} · ${item.projectTitle}`;
            select.appendChild(opt);
          });
          if (backups.some(b => b.id === previous)) select.value = previous;
        }
      } catch (err) {
        status.textContent = 'Backup storage check failed: ' + (err.message || 'storage unavailable');
      }
    }

    async function testBackupStorage() {
      const status = document.getElementById('backup-status');
      try {
        const backups = await getLocalBackups();
        const test = { id: 'health-test-' + Date.now(), createdAt: new Date().toISOString(), test: true };
        const db = await openBackupDatabase();
        await new Promise((resolve, reject) => {
          const tx = db.transaction(IDB_BACKUP_STORE, 'readwrite');
          const store = tx.objectStore(IDB_BACKUP_STORE);
          const writeReq = store.put(test, test.id);
          writeReq.onsuccess = () => {
            const readReq = store.get(test.id);
            readReq.onsuccess = () => {
              if (!readReq.result || readReq.result.id !== test.id) {
                reject(new Error('Test record could not be read back.'));
                tx.abort();
                return;
              }
              store.delete(test.id);
            };
            readReq.onerror = () => { reject(readReq.error); tx.abort(); };
          };
          writeReq.onerror = () => { reject(writeReq.error); tx.abort(); };
          tx.oncomplete = resolve;
          tx.onerror = () => reject(tx.error);
        });
        status.textContent = `Storage test passed · write/read test succeeded · ${backups.length} recovery point(s) readable · ${new Date().toLocaleTimeString()}`;
      } catch (err) {
        status.textContent = 'Storage test failed: ' + (err.message || 'unknown error');
      }
    }

    function backupDeviceIcon(label) {
      return /ipad|iphone|android|phone|mobile/i.test(label || '') ? '📱' : '💻';
    }

    async function restoreLocalBackup() {
      const id = document.getElementById('backup-restore-select').value;
      if (!id) { showToast('Choose a local recovery point first.'); return; }
      const backups = await getLocalBackups();
      const item = backups.find(b => b.id === id);
      if (!item || !item.project) { showToast('That recovery point could not be read.'); return; }
      const restoreProject = { ...item.project, _storyweaverBackup: { deviceLabel: item.deviceLabel, createdAt: item.createdAt, deviceId: item.deviceId } };
      applyImportedProjectWithTimestampCheck(restoreProject, `local recovery point from ${item.deviceLabel} (${new Date(item.createdAt).toLocaleString()})`);
    }

    async function performPortableBackup(makeLocalSnapshot = true) {
      const settings = saveBackupSettingsFromUI();
      if (makeLocalSnapshot) {
        try { await createLocalBackup('Before portable export'); }
        catch (err) { showToast('Local recovery point failed: ' + (err.message || 'storage unavailable')); }
      }
      if (settings.method === 'swenc') {
        pendingBackupExport = true;
        openPassphraseModal('encrypt');
      } else {
        const exportCopy = JSON.parse(JSON.stringify(state));
        exportCopy._storyweaverBackup = { format: 'storyweaver-portable-backup-v1', createdAt: new Date().toISOString(), deviceId: getBackupDeviceId(), deviceLabel: settings.deviceLabel };
        const filename = resolveFilename('json');
        downloadTextFile(filename, JSON.stringify(exportCopy, null, 2), 'application/json');
        refreshBackupHealthUI();
        showToast(`Backup file prepared: ${filename}. Now save it to Google Drive using Files.`);
      }
    }

    async function checkScheduledBackup() {
      const settings = getBackupSettings();
      if (settings.timing === 'manual') return;
      const due = Number(localStorage.getItem(BACKUP_NEXT_DUE_KEY) || 0);
      if (!due || Date.now() < due) return;
      const busy = ['confirm-modal', 'passphrase-modal'].some(id => { const m = document.getElementById(id); return m && !m.classList.contains('hidden'); });
      if (busy) return; // try again on the next 30s check
      const nextDue = Date.now() + settings.interval * 60000;
      localStorage.setItem(BACKUP_NEXT_DUE_KEY, String(nextDue));
      if (settings.timing === 'auto_silent' || settings.timing === 'auto_prompt') {
        try { await createLocalBackup('Scheduled automatic recovery point'); }
        catch (err) { showToast('Scheduled backup failed. Check browser storage and export a backup.'); return; }
      }
      if (settings.timing === 'auto_prompt' || settings.timing === 'prompt') {
        showConfirm('Backup Reminder', `It is time to make a portable ${settings.method === 'swenc' ? 'encrypted' : 'JSON'} backup. The local recovery point ${settings.timing === 'auto_prompt' ? 'has been saved' : 'has not been saved automatically'}. Prepare a file to save to Google Drive now?`, () => performPortableBackup(settings.timing !== 'auto_prompt'));
      }
    }

    function startBackupScheduler() {
      if (backupCheckTimer) clearInterval(backupCheckTimer);
      backupCheckTimer = setInterval(checkScheduledBackup, 30000);
      checkScheduledBackup();
    }

    function resolveFilename(extension) {
      const tpl = (state.filenameTemplate || 'storyweaver-{{title}}-{{date}}').trim();
      const now = new Date();
      const dateStr = now.toISOString().slice(0, 10);
      const timeStr = now.toTimeString().slice(0, 8).replace(/:/g, '-');
      const safeTitle = (state.title || 'untitled')
        .toLowerCase()
        .replace(/[^a-z0-9]+/g, '-')
        .replace(/^-+|-+$/g, '') || 'untitled';
      const totalWords = state.nodes.reduce((sum, n) => sum + countWords(n.content), 0);

      let resolved = tpl
        .replace(/\{\{\s*title\s*\}\}/gi, safeTitle)
        .replace(/\{\{\s*date\s*\}\}/gi, dateStr)
        .replace(/\{\{\s*time\s*\}\}/gi, timeStr)
        .replace(/\{\{\s*nodes\s*\}\}/gi, String(state.nodes.length))
        .replace(/\{\{\s*words\s*\}\}/gi, String(totalWords));

      resolved = resolved.replace(/[<>:"/\\|?*]+/g, '-').replace(/-+/g, '-').replace(/^-+|-+$/g, '');
      if (!resolved) resolved = `storyweaver-${dateStr}`;
      return `${resolved}.${extension}`;
    }

    function updateFilenameTemplatePreview() {
      const previewEl = document.getElementById('filename-template-preview');
      if (previewEl) {
        previewEl.textContent = resolveFilename('swenc');
      }
    }

    function bytesToBase64(uint8Arr) {
      let binary = '';
      const chunkSize = 0x8000;
      for (let i = 0; i < uint8Arr.length; i += chunkSize) {
        binary += String.fromCharCode.apply(null, uint8Arr.subarray(i, i + chunkSize));
      }
      return btoa(binary);
    }

    function base64ToBytes(base64) {
      const binary = atob(base64);
      const bytes = new Uint8Array(binary.length);
      for (let i = 0; i < binary.length; i++) {
        bytes[i] = binary.charCodeAt(i);
      }
      return bytes;
    }

    async function compressUtf8Bytes(utf8Bytes) {
      if (typeof CompressionStream === 'function') {
        const cs = new CompressionStream('gzip');
        const writer = cs.writable.getWriter();
        writer.write(utf8Bytes);
        writer.close();
        const compressedBuffer = await new Response(cs.readable).arrayBuffer();
        return { bytes: new Uint8Array(compressedBuffer), compressed: true };
      }
      return { bytes: utf8Bytes, compressed: false };
    }

    async function decompressToUtf8Bytes(bytes, isCompressed) {
      if (!isCompressed) return bytes;
      if (typeof DecompressionStream !== 'function') {
        throw new Error("This browser does not support gzip DecompressionStream.");
      }
      const ds = new DecompressionStream('gzip');
      const writer = ds.writable.getWriter();
      writer.write(bytes);
      writer.close();
      const decompressedBuffer = await new Response(ds.readable).arrayBuffer();
      return new Uint8Array(decompressedBuffer);
    }

    async function deriveAesKey(passphrase, saltBytes) {
      const enc = new TextEncoder();
      const keyMaterial = await crypto.subtle.importKey(
        'raw',
        enc.encode(passphrase),
        { name: 'PBKDF2' },
        false,
        ['deriveKey']
      );
      return crypto.subtle.deriveKey(
        {
          name: 'PBKDF2',
          salt: saltBytes,
          iterations: 250000,
          hash: 'SHA-256'
        },
        keyMaterial,
        { name: 'AES-GCM', length: 256 },
        false,
        ['encrypt', 'decrypt']
      );
    }

    async function encryptProjectToEnvelope(projectObj, passphrase) {
      if (!window.crypto || !window.crypto.subtle) {
        throw new Error("Web Crypto API is unavailable in this browser context.");
      }
      const jsonString = JSON.stringify(projectObj);
      const utf8Bytes = new TextEncoder().encode(jsonString);
      const { bytes: payloadBytes, compressed } = await compressUtf8Bytes(utf8Bytes);

      const salt = crypto.getRandomValues(new Uint8Array(16));
      const iv = crypto.getRandomValues(new Uint8Array(12));
      const aesKey = await deriveAesKey(passphrase, salt);

      const cipherBuffer = await crypto.subtle.encrypt(
        { name: 'AES-GCM', iv },
        aesKey,
        payloadBytes
      );

      return {
        format: "storyweaver-encrypted-v1",
        compressed,
        createdAt: new Date().toISOString(),
        salt: bytesToBase64(salt),
        iv: bytesToBase64(iv),
        ciphertext: bytesToBase64(new Uint8Array(cipherBuffer))
      };
    }

    async function decryptEnvelopeToProject(envelope, passphrase) {
      if (!envelope || envelope.format !== "storyweaver-encrypted-v1") {
        throw new Error("Unrecognized .swenc file format.");
      }
      const salt = base64ToBytes(envelope.salt);
      const iv = base64ToBytes(envelope.iv);
      const ciphertext = base64ToBytes(envelope.ciphertext);

      const aesKey = await deriveAesKey(passphrase, salt);
      const plainBuffer = await crypto.subtle.decrypt(
        { name: 'AES-GCM', iv },
        aesKey,
        ciphertext
      );

      const utf8Bytes = await decompressToUtf8Bytes(new Uint8Array(plainBuffer), Boolean(envelope.compressed));
      const jsonString = new TextDecoder().decode(utf8Bytes);
      const parsed = JSON.parse(jsonString);
      if (!parsed || !Array.isArray(parsed.nodes)) {
        throw new Error("Decrypted data is not a valid StoryWeaver project.");
      }
      return parsed;
    }

    function openPassphraseModal(mode, envelope = null) {
      passphraseModalMode = mode;
      pendingEncryptedEnvelope = envelope;
      const modal = document.getElementById('passphrase-modal');
      const titleEl = document.getElementById('passphrase-modal-title');
      const descEl = document.getElementById('passphrase-modal-desc');
      const confirmWrap = document.getElementById('passphrase-confirm-wrap');
      const submitBtn = document.getElementById('btn-submit-passphrase');
      const errEl = document.getElementById('passphrase-error');
      const p1 = document.getElementById('passphrase-input');
      const p2 = document.getElementById('passphrase-confirm-input');

      p1.value = '';
      p2.value = '';
      errEl.classList.add('hidden');

      if (mode === 'encrypt') {
        titleEl.textContent = "Encrypt Snapshot (.swenc)";
        descEl.textContent = "Compresses your manuscript & graph with Gzip and encrypts it with AES-GCM (256-bit) for safe cloud drive storage.";
        confirmWrap.classList.remove('hidden');
        submitBtn.textContent = "Encrypt & Download";
      } else {
        titleEl.textContent = "Decrypt Snapshot (.swenc)";
        descEl.textContent = "Enter the passphrase used when this encrypted StoryWeaver snapshot was created.";
        confirmWrap.classList.add('hidden');
        submitBtn.textContent = "Decrypt & Restore";
      }

      modal.classList.remove('hidden');
      setTimeout(() => p1.focus(), 40);
    }

    function hslToHex(h, s, l) {
      s /= 100;
      l /= 100;
      const k = n => (n + h / 30) % 12;
      const a = s * Math.min(l, 1 - l);
      const f = n => l - a * Math.max(-1, Math.min(k(n) - 3, Math.min(9 - k(n), 1)));
      const toHex = x => Math.round(x * 255).toString(16).padStart(2, '0');
      return `#${toHex(f(0))}${toHex(f(8))}${toHex(f(4))}`.toUpperCase();
    }

    function hexToRgb(hex) {
      const clean = hex.replace('#', '');
      const full = clean.length === 3 ? clean.split('').map(c => c + c).join('') : clean;
      const num = parseInt(full, 16);
      return { r: (num >> 16) & 255, g: (num >> 8) & 255, b: num & 255 };
    }

    function hexToHsl(hex) {
      const { r: r255, g: g255, b: b255 } = hexToRgb(hex);
      const r = r255 / 255, g = g255 / 255, b = b255 / 255;
      const max = Math.max(r, g, b), min = Math.min(r, g, b);
      let h = 0, s = 0, l = (max + min) / 2;
      if (max !== min) {
        const d = max - min;
        s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
        switch (max) {
          case r: h = (g - b) / d + (g < b ? 6 : 0); break;
          case g: h = (b - r) / d + 2; break;
          case b: h = (r - g) / d + 4; break;
        }
        h /= 6;
      }
      return { h: Math.round(h * 360), s: Math.round(s * 100), l: Math.round(l * 100) };
    }

    function relativeLuminance(hex) {
      const { r, g, b } = hexToRgb(hex);
      const srgb = [r, g, b].map(v => {
        const c = v / 255;
        return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
      });
      return 0.2126 * srgb[0] + 0.7152 * srgb[1] + 0.0722 * srgb[2];
    }

    function getWcagContrastRatio(hex1, hex2) {
      const l1 = relativeLuminance(hex1);
      const l2 = relativeLuminance(hex2);
      const lighter = Math.max(l1, l2);
      const darker = Math.min(l1, l2);
      return (lighter + 0.05) / (darker + 0.05);
    }

    function mixHexColors(hex1, hex2, weight) {
      const c1 = hexToRgb(hex1);
      const c2 = hexToRgb(hex2);
      const r = Math.round(c1.r * weight + c2.r * (1 - weight));
      const g = Math.round(c1.g * weight + c2.g * (1 - weight));
      const b = Math.round(c1.b * weight + c2.b * (1 - weight));
      return `#${[r, g, b].map(v => v.toString(16).padStart(2, '0')).join('')}`.toUpperCase();
    }

    function applyThemeConfig(shouldSave = false) {
      const cfg = state.themeConfig || DEFAULT_THEME_CONFIG;
      const isLight = cfg.bgLight >= 52;

      const bgApp = hslToHex(cfg.bgHue, cfg.bgSat, cfg.bgLight);
      const bgSurface = isLight
        ? hslToHex(cfg.bgHue, Math.max(4, cfg.bgSat - 6), Math.min(99, cfg.bgLight + 3))
        : hslToHex(cfg.bgHue, Math.max(4, cfg.bgSat - 2), Math.min(24, cfg.bgLight + 4));
      const bgElevated = isLight
        ? hslToHex(cfg.bgHue, Math.max(0, cfg.bgSat - 10), Math.min(100, cfg.bgLight + 5))
        : hslToHex(cfg.bgHue, Math.max(4, cfg.bgSat - 2), Math.min(30, cfg.bgLight + 8));
      const bgMuted = isLight
        ? hslToHex(cfg.bgHue, cfg.bgSat, Math.max(12, cfg.bgLight - 5))
        : hslToHex(cfg.bgHue, cfg.bgSat, Math.min(35, cfg.bgLight + 12));
      const borderSubtle = isLight
        ? hslToHex(cfg.bgHue, Math.min(40, cfg.bgSat + 4), Math.max(15, cfg.bgLight - 12))
        : hslToHex(cfg.bgHue, Math.min(40, cfg.bgSat + 4), Math.min(45, cfg.bgLight + 17));
      const borderStrong = isLight
        ? hslToHex(cfg.bgHue, Math.min(45, cfg.bgSat + 6), Math.max(20, cfg.bgLight - 24))
        : hslToHex(cfg.bgHue, Math.min(45, cfg.bgSat + 6), Math.min(55, cfg.bgLight + 28));
      const gridDot = isLight
        ? hslToHex(cfg.bgHue, Math.min(35, cfg.bgSat + 4), Math.max(18, cfg.bgLight - 17))
        : hslToHex(cfg.bgHue, Math.min(35, cfg.bgSat + 4), Math.min(42, cfg.bgLight + 15));

      const textPrimary = cfg.textMode === 'custom'
        ? cfg.customTextHex
        : (isLight ? hslToHex(cfg.bgHue, 14, 12) : hslToHex(cfg.bgHue, 12, 92));

      const strength = (cfg.mutedStrength || 65) / 100;
      const textSecondary = mixHexColors(textPrimary, bgElevated, strength);
      const textMuted = mixHexColors(textPrimary, bgElevated, Math.max(0.28, strength - 0.22));

      const accentRgb = hexToRgb(cfg.accentHex);
      const accentSoft = `rgba(${accentRgb.r}, ${accentRgb.g}, ${accentRgb.b}, ${isLight ? 0.14 : 0.22})`;

      const root = document.documentElement;
      root.style.setProperty('--bg-app', bgApp);
      root.style.setProperty('--bg-surface', bgSurface);
      root.style.setProperty('--bg-elevated', bgElevated);
      root.style.setProperty('--bg-muted', bgMuted);
      root.style.setProperty('--border-subtle', borderSubtle);
      root.style.setProperty('--border-strong', borderStrong);
      root.style.setProperty('--grid-dot', gridDot);
      root.style.setProperty('--text-primary', textPrimary);
      root.style.setProperty('--text-secondary', textSecondary);
      root.style.setProperty('--text-muted', textMuted);
      root.style.setProperty('--accent-primary', cfg.accentHex);
      root.style.setProperty('--accent-soft', accentSoft);
      root.style.setProperty('--edge-leads', cfg.accentHex);

      const swatch = document.getElementById('color-swatch-preview');
      if (swatch) swatch.style.backgroundColor = cfg.accentHex;

      document.getElementById('slider-bg-hue').value = cfg.bgHue;
      document.getElementById('slider-bg-sat').value = cfg.bgSat;
      document.getElementById('slider-bg-light').value = cfg.bgLight;
      document.getElementById('val-bg-hue').textContent = `${cfg.bgHue}°`;
      document.getElementById('val-bg-sat').textContent = `${cfg.bgSat}%`;
      document.getElementById('val-bg-light').textContent = `${cfg.bgLight}%`;
      document.getElementById('bg-hsl-readout').textContent = `H ${cfg.bgHue}° · S ${cfg.bgSat}% · L ${cfg.bgLight}%`;

      document.getElementById('slider-bg-sat').style.background =
        `linear-gradient(to right, ${hslToHex(cfg.bgHue, 0, cfg.bgLight)}, ${hslToHex(cfg.bgHue, 65, cfg.bgLight)})`;
      document.getElementById('slider-bg-light').style.background =
        `linear-gradient(to right, ${hslToHex(cfg.bgHue, cfg.bgSat, 6)}, ${hslToHex(cfg.bgHue, cfg.bgSat, 50)}, ${hslToHex(cfg.bgHue, cfg.bgSat, 97)})`;

      document.getElementById('picker-accent-color').value = cfg.accentHex;
      document.getElementById('slider-accent-hue').value = cfg.accentHue;
      document.getElementById('val-accent-hue').textContent = `${cfg.accentHue}°`;

      document.getElementById('picker-text-color').value = textPrimary;
      document.getElementById('slider-muted-strength').value = cfg.mutedStrength || 65;
      document.getElementById('val-muted-strength').textContent = `${cfg.mutedStrength || 65}%`;

      const ratio = getWcagContrastRatio(textPrimary, bgElevated);
      const badge = document.getElementById('wcag-contrast-badge');
      if (ratio >= 7) {
        badge.textContent = `Contrast ${ratio.toFixed(1)}:1 (AAA)`;
        badge.className = "px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-500/15 text-emerald-500";
      } else if (ratio >= 4.5) {
        badge.textContent = `Contrast ${ratio.toFixed(1)}:1 (AA)`;
        badge.className = "px-2 py-0.5 rounded-full text-[10px] font-semibold bg-sky-500/15 text-sky-400";
      } else {
        badge.textContent = `Low Contrast ${ratio.toFixed(1)}:1`;
        badge.className = "px-2 py-0.5 rounded-full text-[10px] font-semibold bg-amber-500/20 text-amber-400";
      }

      if (shouldSave) scheduleAutoSave();
    }

    function syncViewportMetrics() {
      const vv = window.visualViewport;
      const height = vv ? vv.height : window.innerHeight;
      const width = vv ? vv.width : window.innerWidth;
      document.documentElement.style.setProperty('--app-height', `${Math.round(height)}px`);
      document.documentElement.style.setProperty('--app-width', `${Math.round(width)}px`);
    }

    async function init() {
      syncViewportMetrics();
      await loadProjectFromStorage();
      requestPersistentStorage();
      // Some browsers only grant persistence after user interaction; retry once on first tap.
      window.addEventListener('pointerdown', () => { if (storagePersisted !== true) requestPersistentStorage(); }, { once: true });
      document.getElementById('project-title-input').value = state.title || "Untitled Manuscript";
      document.getElementById('filename-template-input').value = state.filenameTemplate || "storyweaver-{{title}}-{{date}}";
      setPortraitDrawerHeightPct(state.portraitDrawerPct || 56, false);
      updateFilenameTemplatePreview();
      applyThemeConfig(false);

      bindEvents();
      initializeBackupSettingsUI();
      startBackupScheduler();
      applyResponsiveDrawerDefaults();
      applyViewportTransform();
      renderAll();

      if (state.nodes.length > 0 && !isPortraitNarrowLayout()) {
        selectNode(state.nodes[0].id);
      } else {
        updateEditorDrawer();
      }
      updateAuditBadge();
    }

    function applyResponsiveDrawerDefaults() {
      if (isPortraitNarrowLayout()) {
        if (editorViewMode === 'split') setEditorViewMode('write');
        isDrawerOpen = Boolean(selectedNodeId);
        editorDrawer.classList.toggle('hidden', !isDrawerOpen);
      } else {
        isDrawerOpen = true;
        editorDrawer.classList.remove('hidden');
        if (editorViewMode === 'write' && window.innerWidth >= 768) {
          setEditorViewMode('split');
        }
      }
    }

    function isFullscreenActive() {
      return Boolean(document.fullscreenElement || document.webkitFullscreenElement);
    }

    function updateFullscreenButtonUI() {
      const active = isFullscreenActive();
      document.getElementById('icon-fs-enter').classList.toggle('hidden', active);
      document.getElementById('icon-fs-exit').classList.toggle('hidden', !active);
    }

    async function toggleFullscreenMode() {
      try {
        if (isFullscreenActive()) {
          if (document.exitFullscreen) await document.exitFullscreen();
          else if (document.webkitExitFullscreen) await document.webkitExitFullscreen();
          return;
        }
        const rootEl = document.documentElement;
        if (rootEl.requestFullscreen) {
          await rootEl.requestFullscreen({ navigationUI: 'hide' });
        } else if (rootEl.webkitRequestFullscreen) {
          await rootEl.webkitRequestFullscreen();
        } else {
          document.getElementById('fullscreen-guide-modal').classList.remove('hidden');
        }
      } catch (err) {
        document.getElementById('fullscreen-guide-modal').classList.remove('hidden');
      }
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById('toast-banner');
      el.textContent = msg;
      el.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => el.classList.add('hidden'), 2800);
    }

    function showConfirm(title, message, onConfirm) {
      const modal = document.getElementById('confirm-modal');
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      modal.classList.remove('hidden');

      const cleanup = () => {
        modal.classList.add('hidden');
        okBtn.onclick = null;
        cancelBtn.onclick = null;
      };
      const okBtn = document.getElementById('btn-confirm-ok');
      const cancelBtn = document.getElementById('btn-confirm-cancel');
      okBtn.onclick = () => { cleanup(); onConfirm(); };
      cancelBtn.onclick = cleanup;
    }

    function applyViewportTransform() {
      const { x, y, zoom } = state.viewport;
      canvasWorld.style.transform = `translate(${x}px, ${y}px) scale(${zoom})`;
      canvasViewport.style.backgroundPosition = `${x}px ${y}px`;
      canvasViewport.style.backgroundSize = `${24 * zoom}px ${24 * zoom}px`;
      document.getElementById('zoom-level-text').textContent = `${Math.round(zoom * 100)}%`;
    }

    function panToNode(nodeId) {
      const node = state.nodes.find(n => n.id === nodeId);
      if (!node) return;
      const vpRect = canvasViewport.getBoundingClientRect();
      const vpW = isSimulatedLandscape ? vpRect.height : vpRect.width;
      const vpH = isSimulatedLandscape ? vpRect.width : vpRect.height;
      const cardW = isPortraitNarrowLayout() ? 214 : 248;
      state.viewport.x = vpW / 2 - (node.x + cardW / 2) * state.viewport.zoom;
      state.viewport.y = vpH / 2 - (node.y + 65) * state.viewport.zoom;
      applyViewportTransform();
      scheduleAutoSave();
    }

    function createNode(x, y, overrides = {}) {
      const id = 'n_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6);
      const maxDay = state.nodes.reduce((max, n) => Math.max(max, Number(n.day) || 1), 1);
      const newNode = {
        id,
        title: overrides.title || `Scene ${state.nodes.length + 1}`,
        type: overrides.type || 'Scene',
        pov: overrides.pov || '',
        day: overrides.day !== undefined ? overrides.day : maxDay,
        status: overrides.status || 'Idea',
        x: Math.round(x),
        y: Math.round(y),
        content: overrides.content || ''
      };
      state.nodes.push(newNode);
      syncCustomNodeOrderWithNodes();
      renderAll();
      selectNode(id);
      scheduleAutoSave();
      return newNode;
    }

    function deleteNode(nodeId) {
      state.nodes = state.nodes.filter(n => n.id !== nodeId);
      state.edges = state.edges.filter(e => e.from !== nodeId && e.to !== nodeId);
      syncCustomNodeOrderWithNodes();
      if (selectedNodeId === nodeId) {
        selectedNodeId = isPortraitNarrowLayout() ? null : (state.nodes[0]?.id || null);
      }
      renderAll();
      updateEditorDrawer();
      scheduleAutoSave();
      showToast("Node deleted");
    }

    function createEdge(fromId, toId, type = 'leads', label = '') {
      if (fromId === toId) return;
      if (state.edges.some(e => e.from === fromId && e.to === toId)) {
        showToast("Nodes are already linked");
        return;
      }
      const defaultLabels = { leads: 'Leads to', reveals: 'Reveals to', blocks: 'Blocks', parallel: 'Parallel' };
      state.edges.push({
        id: 'e_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
        from: fromId,
        to: toId,
        type,
        label: label || defaultLabels[type] || 'Leads to'
      });
      renderEdges();
      updateEditorConnectionsBar();
      scheduleAutoSave();
    }

    function getFilteredNodeIds() {
      const search = document.getElementById('filter-search').value.trim().toLowerCase();
      const pov = document.getElementById('filter-pov').value;
      const dayVal = document.getElementById('filter-day').value;

      const isFiltering = search !== '' || pov !== 'ALL' || dayVal !== 'ALL';
      document.getElementById('btn-clear-filters').classList.toggle('hidden', !isFiltering);
      if (!isFiltering) return null;

      const matched = new Set();
      state.nodes.forEach(n => {
        const matchSearch = !search || n.title.toLowerCase().includes(search) || (n.content && n.content.toLowerCase().includes(search));
        const matchPov = pov === 'ALL' || (n.pov || 'Unassigned') === pov;
        const matchDay = dayVal === 'ALL' || String(n.day ?? 1) === dayVal;
        if (matchSearch && matchPov && matchDay) matched.add(n.id);
      });
      return matched;
    }

    function refreshFilterDropdowns() {
      const povSelect = document.getElementById('filter-pov');
      const daySelect = document.getElementById('filter-day');
      const datalist = document.getElementById('pov-suggestions');

      const curPov = povSelect.value;
      const curDay = daySelect.value;

      const povs = Array.from(new Set(state.nodes.map(n => (n.pov || '').trim()).filter(Boolean))).sort();
      povSelect.innerHTML = `<option value="ALL">All POVs (${povs.length})</option>` +
        povs.map(p => `<option value="${escapeHtml(p)}">${escapeHtml(p)}</option>`).join('');
      if (povs.includes(curPov)) povSelect.value = curPov;
      datalist.innerHTML = povs.map(p => `<option value="${escapeHtml(p)}">`).join('');

      const days = Array.from(new Set(state.nodes.map(n => String(n.day ?? 1)))).sort((a, b) => Number(a) - Number(b));
      daySelect.innerHTML = `<option value="ALL">All Days</option>` +
        days.map(d => `<option value="${escapeHtml(d)}">Day ${escapeHtml(d)}</option>`).join('');
      if (days.includes(curDay)) daySelect.value = curDay;
    }

    function renderAll() {
      refreshFilterDropdowns();
      renderNodes();
      renderEdges();
      updateTotalWordCount();
    }

    function renderNodes() {
      const matchedIds = getFilteredNodeIds();
      nodesLayer.innerHTML = '';

      const typeBadgeColors = {
        Scene: 'background: var(--accent-soft); color: var(--accent-primary);',
        Clue: 'background: rgba(14, 116, 144, 0.16); color: var(--edge-reveals);',
        Character: 'background: rgba(124, 58, 237, 0.16); color: #8B5CF6;',
        World: 'background: rgba(180, 83, 9, 0.16); color: var(--edge-parallel);'
      };

      const statusDots = {
        Idea: '#9CA3AF',
        Drafting: '#F59E0B',
        Revised: '#0EA5E9',
        Locked: '#10B981'
      };

      state.nodes.forEach(node => {
        const el = document.createElement('div');
        const isSelected = node.id === selectedNodeId;
        const isDimmed = matchedIds !== null && !matchedIds.has(node.id);
        el.className = `story-node p-3 ${isSelected ? 'selected' : ''} ${isDimmed ? 'dimmed' : ''}`;
        el.style.left = `${node.x}px`;
        el.style.top = `${node.y}px`;
        el.dataset.nodeId = node.id;

        const words = countWords(node.content);
        const excerpt = (node.content || '').replace(/[#>*_`\[\]]/g, '').trim().slice(0, 74);

        el.innerHTML = `
          <div class="port-handle port-in absolute -left-[8px] top-1/2 -translate-y-1/2" title="Drop link here"></div>
          <div class="port-handle port-out absolute -right-[8px] top-1/2 -translate-y-1/2" title="Drag to connect to another beat"></div>

          <div class="flex items-center justify-between gap-1.5 mb-1.5">
            <span class="text-[10px] font-semibold uppercase tracking-wider px-1.5 py-0.5 rounded" style="${typeBadgeColors[node.type] || typeBadgeColors.Scene}">
              ${escapeHtml(node.type)}
            </span>
            <div class="flex items-center gap-1.5 text-[10px] font-mono-code" style="color: var(--text-muted);">
              <span>Day ${escapeHtml(node.day ?? 1)}</span>
              <span class="w-2 h-2 rounded-full inline-block" style="background: ${statusDots[node.status] || '#9CA3AF'};" title="Status: ${escapeHtml(node.status)}"></span>
            </div>
          </div>

          <div class="font-semibold text-xs sm:text-[13px] leading-snug mb-1 line-clamp-2" style="color: var(--text-primary);">
            ${escapeHtml(node.title || 'Untitled Beat')}
          </div>

          <p class="text-[11px] leading-relaxed line-clamp-2 mb-2 min-h-[28px]" style="color: var(--text-secondary);">
            ${escapeHtml(excerpt || 'Empty draft — tap to write...')}
          </p>

          <div class="flex items-center justify-between pt-1.5 text-[10px]" style="border-top: 1px solid var(--border-subtle); color: var(--text-muted);">
            <span class="font-medium truncate max-w-[130px]" style="color: var(--text-primary);">
              ${node.pov ? 'POV: ' + escapeHtml(node.pov) : 'No POV'}
            </span>
            <span>${words}w</span>
          </div>
        `;

        el.addEventListener('pointerdown', (e) => {
          if (e.target.classList.contains('port-out')) {
            e.stopPropagation();
            startConnecting(node.id, e);
            return;
          }
          if (e.target.classList.contains('port-in')) {
            e.stopPropagation();
            return;
          }
          e.stopPropagation();
          selectNode(node.id);
          const worldPt = screenToWorld(e.clientX, e.clientY);
          draggingNode = node;
          dragOffset = { x: worldPt.x - node.x, y: worldPt.y - node.y };
          el.setPointerCapture(e.pointerId);
        });

        el.addEventListener('pointermove', (e) => {
          if (draggingNode && draggingNode.id === node.id) {
            const worldPt = screenToWorld(e.clientX, e.clientY);
            node.x = Math.round(worldPt.x - dragOffset.x);
            node.y = Math.round(worldPt.y - dragOffset.y);
            el.style.left = `${node.x}px`;
            el.style.top = `${node.y}px`;
            renderEdges();
          }
        });

        el.addEventListener('pointerup', () => {
          if (draggingNode && draggingNode.id === node.id) {
            draggingNode = null;
            scheduleAutoSave();
          }
        });

        nodesLayer.appendChild(el);
      });
    }

    function getCurrentCardWidth() {
      if (isSimulatedLandscape) return 218;
      if (isPortraitNarrowLayout()) return 214;
      if (window.innerWidth >= 1440) return 268;
      return 248;
    }

    function renderEdges() {
      const matchedIds = getFilteredNodeIds();
      edgesLayer.innerHTML = '';

      const nodeMap = new Map(state.nodes.map(n => [n.id, n]));
      const edgeStyles = {
        leads: { color: 'var(--edge-leads)', dash: 'none', marker: 'url(#arrow-leads)' },
        reveals: { color: 'var(--edge-reveals)', dash: '6,4', marker: 'url(#arrow-reveals)' },
        blocks: { color: 'var(--edge-blocks)', dash: '6,4', marker: 'url(#arrow-blocks)' },
        parallel: { color: 'var(--edge-parallel)', dash: '2,5', marker: 'url(#arrow-parallel)' }
      };

      const cardW = getCurrentCardWidth();
      const cardH = 128;

      state.edges.forEach(edge => {
        const fromNode = nodeMap.get(edge.from);
        const toNode = nodeMap.get(edge.to);
        if (!fromNode || !toNode) return;

        const x1 = fromNode.x + cardW;
        const y1 = fromNode.y + cardH / 2;
        const x2 = toNode.x;
        const y2 = toNode.y + cardH / 2;

        const dx = Math.max(Math.abs(x2 - x1) * 0.5, 55);
        const pathData = `M ${x1} ${y1} C ${x1 + dx} ${y1}, ${x2 - dx} ${y2}, ${x2} ${y2}`;
        const style = edgeStyles[edge.type] || edgeStyles.leads;
        const isDimmed = matchedIds !== null && (!matchedIds.has(edge.from) && !matchedIds.has(edge.to));

        const g = document.createElementNS('http://www.w3.org/2000/svg', 'g');
        g.setAttribute('class', `edge-group ${isDimmed ? 'dimmed' : ''}`);

        const hitPath = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        hitPath.setAttribute('d', pathData);
        hitPath.setAttribute('class', 'edge-hit-area');

        const visiblePath = document.createElementNS('http://www.w3.org/2000/svg', 'path');
        visiblePath.setAttribute('d', pathData);
        visiblePath.setAttribute('class', 'edge-path');
        visiblePath.setAttribute('stroke', style.color);
        if (style.dash !== 'none') visiblePath.setAttribute('stroke-dasharray', style.dash);
        visiblePath.setAttribute('marker-end', style.marker);

        g.appendChild(hitPath);
        g.appendChild(visiblePath);

        const midX = (x1 + x2) / 2;
        const midY = (y1 + y2) / 2;
        const fo = document.createElementNS('http://www.w3.org/2000/svg', 'foreignObject');
        fo.setAttribute('x', midX - 65);
        fo.setAttribute('y', midY - 12);
        fo.setAttribute('width', '130');
        fo.setAttribute('height', '24');
        fo.innerHTML = `
          <div xmlns="http://www.w3.org/1999/xhtml" class="w-full h-full flex items-center justify-center">
            <span style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle); color: ${style.color};"
              class="edge-label-pill px-2 py-0.5 rounded-full text-[10px] font-medium shadow-sm truncate max-w-[126px]">
              ${escapeHtml(edge.label || edge.type)}
            </span>
          </div>
        `;
        g.appendChild(fo);

        g.addEventListener('click', (e) => {
          e.stopPropagation();
          openEdgeModal(edge.id);
        });

        edgesLayer.appendChild(g);
      });
    }

    function startConnecting(fromNodeId, e) {
      connectingFromNodeId = fromNodeId;
      tempConnectionLine.classList.remove('hidden');
      updateTempConnectionLine(e.clientX, e.clientY);
    }

    function updateTempConnectionLine(clientX, clientY) {
      const fromNode = state.nodes.find(n => n.id === connectingFromNodeId);
      if (!fromNode) return;
      const target = screenToWorld(clientX, clientY);
      const cardW = getCurrentCardWidth();
      const x1 = fromNode.x + cardW;
      const y1 = fromNode.y + 64;
      const dx = Math.max(Math.abs(target.x - x1) * 0.45, 40);
      tempConnectionLine.setAttribute('d', `M ${x1} ${y1} C ${x1 + dx} ${y1}, ${target.x - dx} ${target.y}, ${target.x} ${target.y}`);
    }

    function selectNode(nodeId) {
      selectedNodeId = nodeId;
      if (!isDrawerOpen) {
        isDrawerOpen = true;
        editorDrawer.classList.remove('hidden');
      }
      renderNodes();
      updateEditorDrawer();
    }

    function updateEditorDrawer() {
      const emptyEl = document.getElementById('drawer-empty-state');
      const activeEl = document.getElementById('drawer-active-editor');
      const node = state.nodes.find(n => n.id === selectedNodeId);

      if (!node) {
        emptyEl.classList.remove('hidden');
        activeEl.classList.add('hidden');
        return;
      }

      emptyEl.classList.add('hidden');
      activeEl.classList.remove('hidden');

      document.getElementById('node-title-input').value = node.title || '';
      document.getElementById('node-type-select').value = node.type || 'Scene';
      document.getElementById('node-pov-input').value = node.pov || '';
      document.getElementById('node-day-input').value = node.day ?? 1;
      document.getElementById('node-status-select').value = node.status || 'Idea';
      document.getElementById('markdown-textarea').value = node.content || '';

      updateEditorConnectionsBar();
      updateMarkdownStatsAndPreview();
    }

    function updateEditorConnectionsBar() {
      const bar = document.getElementById('node-connections-bar');
      if (!selectedNodeId) return;
      const nodeMap = new Map(state.nodes.map(n => [n.id, n]));
      const incoming = state.edges.filter(e => e.to === selectedNodeId);
      const outgoing = state.edges.filter(e => e.from === selectedNodeId);

      if (incoming.length === 0 && outgoing.length === 0) {
        bar.innerHTML = `<span style="color: var(--text-muted);">No links yet — drag the right port dot on the graph to connect beats.</span>`;
        return;
      }

      let html = '';
      incoming.forEach(e => {
        const src = nodeMap.get(e.from);
        if (!src) return;
        html += `<button type="button" data-jump-node="${escapeHtml(src.id)}"
          style="background-color: var(--bg-app); border: 1px solid var(--border-subtle); color: var(--text-secondary);"
          class="px-2 py-0.5 rounded-md truncate max-w-[165px]" title="Incoming: ${escapeHtml(e.label)}">
          ← ${escapeHtml(src.title)}
        </button>`;
      });
      outgoing.forEach(e => {
        const dst = nodeMap.get(e.to);
        if (!dst) return;
        html += `<button type="button" data-jump-node="${escapeHtml(dst.id)}"
          style="background-color: var(--accent-soft); color: var(--accent-primary);"
          class="px-2 py-0.5 rounded-md truncate max-w-[165px]" title="Outgoing: ${escapeHtml(e.label)}">
          → ${escapeHtml(dst.title)}
        </button>`;
      });

      bar.innerHTML = html;
      bar.querySelectorAll('[data-jump-node]').forEach(btn => {
        btn.addEventListener('click', () => {
          const targetId = btn.getAttribute('data-jump-node');
          selectNode(targetId);
          panToNode(targetId);
        });
      });
    }

    function parseMarkdownToHtml(mdText) {
      if (!mdText.trim()) {
        return `<p style="color: var(--text-muted); font-style: italic;">Nothing drafted yet. Start typing in the editor...</p>`;
      }

      const titleToNodeMap = new Map(state.nodes.map(n => [n.title.trim().toLowerCase(), n]));
      let html = escapeHtml(mdText);

      html = html.replace(/^(?:---|\*\*\*)\s*$/gm, '<hr />');
      html = html.replace(/^###\s+(.+)$/gm, '<h3>$1</h3>');
      html = html.replace(/^##\s+(.+)$/gm, '<h2>$1</h2>');
      html = html.replace(/^#\s+(.+)$/gm, '<h1>$1</h1>');
      html = html.replace(/^&gt;\s+(.+)$/gm, '<blockquote>$1</blockquote>');
      html = html.replace(/^\*\s+(.+)$/gm, '<li>$1</li>');
      html = html.replace(/^-\s+(.+)$/gm, '<li>$1</li>');
      html = html.replace(/(<li>.*<\/li>\n?)+/g, match => `<ul>${match}</ul>`);
      html = html.replace(/\*\*(.+?)\*\*/g, '<strong>$1</strong>');
      html = html.replace(/\*(.+?)\*/g, '<em>$1</em>');
      html = html.replace(/`(.+?)`/g, '<code>$1</code>');

      html = html.replace(/\[\[([^\]]+)\]\]/g, (_, rawTitle) => {
        const lookup = rawTitle.trim().toLowerCase();
        const targetNode = titleToNodeMap.get(lookup);
        if (targetNode) {
          return `<button type="button" class="wiki-link-chip" data-wikilink-id="${escapeHtml(targetNode.id)}" title="Jump to node: ${escapeHtml(targetNode.title)}">↗ ${escapeHtml(targetNode.title)}</button>`;
        }
        return `<span class="wiki-link-chip wiki-link-missing" title="No node found with this exact title">? ${escapeHtml(rawTitle)}</span>`;
      });

      const blocks = html.split(/\n{2,}/);
      return blocks.map(block => {
        const trimmed = block.trim();
        if (!trimmed) return '';
        if (/^<(h1|h2|h3|ul|blockquote|hr)/.test(trimmed)) return trimmed;
        return `<p>${trimmed.replace(/\n/g, '<br />')}</p>`;
      }).join('\n');
    }

    function updateMarkdownStatsAndPreview() {
      const textarea = document.getElementById('markdown-textarea');
      const preview = document.getElementById('markdown-preview-pane');
      const text = textarea.value || '';

      const words = countWords(text);
      const mins = Math.max(1, Math.round(words / 225));
      document.getElementById('node-word-count').textContent = `${words} word${words === 1 ? '' : 's'}`;
      document.getElementById('node-read-time').textContent = words === 0 ? '0 min read' : `~${mins} min read`;

      if (editorViewMode !== 'write') {
        preview.innerHTML = parseMarkdownToHtml(text);
        preview.querySelectorAll('[data-wikilink-id]').forEach(chip => {
          chip.addEventListener('click', () => {
            const id = chip.getAttribute('data-wikilink-id');
            selectNode(id);
            panToNode(id);
          });
        });
      }
    }

    function setEditorViewMode(mode) {
      editorViewMode = mode;
      const container = document.getElementById('editor-body-container');
      const textarea = document.getElementById('markdown-textarea');
      const preview = document.getElementById('markdown-preview-pane');

      document.querySelectorAll('.view-mode-btn').forEach(btn => {
        const active = btn.getAttribute('data-view-mode') === mode;
        btn.style.backgroundColor = active ? 'var(--accent-primary)' : 'transparent';
        btn.style.color = active ? '#FFFFFF' : 'var(--text-secondary)';
      });

      container.classList.toggle('split-active', mode === 'split');

      if (mode === 'write') {
        textarea.classList.remove('hidden');
        preview.classList.add('hidden');
      } else if (mode === 'preview') {
        textarea.classList.add('hidden');
        preview.classList.remove('hidden');
        preview.style.borderLeft = 'none';
      } else {
        textarea.classList.remove('hidden');
        preview.classList.remove('hidden');
        preview.style.borderLeft = '1px solid var(--border-subtle)';
      }
      updateMarkdownStatsAndPreview();
    }

    function applyMarkdownFormatting(action) {
      const ta = document.getElementById('markdown-textarea');
      const start = ta.selectionStart;
      const end = ta.selectionEnd;
      const selected = ta.value.slice(start, end);
      let replacement = '';

      switch (action) {
        case 'bold': replacement = `**${selected || 'bold text'}**`; break;
        case 'italic': replacement = `*${selected || 'italic text'}*`; break;
        case 'h2': replacement = `\n## ${selected || 'Section Heading'}\n`; break;
        case 'quote': replacement = `\n> ${selected || 'Quoted line or thought'}\n`; break;
        case 'hr': replacement = `\n\n---\n\n`; break;
      }

      ta.setRangeText(replacement, start, end, 'end');
      ta.focus();
      ta.dispatchEvent(new Event('input'));
    }

    function openEdgeModal(edgeId) {
      const edge = state.edges.find(e => e.id === edgeId);
      if (!edge) return;
      editingEdgeId = edgeId;
      const fromNode = state.nodes.find(n => n.id === edge.from);
      const toNode = state.nodes.find(n => n.id === edge.to);

      document.getElementById('edge-modal-from').textContent = fromNode ? fromNode.title : 'Unknown';
      document.getElementById('edge-modal-to').textContent = toNode ? toNode.title : 'Unknown';
      document.getElementById('edge-type-select').value = edge.type;
      document.getElementById('edge-custom-label').value = edge.label || '';
      document.getElementById('edge-modal').classList.remove('hidden');
    }

    function runContinuityAudit() {
      const issues = [];
      const nodeMap = new Map(state.nodes.map(n => [n.id, n]));
      const connectedNodeIds = new Set();

      state.edges.forEach(e => {
        connectedNodeIds.add(e.from);
        connectedNodeIds.add(e.to);
        const src = nodeMap.get(e.from);
        const dst = nodeMap.get(e.to);
        if (!src || !dst) return;

        if (e.type === 'leads' && Number(src.day) > Number(dst.day)) {
          issues.push({
            severity: 'error',
            nodeId: src.id,
            title: `Timeline Paradox: "${src.title}" → "${dst.title}"`,
            detail: `Day ${escapeHtml(src.day)} leads forward into Day ${escapeHtml(dst.day)}. Check sequence order or timeline numbers.`
          });
        }
        if (e.type === 'blocks') {
          issues.push({
            severity: 'warn',
            nodeId: dst.id,
            title: `Active Obstacle / Contradiction on "${dst.title}"`,
            detail: `"${escapeHtml(src.title)}" blocks or conflicts with this beat (${escapeHtml(e.label)}). Verify resolution.`
          });
        }
      });

      state.nodes.forEach(n => {
        if (!connectedNodeIds.has(n.id) && state.nodes.length > 1) {
          issues.push({
            severity: 'info',
            nodeId: n.id,
            title: `Orphaned Beat: "${n.title}"`,
            detail: `This ${escapeHtml(n.type)} node has no incoming or outgoing links on the story graph.`
          });
        }
        if (n.type === 'Clue' && !state.edges.some(e => e.from === n.id && e.type === 'reveals')) {
          issues.push({
            severity: 'warn',
            nodeId: n.id,
            title: `Unconnected Clue Payoff: "${n.title}"`,
            detail: `This Clue/Secret does not have an outgoing "Reveals to" link showing which scene uncovers it.`
          });
        }
      });

      return issues;
    }

    function updateAuditBadge() {
      document.getElementById('audit-badge-count').textContent = runContinuityAudit().length;
    }

    function openContinuityAuditModal() {
      const issues = runContinuityAudit();
      const list = document.getElementById('audit-results-list');

      if (issues.length === 0) {
        list.innerHTML = `
          <div class="p-6 text-center rounded-xl" style="background-color: var(--accent-soft); color: var(--accent-primary);">
            <div class="font-bold text-sm mb-1">Clean Continuity!</div>
            <p class="text-xs opacity-90">No timeline paradoxes, orphaned beats, or unlinked clues detected.</p>
          </div>`;
      } else {
        list.innerHTML = issues.map(item => {
          const badge = item.severity === 'error'
            ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-red-500/15 text-red-500">PARADOX</span>`
            : item.severity === 'warn'
            ? `<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-500/15 text-amber-500">CHECK</span>`
            : `<span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-sky-500/15 text-sky-400">ORPHAN</span>`;

          return `
            <div style="background-color: var(--bg-app); border: 1px solid var(--border-subtle);" class="p-3 rounded-xl flex items-start justify-between gap-3">
              <div class="space-y-1">
                <div class="flex items-center gap-2">${badge}<span class="font-semibold">${escapeHtml(item.title)}</span></div>
                <p style="color: var(--text-secondary);">${item.detail}</p>
              </div>
              <button type="button" data-audit-jump="${escapeHtml(item.nodeId)}"
                style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);"
                class="px-2.5 py-1 rounded-lg text-[11px] font-medium shrink-0">
                Inspect
              </button>
            </div>`;
        }).join('');

        list.querySelectorAll('[data-audit-jump]').forEach(btn => {
          btn.addEventListener('click', () => {
            const id = btn.getAttribute('data-audit-jump');
            document.getElementById('audit-modal').classList.add('hidden');
            selectNode(id);
            panToNode(id);
          });
        });
      }
      document.getElementById('audit-modal').classList.remove('hidden');
    }

    /**
     * NOVEL & MANUSCRIPT ORDERING ENGINE
     * Supports:
     *  - 'day'    : Strict chronological sort by Timeline Day (tie-broken by canvas X then Y)
     *  - 'custom' : Writer's saved custom sequence (state.customNodeOrder)
     *  - 'graph'  : Topological sort following 'Leads to' edges, tie-broken by Day
     */
    function getChronologicalDayOrderedNodes(candidates) {
      return [...candidates].sort((a, b) => {
        const dayDiff = (Number(a.day) || 0) - (Number(b.day) || 0);
        if (dayDiff !== 0) return dayDiff;
        const xDiff = (Number(a.x) || 0) - (Number(b.x) || 0);
        if (xDiff !== 0) return xDiff;
        return (Number(a.y) || 0) - (Number(b.y) || 0);
      });
    }

    function getGraphFlowOrderedNodes(candidates) {
      const candidateIds = new Set(candidates.map(n => n.id));
      const inDegree = new Map();
      const adj = new Map();

      candidates.forEach(n => { inDegree.set(n.id, 0); adj.set(n.id, []); });
      state.edges.forEach(e => {
        if (e.type === 'leads' && candidateIds.has(e.from) && candidateIds.has(e.to)) {
          adj.get(e.from).push(e.to);
          inDegree.set(e.to, inDegree.get(e.to) + 1);
        }
      });

      const ready = candidates
        .filter(n => inDegree.get(n.id) === 0)
        .sort((a, b) => (Number(a.day) || 0) - (Number(b.day) || 0));

      const ordered = [];
      const visited = new Set();

      while (ready.length > 0) {
        ready.sort((a, b) => (Number(a.day) || 0) - (Number(b.day) || 0));
        const curr = ready.shift();
        if (visited.has(curr.id)) continue;
        visited.add(curr.id);
        ordered.push(curr);

        (adj.get(curr.id) || []).forEach(nextId => {
          inDegree.set(nextId, inDegree.get(nextId) - 1);
          if (inDegree.get(nextId) <= 0) {
            const nextNode = candidates.find(n => n.id === nextId);
            if (nextNode) ready.push(nextNode);
          }
        });
      }

      candidates
        .filter(n => !visited.has(n.id))
        .sort((a, b) => (Number(a.day) || 0) - (Number(b.day) || 0))
        .forEach(n => ordered.push(n));

      return ordered;
    }

    function getCustomOrderedNodes(candidates) {
      syncCustomNodeOrderWithNodes();
      const candidateMap = new Map(candidates.map(n => [n.id, n]));
      const ordered = [];
      state.customNodeOrder.forEach(id => {
        if (candidateMap.has(id)) {
          ordered.push(candidateMap.get(id));
          candidateMap.delete(id);
        }
      });
      candidateMap.forEach(node => ordered.push(node));
      return ordered;
    }

    function getOrderedCompileCandidates() {
      const scenesOnly = document.getElementById('compile-scenes-only').checked;
      const candidates = state.nodes.filter(n => !scenesOnly || n.type === 'Scene');
      const mode = state.compileOrderMode || 'day';

      if (mode === 'custom') return getCustomOrderedNodes(candidates);
      if (mode === 'graph') return getGraphFlowOrderedNodes(candidates);
      return getChronologicalDayOrderedNodes(candidates);
    }

    function moveNodeInCustomOrder(nodeId, delta) {
      syncCustomNodeOrderWithNodes();
      const idx = state.customNodeOrder.indexOf(nodeId);
      if (idx === -1) return;

      // Move past nodes that might currently be hidden by "Scene nodes only"
      const scenesOnly = document.getElementById('compile-scenes-only').checked;
      const visibleIds = state.customNodeOrder.filter(id => {
        const n = state.nodes.find(item => item.id === id);
        return n && (!scenesOnly || n.type === 'Scene');
      });
      const visIdx = visibleIds.indexOf(nodeId);
      const targetVisIdx = visIdx + delta;
      if (targetVisIdx < 0 || targetVisIdx >= visibleIds.length) return;

      const swapTargetId = visibleIds[targetVisIdx];
      const fullIdxA = state.customNodeOrder.indexOf(nodeId);
      const fullIdxB = state.customNodeOrder.indexOf(swapTargetId);
      [state.customNodeOrder[fullIdxA], state.customNodeOrder[fullIdxB]] =
        [state.customNodeOrder[fullIdxB], state.customNodeOrder[fullIdxA]];

      scheduleAutoSave();
      generateCompiledMarkdown();
    }

    function reorderCustomOrderByDrop(sourceId, targetId) {
      if (!sourceId || !targetId || sourceId === targetId) return;
      syncCustomNodeOrderWithNodes();
      const fromIdx = state.customNodeOrder.indexOf(sourceId);
      const toIdx = state.customNodeOrder.indexOf(targetId);
      if (fromIdx === -1 || toIdx === -1) return;

      const [moved] = state.customNodeOrder.splice(fromIdx, 1);
      state.customNodeOrder.splice(toIdx, 0, moved);
      scheduleAutoSave();
      generateCompiledMarkdown();
    }

    function toggleCompileNodeInclusion(nodeId) {
      if (!Array.isArray(state.excludedCompileIds)) state.excludedCompileIds = [];
      const idx = state.excludedCompileIds.indexOf(nodeId);
      if (idx === -1) {
        state.excludedCompileIds.push(nodeId);
      } else {
        state.excludedCompileIds.splice(idx, 1);
      }
      scheduleAutoSave();
      generateCompiledMarkdown();
    }

    function updateCompileOrderUI() {
      const mode = state.compileOrderMode || 'day';
      document.querySelectorAll('.compile-order-btn').forEach(btn => {
        const active = btn.getAttribute('data-compile-order') === mode;
        btn.style.backgroundColor = active ? 'var(--accent-primary)' : 'var(--bg-elevated)';
        btn.style.color = active ? '#FFFFFF' : 'var(--text-primary)';
        btn.style.borderColor = active ? 'var(--accent-primary)' : 'var(--border-subtle)';
      });

      const customTools = document.getElementById('custom-order-tools');
      const hintEl = document.getElementById('compile-order-hint');
      if (mode === 'custom') {
        customTools.classList.remove('hidden');
        hintEl.textContent = 'Drag or use ▲/▼ to reorder';
      } else if (mode === 'graph') {
        customTools.classList.add('hidden');
        hintEl.textContent = 'Following "Leads to" links';
      } else {
        customTools.classList.add('hidden');
        hintEl.textContent = 'Sorted by Timeline Day';
      }
    }

    function renderCompileSequenceList(orderedNodes) {
      const listEl = document.getElementById('compile-sequence-list');
      const headingEl = document.getElementById('compile-sequence-heading');
      const mode = state.compileOrderMode || 'day';
      const excludedSet = new Set(state.excludedCompileIds || []);
      const includedCount = orderedNodes.filter(n => !excludedSet.has(n.id)).length;

      headingEl.textContent = `Chapter Sequence (${includedCount}/${orderedNodes.length} included)`;

      if (orderedNodes.length === 0) {
        listEl.innerHTML = `<div class="p-4 text-center opacity-70">No matching nodes to compile. Uncheck "Scene nodes only" or add scenes on the graph.</div>`;
        return;
      }

      let chapterCounter = 0;
      listEl.innerHTML = orderedNodes.map((node, idx) => {
        const isIncluded = !excludedSet.has(node.id);
        if (isIncluded) chapterCounter++;
        const words = countWords(node.content);
        const isCustom = mode === 'custom';

        return `
          <div class="compile-seq-item p-2 rounded-lg flex items-center justify-between gap-2 ${isIncluded ? '' : 'opacity-50'}"
            style="background-color: var(--bg-elevated); border: 1px solid var(--border-subtle);"
            data-seq-id="${escapeHtml(node.id)}"
            ${isCustom ? 'draggable="true"' : ''}>
            <div class="flex items-center gap-2 min-w-0 flex-1">
              ${isCustom ? `<span class="cursor-grab text-xs px-0.5 select-none" style="color: var(--text-muted);" title="Drag to reorder">⋮⋮</span>` : ''}
              <input type="checkbox" data-seq-toggle="${escapeHtml(node.id)}" ${isIncluded ? 'checked' : ''}
                class="rounded shrink-0 cursor-pointer" title="Include or exclude this chapter from export" />
              <span class="font-mono-code text-[10px] px-1.5 py-0.5 rounded shrink-0"
                style="background-color: var(--accent-soft); color: var(--accent-primary);">
                ${isIncluded ? '#' + chapterCounter : '—'}
              </span>
              <div class="min-w-0 flex-1">
                <div class="font-semibold truncate" style="color: var(--text-primary);">${escapeHtml(node.title || 'Untitled')}</div>
                <div class="text-[10px] truncate" style="color: var(--text-muted);">
                  Day ${escapeHtml(node.day ?? 1)}${node.pov ? ' • ' + escapeHtml(node.pov) : ''} • ${words}w
                </div>
              </div>
            </div>

            ${isCustom ? `
              <div class="flex items-center gap-0.5 shrink-0">
                <button type="button" data-seq-move="-1" data-seq-target="${escapeHtml(node.id)}"
                  ${idx === 0 ? 'disabled' : ''}
                  style="border: 1px solid var(--border-subtle);"
                  class="w-6 h-6 rounded flex items-center justify-center text-[10px] disabled:opacity-30 hover:opacity-80"
                  title="Move earlier in novel">▲</button>
                <button type="button" data-seq-move="1" data-seq-target="${escapeHtml(node.id)}"
                  ${idx === orderedNodes.length - 1 ? 'disabled' : ''}
                  style="border: 1px solid var(--border-subtle);"
                  class="w-6 h-6 rounded flex items-center justify-center text-[10px] disabled:opacity-30 hover:opacity-80"
                  title="Move later in novel">▼</button>
              </div>
            ` : `
              <span class="text-[10px] font-mono-code shrink-0 px-1.5 py-0.5 rounded" style="background: var(--bg-app); color: var(--text-secondary);">
                Day ${escapeHtml(node.day ?? 1)}
              </span>
            `}
          </div>
        `;
      }).join('');

      listEl.querySelectorAll('[data-seq-toggle]').forEach(cb => {
        cb.addEventListener('change', () => {
          toggleCompileNodeInclusion(cb.getAttribute('data-seq-toggle'));
        });
      });

      listEl.querySelectorAll('[data-seq-move]').forEach(btn => {
        btn.addEventListener('click', () => {
          const targetId = btn.getAttribute('data-seq-target');
          const delta = Number(btn.getAttribute('data-seq-move'));
          moveNodeInCustomOrder(targetId, delta);
        });
      });

      if (mode === 'custom') {
        listEl.querySelectorAll('.compile-seq-item').forEach(row => {
          row.addEventListener('dragstart', (e) => {
            draggedSeqNodeId = row.getAttribute('data-seq-id');
            row.classList.add('dragging-seq');
            e.dataTransfer.effectAllowed = 'move';
          });
          row.addEventListener('dragend', () => {
            draggedSeqNodeId = null;
            listEl.querySelectorAll('.compile-seq-item').forEach(el => {
              el.classList.remove('dragging-seq', 'drag-over-seq');
            });
          });
          row.addEventListener('dragover', (e) => {
            e.preventDefault();
            if (row.getAttribute('data-seq-id') !== draggedSeqNodeId) {
              row.classList.add('drag-over-seq');
            }
          });
          row.addEventListener('dragleave', () => {
            row.classList.remove('drag-over-seq');
          });
          row.addEventListener('drop', (e) => {
            e.preventDefault();
            const targetId = row.getAttribute('data-seq-id');
            row.classList.remove('drag-over-seq');
            if (draggedSeqNodeId && draggedSeqNodeId !== targetId) {
              reorderCustomOrderByDrop(draggedSeqNodeId, targetId);
            }
          });
        });
      }
    }

    function generateCompiledMarkdown() {
      const includeMeta = document.getElementById('compile-include-meta').checked;
      const orderedCandidates = getOrderedCompileCandidates();
      const excludedSet = new Set(state.excludedCompileIds || []);
      const includedNodes = orderedCandidates.filter(n => !excludedSet.has(n.id));

      updateCompileOrderUI();
      renderCompileSequenceList(orderedCandidates);

      let md = `# ${state.title || 'Manuscript'}\n\n`;
      includedNodes.forEach((node, idx) => {
        if (idx > 0) md += `\n\n---\n\n`;
        md += `# ${node.title}\n`;
        if (includeMeta) {
          const metaParts = [];
          if (node.pov) metaParts.push(`POV: ${node.pov}`);
          if (node.day !== undefined && node.day !== '') metaParts.push(`Day ${node.day}`);
          if (node.status) metaParts.push(`Status: ${node.status}`);
          if (metaParts.length) md += `*${metaParts.join(' • ')}*\n\n`;
        } else {
          md += `\n`;
        }
        md += (node.content || '').replace(/\[\[([^\]]+)\]\]/g, '$1').trim();
      });

      const modeLabel = state.compileOrderMode === 'custom'
        ? 'Custom Novel Order'
        : state.compileOrderMode === 'graph'
        ? 'Story Graph Flow'
        : 'Chronological Day(s)';

      document.getElementById('compiled-markdown-output').value = md;
      document.getElementById('compile-stats-label').textContent =
        `${includedNodes.length} sections (${modeLabel}) • ${countWords(md).toLocaleString()} total words`;
    }

    function autoAlignTimeline() {
      const sorted = [...state.nodes].sort((a, b) => (Number(a.day) || 0) - (Number(b.day) || 0));
      const dayColumns = new Map();
      sorted.forEach(n => {
        const d = Number(n.day) || 1;
        if (!dayColumns.has(d)) dayColumns.set(d, []);
        dayColumns.get(d).push(n);
      });

      let colIdx = 0;
      dayColumns.forEach(colNodes => {
        colNodes.forEach((node, rowIdx) => {
          node.x = 70 + colIdx * 310;
          node.y = 90 + rowIdx * 185;
        });
        colIdx++;
      });

      state.viewport = { x: 40, y: 40, zoom: 0.9 };
      applyViewportTransform();
      renderAll();
      scheduleAutoSave();
      showToast("Arranged nodes chronologically by Timeline Day");
    }

    function countWords(text) {
      if (!text) return 0;
      const cleaned = text.trim();
      return cleaned ? cleaned.split(/\s+/).length : 0;
    }

    function updateTotalWordCount() {
      const total = state.nodes.reduce((sum, n) => sum + countWords(n.content), 0);
      document.getElementById('total-words-badge').textContent = `${total.toLocaleString()} words`;
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    function downloadTextFile(filename, content, mimeType) {
      const blob = new Blob([content], { type: mimeType });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
    }

    function applyImportedProjectWithTimestampCheck(importedRaw, sourceLabel) {
      const normalized = normalizeProjectState(importedRaw);
      const currentTs = state.updatedAt ? new Date(state.updatedAt).getTime() : 0;
      const importedTs = importedRaw.updatedAt ? new Date(importedRaw.updatedAt).getTime() : 0;
      const incomingMeta = importedRaw._storyweaverBackup || null;
      const incomingDevice = incomingMeta && incomingMeta.deviceLabel ? incomingMeta.deviceLabel : 'another copy / unknown device';
      const contentKey = (p) => JSON.stringify({ ...p, updatedAt: 0, viewport: 0 });
      const differs = state.nodes.length > 0 && contentKey(state) !== contentKey(normalized);

      const finishApply = async () => {
       try {
        if (differs) {
          try { await createLocalBackup(`Before restoring ${sourceLabel}`); }
          catch (e) { showToast('Warning: could not create a pre-restore recovery point.'); }
        }
        state = normalized;
        document.getElementById('project-title-input').value = state.title;
        document.getElementById('filename-template-input').value = state.filenameTemplate;
        setPortraitDrawerHeightPct(state.portraitDrawerPct || 56, false);
        updateFilenameTemplatePreview();
        applyThemeConfig(false);
        selectedNodeId = state.nodes[0]?.id || null;
        applyViewportTransform();
        renderAll();
        updateEditorDrawer();
        await saveProjectNow(false);
        showToast(`Restored "${state.title}" from ${sourceLabel}`);
       } catch (err) {
        console.error('Restore failed:', err);
        showToast('Restore failed: ' + (err && err.message ? err.message : 'unknown error'));
       }
      };

      if (differs) {
        const currentDevice = getBackupSettings().deviceLabel || detectDeviceLabel();
        const currentDate = currentTs ? new Date(currentTs).toLocaleString() : 'unknown time';
        const importedDate = importedTs ? new Date(importedTs).toLocaleString() : 'unknown time';
        showConfirm(
          'Protect Both Draft Versions?',
          `The incoming ${sourceLabel} differs from this device's current draft.\n\nCurrent: ${currentDevice} · ${currentDate}\nIncoming: ${incomingDevice} · ${importedDate}\n\nIf you continue, StoryWeaver first keeps a local recovery copy of the current draft. The incoming version will then become the active project.`,
          finishApply
        );
      } else {
        finishApply();
      }
    }

    function bindEvents() {
      window.addEventListener('resize', () => {
        syncViewportMetrics();
        applyResponsiveDrawerDefaults();
        renderEdges();
      });

      if (window.visualViewport) {
        window.visualViewport.addEventListener('resize', syncViewportMetrics);
        window.visualViewport.addEventListener('scroll', syncViewportMetrics);
      }

      document.getElementById('btnRotateView').addEventListener('click', toggleRotatedLandscapeMode);

      document.addEventListener('fullscreenchange', updateFullscreenButtonUI);
      document.addEventListener('webkitfullscreenchange', updateFullscreenButtonUI);
      document.getElementById('btn-fullscreen-toggle').addEventListener('click', toggleFullscreenMode);

      document.getElementById('btn-close-fs-guide').addEventListener('click', () => document.getElementById('fullscreen-guide-modal').classList.add('hidden'));
      document.getElementById('btn-done-fs-guide').addEventListener('click', () => document.getElementById('fullscreen-guide-modal').classList.add('hidden'));

      document.getElementById('project-title-input').addEventListener('input', (e) => {
        state.title = e.target.value;
        updateFilenameTemplatePreview();
        scheduleAutoSave();
      });

      document.getElementById('filename-template-input').addEventListener('input', (e) => {
        state.filenameTemplate = e.target.value;
        updateFilenameTemplatePreview();
        scheduleAutoSave();
      });

      document.getElementById('btn-color-studio').addEventListener('click', () => {
        applyThemeConfig(false);
        document.getElementById('color-studio-modal').classList.remove('hidden');
      });
      document.getElementById('btn-close-color-studio').addEventListener('click', () => document.getElementById('color-studio-modal').classList.add('hidden'));
      document.getElementById('btn-done-color-studio').addEventListener('click', () => document.getElementById('color-studio-modal').classList.add('hidden'));

      document.querySelectorAll('[data-theme-preset]').forEach(btn => {
        btn.addEventListener('click', () => {
          const presetKey = btn.getAttribute('data-theme-preset');
          if (THEME_PRESETS[presetKey]) {
            state.themeConfig = { ...THEME_PRESETS[presetKey] };
            applyThemeConfig(true);
            renderEdges();
          }
        });
      });

      document.getElementById('slider-bg-hue').addEventListener('input', (e) => {
        state.themeConfig.bgHue = Number(e.target.value);
        applyThemeConfig(true);
      });
      document.getElementById('slider-bg-sat').addEventListener('input', (e) => {
        state.themeConfig.bgSat = Number(e.target.value);
        applyThemeConfig(true);
      });
      document.getElementById('slider-bg-light').addEventListener('input', (e) => {
        state.themeConfig.bgLight = Number(e.target.value);
        applyThemeConfig(true);
      });

      document.getElementById('slider-accent-hue').addEventListener('input', (e) => {
        const hue = Number(e.target.value);
        state.themeConfig.accentHue = hue;
        state.themeConfig.accentHex = hslToHex(hue, 52, state.themeConfig.bgLight >= 52 ? 32 : 52);
        applyThemeConfig(true);
        renderEdges();
      });

      document.getElementById('picker-accent-color').addEventListener('input', (e) => {
        const hex = e.target.value.toUpperCase();
        state.themeConfig.accentHex = hex;
        state.themeConfig.accentHue = hexToHsl(hex).h;
        applyThemeConfig(true);
        renderEdges();
      });

      document.getElementById('picker-text-color').addEventListener('input', (e) => {
        state.themeConfig.textMode = 'custom';
        state.themeConfig.customTextHex = e.target.value.toUpperCase();
        applyThemeConfig(true);
      });

      document.querySelectorAll('[data-text-preset]').forEach(btn => {
        btn.addEventListener('click', () => {
          const val = btn.getAttribute('data-text-preset');
          if (val === 'auto') {
            state.themeConfig.textMode = 'auto';
          } else {
            state.themeConfig.textMode = 'custom';
            state.themeConfig.customTextHex = val;
          }
          applyThemeConfig(true);
        });
      });

      document.getElementById('slider-muted-strength').addEventListener('input', (e) => {
        state.themeConfig.mutedStrength = Number(e.target.value);
        applyThemeConfig(true);
      });

      document.getElementById('btn-reset-colors').addEventListener('click', () => {
        state.themeConfig = { ...DEFAULT_THEME_CONFIG };
        applyThemeConfig(true);
        renderEdges();
        showToast("Theme colors reset to default");
      });

      document.getElementById('btn-project-hub').addEventListener('click', () => {
        updateStorageTelemetryUI();
        updateFilenameTemplatePreview();
        document.getElementById('project-hub-modal').classList.remove('hidden');
      });
      ['backup-interval', 'backup-method', 'backup-timing', 'backup-retention', 'backup-device-label'].forEach(id => {
        document.getElementById(id).addEventListener('change', () => {
          saveBackupSettingsFromUI();
          localStorage.setItem(BACKUP_NEXT_DUE_KEY, String(Date.now() + getBackupSettings().interval * 60000));
          refreshBackupHealthUI();
          startBackupScheduler();
        });
      });
      document.getElementById('btn-backup-now').addEventListener('click', () => performPortableBackup(true));
      document.getElementById('btn-backup-test').addEventListener('click', testBackupStorage);
      document.getElementById('btn-restore-local-backup').addEventListener('click', restoreLocalBackup);
      document.getElementById('btn-close-project-hub').addEventListener('click', () => document.getElementById('project-hub-modal').classList.add('hidden'));
      document.getElementById('btn-done-project-hub').addEventListener('click', () => document.getElementById('project-hub-modal').classList.add('hidden'));

      document.getElementById('hub-fullscreen-guide').addEventListener('click', () => {
        document.getElementById('project-hub-modal').classList.add('hidden');
        document.getElementById('fullscreen-guide-modal').classList.remove('hidden');
      });

      document.getElementById('btn-quick-encrypt').addEventListener('click', () => openPassphraseModal('encrypt'));
      document.getElementById('hub-export-encrypted').addEventListener('click', () => {
        document.getElementById('project-hub-modal').classList.add('hidden');
        openPassphraseModal('encrypt');
      });
      document.getElementById('hub-import-encrypted').addEventListener('click', () => {
        document.getElementById('file-import-encrypted-input').click();
      });

      document.getElementById('file-import-encrypted-input').addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const parsed = JSON.parse(ev.target.result);
            if (parsed.format === 'storyweaver-encrypted-v1') {
              document.getElementById('project-hub-modal').classList.add('hidden');
              openPassphraseModal('decrypt', parsed);
            } else if (Array.isArray(parsed.nodes)) {
              document.getElementById('project-hub-modal').classList.add('hidden');
              applyImportedProjectWithTimestampCheck(parsed, 'JSON backup');
            } else {
              showToast("Unrecognized encrypted snapshot file");
            }
          } catch (err) {
            showToast("Could not read .swenc file");
          }
        };
        reader.readAsText(file);
        e.target.value = '';
      });

      document.getElementById('btn-close-passphrase').addEventListener('click', () => { pendingBackupExport = false; document.getElementById('passphrase-modal').classList.add('hidden'); });
      document.getElementById('btn-cancel-passphrase').addEventListener('click', () => { pendingBackupExport = false; document.getElementById('passphrase-modal').classList.add('hidden'); });

      document.getElementById('btn-submit-passphrase').addEventListener('click', async () => {
        const p1 = document.getElementById('passphrase-input').value;
        const p2 = document.getElementById('passphrase-confirm-input').value;
        const errEl = document.getElementById('passphrase-error');
        const submitBtn = document.getElementById('btn-submit-passphrase');

        if (!p1) {
          errEl.textContent = "Please enter your passphrase.";
          errEl.classList.remove('hidden');
          return;
        }

        if (passphraseModalMode === 'encrypt') {
          const weakReason = getPassphraseWeakness(p1);
          if (weakReason) {
            errEl.textContent = weakReason;
            errEl.classList.remove('hidden');
            return;
          }
        }

        if (passphraseModalMode === 'encrypt') {
          if (p1 !== p2) {
            errEl.textContent = "Passphrases do not match.";
            errEl.classList.remove('hidden');
            return;
          }
          try {
            submitBtn.disabled = true;
            submitBtn.textContent = "Encrypting...";
            const exportCopy = JSON.parse(JSON.stringify(state));
            const backupSettings = getBackupSettings();
            exportCopy._storyweaverBackup = { format: 'storyweaver-portable-backup-v1', createdAt: new Date().toISOString(), deviceId: getBackupDeviceId(), deviceLabel: backupSettings.deviceLabel || detectDeviceLabel() };
            const envelope = await encryptProjectToEnvelope(exportCopy, p1);
            const filename = resolveFilename('swenc');
            downloadTextFile(filename, JSON.stringify(envelope), 'application/octet-stream');
            document.getElementById('passphrase-modal').classList.add('hidden');
            refreshBackupHealthUI();
            pendingBackupExport = false;
            showToast(`Encrypted backup file prepared: ${filename}. Now save it to Google Drive using Files.`);
          } catch (err) {
            errEl.textContent = err.message || "Encryption failed.";
            errEl.classList.remove('hidden');
          } finally {
            submitBtn.disabled = false;
            submitBtn.textContent = "Encrypt & Download";
          }
        } else {
          try {
            submitBtn.disabled = true;
            submitBtn.textContent = "Decrypting...";
            const decryptedProject = await decryptEnvelopeToProject(pendingEncryptedEnvelope, p1);
            document.getElementById('passphrase-modal').classList.add('hidden');
            applyImportedProjectWithTimestampCheck(decryptedProject, 'encrypted .swenc snapshot');
          } catch (err) {
            errEl.textContent = "Incorrect passphrase or corrupted .swenc archive.";
            errEl.classList.remove('hidden');
          } finally {
            submitBtn.disabled = false;
            submitBtn.textContent = "Decrypt & Restore";
          }
        }
      });

      document.getElementById('hub-export-json').addEventListener('click', () => {
        const filename = resolveFilename('json');
        downloadTextFile(filename, JSON.stringify(state, null, 2), 'application/json');
        showToast(`Exported ${filename}`);
      });

      document.getElementById('hub-import-json').addEventListener('click', () => {
        document.getElementById('file-import-input').click();
      });

      document.getElementById('file-import-input').addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (ev) => {
          try {
            const imported = JSON.parse(ev.target.result);
            if (!imported || !Array.isArray(imported.nodes)) throw new Error("Invalid format");
            document.getElementById('project-hub-modal').classList.add('hidden');
            applyImportedProjectWithTimestampCheck(imported, 'JSON snapshot');
          } catch (err) {
            showToast("Invalid StoryWeaver JSON file");
          }
        };
        reader.readAsText(file);
        e.target.value = '';
      });

      document.getElementById('hub-load-sample').addEventListener('click', () => {
        document.getElementById('project-hub-modal').classList.add('hidden');
        showConfirm("Load Sample Mystery Story?", "Replace your current workspace with the sample multi-POV project?", async () => {
          const keptTheme = { ...state.themeConfig };
          const keptTemplate = state.filenameTemplate;
          const keptPct = state.portraitDrawerPct;
          state = createSampleProject();
          state.themeConfig = keptTheme;
          state.filenameTemplate = keptTemplate;
          state.portraitDrawerPct = keptPct;
          document.getElementById('project-title-input').value = state.title;
          selectedNodeId = state.nodes[0].id;
          applyViewportTransform();
          renderAll();
          updateEditorDrawer();
          await saveProjectNow(false);
          showToast("Sample story loaded");
        });
      });

      document.getElementById('hub-clear-blank').addEventListener('click', () => {
        document.getElementById('project-hub-modal').classList.add('hidden');
        showConfirm("Clear to Blank Canvas?", "All current nodes and drafts in IndexedDB will be cleared.", async () => {
          const keptTheme = { ...state.themeConfig };
          const keptTemplate = state.filenameTemplate;
          const keptPct = state.portraitDrawerPct;
          state = {
            title: "Untitled Manuscript",
            updatedAt: new Date().toISOString(),
            filenameTemplate: keptTemplate,
            portraitDrawerPct: keptPct,
            compileOrderMode: "day",
            customNodeOrder: [],
            excludedCompileIds: [],
            themeConfig: keptTheme,
            viewport: { x: 80, y: 100, zoom: 1 },
            nodes: [],
            edges: []
          };
          document.getElementById('project-title-input').value = state.title;
          selectedNodeId = null;
          applyViewportTransform();
          renderAll();
          updateEditorDrawer();
          await saveProjectNow(false);
          showToast("Workspace cleared");
        });
      });

      document.getElementById('btn-toggle-drawer').addEventListener('click', () => {
        isDrawerOpen = !isDrawerOpen;
        editorDrawer.classList.toggle('hidden', !isDrawerOpen);
      });

      document.getElementById('btn-mobile-open-editor').addEventListener('click', () => {
        if (!selectedNodeId && state.nodes.length > 0) selectedNodeId = state.nodes[0].id;
        isDrawerOpen = true;
        editorDrawer.classList.remove('hidden');
        updateEditorDrawer();
      });

      document.getElementById('btn-mobile-hide-drawer').addEventListener('click', (e) => {
        e.stopPropagation();
        isDrawerOpen = false;
        editorDrawer.classList.add('hidden');
      });

      document.getElementById('btn-portrait-snap').addEventListener('click', (e) => {
        e.stopPropagation();
        cyclePortraitSnapHeight();
      });

      const portraitResizer = document.getElementById('portraitResizer');
      portraitResizer.addEventListener('pointerdown', (e) => {
        if (e.target.closest('button')) return;
        e.preventDefault();
        isResizingPortraitPane = true;
        portraitResizer.classList.add('resizing');
        editorDrawer.classList.add('resizing-active');
        portraitResizer.setPointerCapture(e.pointerId);
      });

      portraitResizer.addEventListener('dblclick', (e) => {
        if (!e.target.closest('button')) cyclePortraitSnapHeight();
      });

      const desktopResizer = document.getElementById('desktopResizer');
      desktopResizer.addEventListener('pointerdown', (e) => {
        e.preventDefault();
        isResizingDesktopPane = true;
        editorDrawer.style.maxWidth = 'none';
        desktopResizer.classList.add('resizing');
        desktopResizer.setPointerCapture(e.pointerId);
      });

      document.getElementById('btn-focus-mode').addEventListener('click', () => {
        isEditorExpanded = !isEditorExpanded;
        if (isEditorExpanded) {
          graphPane.classList.add('hidden');
          desktopResizer.classList.add('hidden');
          editorDrawer.style.width = '100%';
          editorDrawer.style.maxWidth = '100%';
          document.getElementById('btn-focus-mode').textContent = 'Show Graph';
        } else {
          graphPane.classList.remove('hidden');
          if (!isPortraitNarrowLayout()) desktopResizer.classList.remove('hidden');
          editorDrawer.style.width = '';
          editorDrawer.style.maxWidth = '';
          document.getElementById('btn-focus-mode').textContent = 'Expand';
        }
        renderEdges();
      });

      canvasViewport.addEventListener('pointerdown', (e) => {
        const appPt = clientToAppCoords(e.clientX, e.clientY);
        activePointers.set(e.pointerId, appPt);
        if (activePointers.size === 2) {
          isPanning = false;
          draggingNode = null;
          const pts = Array.from(activePointers.values());
          pinchStartDist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y);
          pinchStartZoom = state.viewport.zoom;
          pinchMidpoint = { x: (pts[0].x + pts[1].x) / 2, y: (pts[0].y + pts[1].y) / 2 };
          return;
        }
        if (e.target === canvasViewport || e.target === canvasWorld || e.target.id === 'edges-svg') {
          isPanning = true;
          canvasViewport.classList.add('panning');
          panStart = { x: appPt.x - state.viewport.x, y: appPt.y - state.viewport.y };
        }
      });

      window.addEventListener('pointermove', (e) => {
        const appPt = clientToAppCoords(e.clientX, e.clientY);

        if (activePointers.has(e.pointerId)) {
          activePointers.set(e.pointerId, appPt);
        }

        if (isResizingPortraitPane) {
          const mainRect = workspaceMain.getBoundingClientRect();
          const mainHeight = mainRect.height || window.innerHeight;
          const desiredHeightPx = mainRect.bottom - e.clientY;
          const clampedPx = Math.min(Math.max(desiredHeightPx, 140), mainHeight * 0.88);
          const pct = (clampedPx / mainHeight) * 100;
          setPortraitDrawerHeightPct(pct, false);
          return;
        }

        if (isResizingDesktopPane) {
          const mainRect = workspaceMain.getBoundingClientRect();
          const containerW = isSimulatedLandscape ? mainRect.height : mainRect.width;
          const containerRight = isSimulatedLandscape
            ? (window.innerWidth - mainRect.top)
            : mainRect.right;
          const rawDrawerW = containerRight - appPt.x;
          const minPaneW = Math.min(220, containerW * 0.15);
          const maxDrawerW = Math.max(minPaneW, containerW - Math.min(180, containerW * 0.15));
          const clampedW = Math.min(Math.max(rawDrawerW, minPaneW), maxDrawerW);
          const pct = (clampedW / containerW) * 100;
          editorDrawer.style.width = `${pct.toFixed(2)}%`;
          editorDrawer.style.maxWidth = 'none';
          return;
        }

        if (activePointers.size === 2 && pinchStartDist) {
          const pts = Array.from(activePointers.values());
          const dist = Math.hypot(pts[1].x - pts[0].x, pts[1].y - pts[0].y);
          const nextZoom = Math.min(Math.max(pinchStartZoom * (dist / pinchStartDist), 0.35), 2.0);
          const vpRect = canvasViewport.getBoundingClientRect();
          const vpLocalLeft = isSimulatedLandscape ? vpRect.top : vpRect.left;
          const vpLocalTop = isSimulatedLandscape ? (window.innerWidth - vpRect.right) : vpRect.top;
          const mx = pinchMidpoint.x - vpLocalLeft;
          const my = pinchMidpoint.y - vpLocalTop;
          state.viewport.x = mx - (mx - state.viewport.x) * (nextZoom / state.viewport.zoom);
          state.viewport.y = my - (my - state.viewport.y) * (nextZoom / state.viewport.zoom);
          state.viewport.zoom = nextZoom;
          applyViewportTransform();
          return;
        }

        if (isPanning) {
          state.viewport.x = appPt.x - panStart.x;
          state.viewport.y = appPt.y - panStart.y;
          applyViewportTransform();
        }

        if (connectingFromNodeId) {
          updateTempConnectionLine(e.clientX, e.clientY);
          document.querySelectorAll('.story-node').forEach(el => el.classList.remove('connect-target-hover'));
          const targetCard = document.elementFromPoint(e.clientX, e.clientY)?.closest('.story-node');
          if (targetCard && targetCard.dataset.nodeId !== connectingFromNodeId) {
            targetCard.classList.add('connect-target-hover');
          }
        }
      });

      const handlePointerEnd = (e) => {
        activePointers.delete(e.pointerId);
        if (activePointers.size < 2) { pinchStartDist = null; pinchMidpoint = null; }

        if (isResizingPortraitPane) {
          isResizingPortraitPane = false;
          portraitResizer.classList.remove('resizing');
          editorDrawer.classList.remove('resizing-active');
          scheduleAutoSave();
        }

        if (isResizingDesktopPane) {
          isResizingDesktopPane = false;
          desktopResizer.classList.remove('resizing');
          renderEdges();
        }

        if (isPanning) {
          isPanning = false;
          canvasViewport.classList.remove('panning');
          scheduleAutoSave();
        }

        if (connectingFromNodeId) {
          const targetCard = document.elementFromPoint(e.clientX, e.clientY)?.closest('.story-node');
          document.querySelectorAll('.story-node').forEach(el => el.classList.remove('connect-target-hover'));
          if (targetCard && targetCard.dataset.nodeId !== connectingFromNodeId) {
            createEdge(connectingFromNodeId, targetCard.dataset.nodeId, 'leads');
          }
          connectingFromNodeId = null;
          tempConnectionLine.classList.add('hidden');
        }
      };

      window.addEventListener('pointerup', handlePointerEnd);
      window.addEventListener('pointercancel', handlePointerEnd);

      canvasViewport.addEventListener('dblclick', (e) => {
        if (e.target === canvasViewport || e.target === canvasWorld || e.target.id === 'edges-svg') {
          const pt = screenToWorld(e.clientX, e.clientY);
          createNode(pt.x - 124, pt.y - 50);
        }
      });

      canvasViewport.addEventListener('wheel', (e) => {
        e.preventDefault();
        const zoomFactor = e.deltaY < 0 ? 1.08 : 0.92;
        const newZoom = Math.min(Math.max(state.viewport.zoom * zoomFactor, 0.35), 2.0);
        const appPt = clientToAppCoords(e.clientX, e.clientY);
        const vpRect = canvasViewport.getBoundingClientRect();
        const vpLocalLeft = isSimulatedLandscape ? vpRect.top : vpRect.left;
        const vpLocalTop = isSimulatedLandscape ? (window.innerWidth - vpRect.right) : vpRect.top;
        const mouseX = appPt.x - vpLocalLeft;
        const mouseY = appPt.y - vpLocalTop;
        state.viewport.x = mouseX - (mouseX - state.viewport.x) * (newZoom / state.viewport.zoom);
        state.viewport.y = mouseY - (mouseY - state.viewport.y) * (newZoom / state.viewport.zoom);
        state.viewport.zoom = newZoom;
        applyViewportTransform();
        scheduleAutoSave();
      }, { passive: false });

      document.getElementById('btn-zoom-in').addEventListener('click', () => {
        state.viewport.zoom = Math.min(state.viewport.zoom + 0.12, 2.0);
        applyViewportTransform();
      });
      document.getElementById('btn-zoom-out').addEventListener('click', () => {
        state.viewport.zoom = Math.max(state.viewport.zoom - 0.12, 0.35);
        applyViewportTransform();
      });
      document.getElementById('btn-zoom-reset').addEventListener('click', () => {
        state.viewport = { x: 40, y: 70, zoom: isPortraitNarrowLayout() ? 0.82 : 1 };
        applyViewportTransform();
      });

      document.getElementById('btn-add-node').addEventListener('click', () => {
        const vpRect = canvasViewport.getBoundingClientRect();
        const center = screenToWorld(vpRect.left + vpRect.width / 2, vpRect.top + vpRect.height / 2);
        createNode(center.x - 110 + (Math.random() * 40 - 20), center.y - 60 + (Math.random() * 40 - 20));
      });
      document.getElementById('btn-empty-create').addEventListener('click', () => createNode(90, 120));
      document.getElementById('btn-auto-layout').addEventListener('click', autoAlignTimeline);

      ['filter-search', 'filter-pov', 'filter-day'].forEach(id => {
        document.getElementById(id).addEventListener('input', () => { renderNodes(); renderEdges(); });
      });
      document.getElementById('btn-clear-filters').addEventListener('click', () => {
        document.getElementById('filter-search').value = '';
        document.getElementById('filter-pov').value = 'ALL';
        document.getElementById('filter-day').value = 'ALL';
        renderNodes();
        renderEdges();
      });

      document.getElementById('node-title-input').addEventListener('input', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.title = e.target.value;
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('node-type-select').addEventListener('change', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.type = e.target.value;
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('node-pov-input').addEventListener('input', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.pov = e.target.value;
        refreshFilterDropdowns();
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('node-day-input').addEventListener('input', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.day = e.target.value === '' ? 1 : Number(e.target.value);
        refreshFilterDropdowns();
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('node-status-select').addEventListener('change', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.status = e.target.value;
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('markdown-textarea').addEventListener('input', (e) => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        node.content = e.target.value;
        updateMarkdownStatsAndPreview();
        renderNodes();
        scheduleAutoSave();
      });

      document.getElementById('btn-delete-node').addEventListener('click', () => {
        const node = state.nodes.find(n => n.id === selectedNodeId);
        if (!node) return;
        showConfirm("Delete Beat?", `Delete "${node.title}" and its connections?`, () => deleteNode(node.id));
      });

      document.querySelectorAll('.md-tool-btn').forEach(btn => {
        btn.addEventListener('click', () => applyMarkdownFormatting(btn.getAttribute('data-md-action')));
      });

      document.querySelectorAll('.view-mode-btn').forEach(btn => {
        btn.addEventListener('click', () => setEditorViewMode(btn.getAttribute('data-view-mode')));
      });
      setEditorViewMode(isPortraitNarrowLayout() ? 'write' : 'split');

      document.getElementById('btn-insert-wikilink').addEventListener('click', () => {
        const modal = document.getElementById('wikilink-modal');
        const searchInput = document.getElementById('wikilink-search');
        searchInput.value = '';
        renderWikiLinkPicker('');
        modal.classList.remove('hidden');
        searchInput.focus();
      });
      document.getElementById('btn-close-wikilink').addEventListener('click', () => document.getElementById('wikilink-modal').classList.add('hidden'));
      document.getElementById('wikilink-search').addEventListener('input', (e) => renderWikiLinkPicker(e.target.value));

      document.getElementById('btn-close-edge-modal').addEventListener('click', () => document.getElementById('edge-modal').classList.add('hidden'));
      document.getElementById('btn-save-edge').addEventListener('click', () => {
        const edge = state.edges.find(e => e.id === editingEdgeId);
        if (edge) {
          edge.type = document.getElementById('edge-type-select').value;
          edge.label = document.getElementById('edge-custom-label').value.trim() || edge.type;
          renderEdges();
          updateEditorConnectionsBar();
          scheduleAutoSave();
        }
        document.getElementById('edge-modal').classList.add('hidden');
      });
      document.getElementById('btn-swap-edge').addEventListener('click', () => {
        const edge = state.edges.find(e => e.id === editingEdgeId);
        if (edge) {
          [edge.from, edge.to] = [edge.to, edge.from];
          openEdgeModal(edge.id);
          renderEdges();
          updateEditorConnectionsBar();
          scheduleAutoSave();
        }
      });
      document.getElementById('btn-delete-edge').addEventListener('click', () => {
        state.edges = state.edges.filter(e => e.id !== editingEdgeId);
        document.getElementById('edge-modal').classList.add('hidden');
        renderEdges();
        updateEditorConnectionsBar();
        scheduleAutoSave();
      });

      document.getElementById('btn-continuity-audit').addEventListener('click', openContinuityAuditModal);
      document.getElementById('btn-close-audit').addEventListener('click', () => document.getElementById('audit-modal').classList.add('hidden'));
      document.getElementById('btn-done-audit').addEventListener('click', () => document.getElementById('audit-modal').classList.add('hidden'));

      document.getElementById('btn-compile-md').addEventListener('click', () => {
        generateCompiledMarkdown();
        document.getElementById('compile-modal').classList.remove('hidden');
      });
      document.getElementById('btn-close-compile').addEventListener('click', () => document.getElementById('compile-modal').classList.add('hidden'));
      document.getElementById('compile-include-meta').addEventListener('change', generateCompiledMarkdown);
      document.getElementById('compile-scenes-only').addEventListener('change', generateCompiledMarkdown);

      document.querySelectorAll('.compile-order-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.compileOrderMode = btn.getAttribute('data-compile-order');
          scheduleAutoSave();
          generateCompiledMarkdown();
        });
      });

      document.getElementById('btn-seed-custom-from-day').addEventListener('click', () => {
        state.customNodeOrder = getChronologicalDayOrderedNodes(state.nodes).map(n => n.id);
        scheduleAutoSave();
        generateCompiledMarkdown();
        showToast("Custom order reset to Timeline Day sequence");
      });

      document.getElementById('btn-seed-custom-from-graph').addEventListener('click', () => {
        state.customNodeOrder = getGraphFlowOrderedNodes(state.nodes).map(n => n.id);
        scheduleAutoSave();
        generateCompiledMarkdown();
        showToast("Custom order reset to Story Graph sequence");
      });

      document.getElementById('btn-copy-compiled').addEventListener('click', () => {
        const out = document.getElementById('compiled-markdown-output');
        out.select();
        document.execCommand('copy');
        showToast("Compiled Markdown copied to clipboard");
      });

      document.getElementById('btn-download-compiled').addEventListener('click', () => {
        const filename = resolveFilename('md');
        downloadTextFile(filename, document.getElementById('compiled-markdown-output').value, 'text/markdown');
        showToast(`Downloaded ${filename}`);
      });

      document.getElementById('btn-file-sync').addEventListener('click', async () => {
        if (!window.showSaveFilePicker) {
          showToast("Direct disk sync requires desktop Chrome/Edge — use Encrypted (.swenc) or JSON export");
          return;
        }
        try {
          fileHandle = await window.showSaveFilePicker({
            suggestedName: resolveFilename('json'),
            types: [{ description: 'StoryWeaver JSON', accept: { 'application/json': ['.json'] } }]
          });
          document.getElementById('file-sync-label').textContent = 'Synced ✓';
          await saveProjectNow(false);
          showToast("Linked to local disk file — edits auto-save directly to disk");
        } catch (err) {
          // User cancelled picker
        }
      });

      window.addEventListener('keydown', (e) => {
        if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 's') {
          e.preventDefault();
          saveProjectNow(false);
          showToast("Saved to IndexedDB");
        }
        if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'e') {
          e.preventDefault();
          setEditorViewMode(editorViewMode === 'preview' ? 'split' : 'preview');
        }
        if (e.key === 'Escape') {
          document.querySelectorAll('#edge-modal, #audit-modal, #compile-modal, #wikilink-modal, #confirm-modal, #fullscreen-guide-modal, #color-studio-modal, #project-hub-modal, #passphrase-modal')
            .forEach(m => m.classList.add('hidden'));
        }
      });
    }

    function renderWikiLinkPicker(query) {
      const list = document.getElementById('wikilink-list');
      const q = query.trim().toLowerCase();
      const matches = state.nodes.filter(n => !q || n.title.toLowerCase().includes(q));

      if (matches.length === 0) {
        list.innerHTML = `<div class="p-3 text-center opacity-60">No matching nodes</div>`;
        return;
      }

      list.innerHTML = matches.map(n => `
        <button type="button" data-pick-title="${escapeHtml(n.title)}"
          class="w-full text-left px-3 py-2 rounded-lg hover:bg-black/5 dark:hover:bg-white/5 flex items-center justify-between">
          <span class="font-medium truncate">${escapeHtml(n.title)}</span>
          <span class="text-[10px] opacity-60 shrink-0 ml-2">${escapeHtml(n.type)} • Day ${escapeHtml(n.day)}</span>
        </button>
      `).join('');

      list.querySelectorAll('[data-pick-title]').forEach(btn => {
        btn.addEventListener('click', () => {
          const title = btn.getAttribute('data-pick-title');
          const ta = document.getElementById('markdown-textarea');
          const pos = ta.selectionStart;
          ta.setRangeText(`[[${title}]]`, pos, ta.selectionEnd, 'end');
          document.getElementById('wikilink-modal').classList.add('hidden');
          ta.focus();
          ta.dispatchEvent(new Event('input'));
        });
      });
    }

    document.addEventListener('visibilitychange', () => {
      if (document.visibilityState === 'hidden') flushPendingSave();
    });
    window.addEventListener('pagehide', flushPendingSave);
    window.addEventListener('freeze', flushPendingSave);

    window.addEventListener('DOMContentLoaded', init);
  </script>
</body>
</html>
