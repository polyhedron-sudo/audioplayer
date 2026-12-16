# Music Import Workflow — Design and Prototype

> Status: design and browser-interface prototype. The prototype demonstrates local selection, review, and client-side validation. It is deliberately not connected to GitHub and is not a completed uploader.

## Purpose and boundary

The import workflow has two separate jobs: let the customer choose exactly which local audio files to include, then transfer only those approved files through a separately authorised upload route. Browser file selection does not grant repository access. A static page must not contain a long-lived GitHub credential.

The standalone prototype demonstrates selection and review. Its core validation logic is reusable. Neither changes the existing reference player or uploads files.

## Customer flow

1. Choose a folder where directory selection is supported, or choose individual files.
2. Review all discovered files, including unsupported items and filename conflicts.
3. Select or deselect individual tracks, or use Select All / Deselect All.
4. Review selected count and aggregate byte size.
5. Confirm repository, branch, and used-songs/ destination through the authorised upload workflow.
6. Inspect existing destination names and obtain current per-file and aggregate limits from the actual upload provider.
7. Confirm the exact selected files and destination before writing.
8. Upload with honest per-file progress and success/failure states. Retry only failed or verified-not-created files.
9. Treat publication as a separate customer-approved action.

File selection is not upload consent. Upload consent is not publication consent.

## File selection and review

Use ordinary browser file inputs: one with multiple and directory-selection attributes such as webkitdirectory where supported, and one for individual files. Do not rely exclusively on the File System Access API. The customer may need to select the folder again for a later import.

A browser selection gives the page access only to the selected File objects. It does not grant the assistant arbitrary filesystem access, GitHub permission, or permanent folder access. A separate supported bridge is required to transfer selected bytes from a browser UI to an assistant-hosted tool. The accept attribute is a picker hint, not validation.

The reference player recognises MP3, M4A, AAC, OGG, OGA, WAV, FLAC, OPUS, and WEBM extensions. Preserve that list, but explain that extension recognition does not guarantee browser codec support.

The player reads a flat used-songs/ directory, not nested subfolders. Compare destination basenames: two different source folders containing song.mp3 collide when flattened. Treat case-only collisions conservatively. Never silently rename, overwrite, or discard a selected file.

Show filename, relative path where available, readable size, supported status, checkbox, duplicate/collision warnings, and MIME inconsistency warnings. MIME is a warning, not a definitive codec verdict. Calculate totals from selected eligible files only.

Do not hardcode universal upload limits. The actual adapter must report limits for its route. If limits are unknown, say so and do not claim size validation is complete. The core validator accepts optional maxFileBytes and maxTotalBytes supplied by that adapter.

## Authenticated upload adapter

Keep credentials and repository writes outside public player code. The UI needs an authenticated adapter with a narrow contract equivalent to:

- getCapabilities(destination): authenticated identity, repository/branch/directory, binary-write support, and actual size limits.
- listDestination(destination): existing filenames for collision checks.
- uploadFile({file, destination, onProgress}): transfer one selected File and resolve only after the provider confirms the write; return a stable path and commit/result identifier.
- Optional verifyFile(path): recheck a file when a timeout leaves the outcome uncertain.

The exact API is environment-specific. Do not assume a connector can accept binary data merely because it can create text files. Confirm that it transports actual bytes and supports the relevant sizes. Do not convert large audio files into chat text or expose credentials in browser source.

If no secure adapter exists, say upload is unavailable and offer a user-controlled alternative, such as GitHub's own authenticated interface. Do not simulate progress or success.

## Progress, failure, and retry

Track each file independently (selected, validating, uploading, uploaded, failed). Show byte progress only when the transport provides meaningful progress events; otherwise show an honest indeterminate state.

For partial failure, retain each file's result, do not re-upload confirmed successes, inspect the destination after an ambiguous timeout, never overwrite a newly discovered collision, and offer retry only for files verified as not uploaded. A sent request is not proof of a completed commit.

## Security and consent

- Never request a GitHub password or personal access token in chat or public HTML/JavaScript.
- Use an authorised connector or secure authentication flow supported by the environment.
- Keep credentials out of logs, URLs, browser storage, generated files, and repository contents.
- Upload only tracks explicitly selected and approved by the customer.
- Confirm repository, branch, target folder, and collision policy before writing.
- Do not publish automatically.

## Prototype and tests

music-import-prototype.html is a standalone interface prototype. It includes folder and individual-file pickers, track review, select/deselect controls, size totals, duplicate detection, and validation messages. Its Upload button remains disabled because no authenticated uploader is connected.

music-import-core.js provides pure extension, inspection, duplicate, byte-formatting, and validation functions. Run its tests with:

    node --test tests/music-import.test.cjs

These automated tests do not exercise a real browser picker, browser permissions, GitHub authentication, binary transfer, or deployment. Those require separate browser and integration tests.

## Decisions before production upload

1. Choose and prove a secure binary upload route for the target assistant/browser environment.
2. Confirm current provider limits through that route.
3. Decide individual-file versus batch commits, balancing progress, commit noise, and recovery.
4. Define the secure bridge from browser-selected files to the uploader (host attachment, connector binary input, or authenticated service).
5. Test folder selection in target desktop browsers and individual-file fallback elsewhere.

Until these are resolved and tested, this is a selection/review experience, not an end-to-end uploader.
