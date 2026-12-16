# Recreation and Customisation Instructions

> This document tells an LLM how to use the supplied working player to create and adapt a customer's personal music website. Existing features are documented in `player-architecture.md`; proposed import/upload features are requirements to implement.

## 1. Objective

Create a personal music website from the customer's own downloaded or saved music collection.

The outcome should be a working, attractive, responsive website where the customer can listen to their selected music and share the site with others. It is not a commercial streaming service or a dedicated media server.

Use the supplied `index.html` as the implementation reference. Read `player-architecture.md`, `SETUP.txt`, and `tests/player.test.cjs` before changing the player. Preserve proven features and behaviour unless the customer explicitly requests a change.

## 2. First understand the customer's goal

Establish only the details needed to proceed, such as the desired site name, visual style, optional artist/track metadata, and whether they already have a GitHub repository. Do not burden the customer with technical questions whose answers can be derived from the supplied source or the connected environment.

Explain the intended result in plain language: their own music collection, their own website, and a link they can share.

If they request a "private" music website, explain that ordinary GitHub Pages hosting is public. Do not promise private access without implementing and testing a separate access-control solution.

## 3. Preserve the reference implementation

Treat the existing player as a functional baseline, not a disposable example. Preserve, or deliberately account for:

- single native audio playback;
- playlist discovery and manual configuration;
- play/pause, previous/next, seek, volume, shuffle, and repeat modes;
- intentional initial playlist shuffle;
- natural track advancement;
- embedded MP3 artwork parsing and sidecar image fallback;
- optional same-base-name text lyrics;
- responsive desktop/mobile layout;
- accessibility semantics and keyboard focus;
- error handling and stale asynchronous request protection.

Do not simplify complex working features merely because a shorter implementation is easier to generate. Do not introduce frameworks or dependencies without a concrete reason and customer agreement.

The initial playlist shuffle is intentional. It adds variety to the first track title shown in the playlist; preserve it.

## 4. Local music selection experience

The import workflow must make it easy to select music stored on the customer's device.

### 4.1 Folder and file selection

Provide a clear folder-selection action where supported, using a standard browser file input with directory selection (commonly `webkitdirectory`) and multiple-file selection. Also provide an individual-file selection fallback. Do not rely exclusively on a Chromium-specific File System Access API.

Be transparent that this is a user-initiated selection, not a permanent connection to the folder. The customer may need to select the folder again when adding music later.

Do not claim that an LLM can read arbitrary local files just because the customer described a folder in chat. The actual execution environment must support local file access, browser file selection, or an explicit file upload. If it does not, explain what the customer needs to select or provide.

### 4.2 Track review interface

After selection, scan the selected file list and display supported candidate audio files in a review interface. Include:

- one checkbox per track;
- Select All and Deselect All controls;
- filename and, where available, readable file size;
- a clear indication of unsupported files;
- duplicate-name warnings;
- a selected-track count and estimated total upload size.

Do not upload automatically after scanning. The customer must be able to review and choose the tracks.

### 4.3 Validation

Before upload, validate:

- file extension and, where practical, MIME type;
- individual file size;
- aggregate selected upload size;
- duplicate filenames, including collisions with files already in the destination;
- destination repository and target directory;
- applicable GitHub API, repository, and GitHub Pages constraints.

Do not hardcode an assumed universal size limit. Check current platform constraints and the capabilities of the chosen upload method. Explain rejected files and provide actionable alternatives. Do not silently rename, overwrite, or skip a selected file.

## 5. Import workflow reference and implementation boundary

Use `music-import-workflow.md` as the detailed design for the folder/file selection, review, validation, secure upload adapter, progress, and retry behaviour. The standalone `music-import-prototype.html` demonstrates selection and review; it is not part of the reference player and has no connected uploader. Its Upload control is intentionally disabled until a real, authorised binary-upload adapter is integrated.

The prototype's reusable validation logic is in `music-import-core.js`, with tests in `tests/music-import.test.cjs`. Run those tests with `node --test tests/music-import.test.cjs`. They test pure validation logic, not real browser pickers or GitHub transfers.

The browser's selected `File` objects must be transferred to the authorised upload mechanism through a supported bridge. Do not assume that a chat attachment, browser file picker, local workspace, and GitHub connector can automatically share file bytes or permissions.

## 6. Authenticated GitHub upload

The customer's local file selection and GitHub authorisation are separate steps. Selecting a folder does not authorise repository writes.

Use an authorised GitHub integration/OAuth flow or another secure authenticated upload route supported by the customer's environment. Never put a long-lived personal access token in client-side website code, commit it to the repository, or ask the customer to paste it into a public file.

Upload only the tracks the customer selected and approved. The intended music destination is `used-songs/`, consistent with the reference player. Detect existing filenames before writing. Ask the customer how to resolve collisions; do not overwrite silently.

Show progress and a result for every file. If an upload fails, report which files succeeded and failed, preserve enough information to retry safely, and avoid creating duplicate or partial records.

If the available LLM environment cannot securely authenticate or upload to GitHub, do not pretend it can. Explain the limitation and offer a safe, user-controlled alternative that preserves the customer's ownership and control.

## 7. Website customisation

Allow the customer to personalise the site without damaging playback functionality. Appropriate customisations include:

- website title and subtitle;
- colour palette and visual theme;
- typography and layout details;
- optional artist, album, or track information;
- artwork and background presentation;
- introductory text or personal branding.

Keep the music-list and player logic separate from purely visual changes where practical. Do not remove accessibility labels, keyboard focus, mobile responsiveness, or playback safeguards during visual customisation.

The existing branding is example content, not mandatory branding.

## 8. Publishing and repository workflow

The initial product assumes the customer's website is in their own GitHub repository and that the live site is published from `main`, unless the customer's actual repository configuration indicates otherwise.

Uploading music and publishing the website are distinct actions. Publishing is an optional capability, not an automatic consequence of selecting or uploading files.

When the customer asks to publish:

1. Summarise the files and website changes that will be committed.
2. Confirm the target repository and `main` branch.
3. Explain that publishing updates the live, shareable website and makes the selected public assets accessible.
4. Obtain the customer's confirmation before the consequential publish action.
5. Commit/push the approved changes using authorised access.
6. Check the deployment status where tools permit.
7. Open or provide the published URL and report any deployment delay or failure honestly.

Do not introduce branch-selection complexity in the normal first-run workflow. Do not modify unrelated repository files or branches.

## 9. Testing requirements

Run the supplied regression suite after changes where the environment permits:

```sh
node --test tests/player.test.cjs
```

Add or update tests for new import functionality, including:

- folder selection and individual-file fallback;
- supported and unsupported formats;
- select-all, deselect-all, and individual selection;
- size and duplicate validation;
- upload progress and partial failures;
- authentication failure;
- no upload before customer approval;
- no publication before explicit request and confirmation.

Test the player in real browsers where practical, including desktop and mobile Safari. Simulated audio tests cannot establish that every browser/device supports every codec.

Report exactly which tests ran and their results. Never claim a real device test, upload, or deployment that did not occur.

## 10. Completion checklist

Before declaring the task complete, verify that:

- the customer can select a folder or individual files;
- the track list is understandable and selectable;
- validation occurs before upload;
- only approved tracks are uploaded;
- credentials are handled securely;
- the original player features remain functional;
- the site is responsive and accessible;
- publication occurs only when requested and confirmed;
- the customer knows the public URL and how to add more music.

## 11. Keep the implementation lightweight

Prefer the simplest solution that meets the customer's goal. Do not add a database, dedicated media server, account system, or complex backend unless a real requirement makes it necessary. Explain any unavoidable service, permission, or hosting limitation before proceeding.
