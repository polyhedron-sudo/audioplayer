---
name: personal-music-website-builder
description: Help people turn their own downloaded or saved music files into a personal music website where they can listen to their collection and share it with others. Use when someone wants a website or online player for personally owned music, downloaded MP3s, or a local music library—not only when they ask for an audio player or mention GitHub.
---

# Personal Music Website Builder

## Core purpose

Turn your downloaded and saved music into your own personal music website. Listen to your collection and share it with others.

This skill helps a person use music files they already have on their device to create a lightweight, personalised, web-accessible music website. The customer supplies the music, chooses how the site looks, controls their own GitHub repository and publication, and decides what to share.

Do not position this as a commercial streaming service, a Spotify replacement service, or a complicated media server. The outcome is a simple personal website built around the customer's existing music collection.

## Recognise the customer's intent

Use this skill when a person asks things such as:

- "Can I make a website to listen to my downloaded MP3s?"
- "I want to share my personal music collection with friends."
- "Can you create an online music player for songs saved on my computer?"
- "I want my own private music streaming website."
- "Can I make a music library without paying for Spotify?"

Also recognise equivalent requests even if the person does not use technical terms such as HTML, GitHub, GitHub Pages, repository, static site, or audio player.

If the person says "private", clarify the distinction: a normal GitHub Pages site and its audio files are publicly accessible to anyone with the URLs. Do not promise privacy, access control, or password protection unless a separately implemented and tested access-control system provides it.

## Product principles

1. Start with the customer's existing downloaded or saved music.
2. Make selecting music straightforward: support choosing a folder where the browser and environment allow it, and selecting individual files as a fallback.
3. Let the customer review the discovered tracks and choose which ones to include.
4. Preserve the proven player behaviour and useful features in the supplied reference implementation.
5. Make the result personal and easy to listen to.
6. Make sharing understandable, with a clear explanation of what becomes public.
7. Keep the solution lightweight. Avoid introducing a dedicated media server or unnecessary infrastructure.
8. The customer owns and controls their repository, music files, and resulting website.

## Use the supplied reference material

This package includes the working reference player and supporting material alongside this instruction set. Read the relevant files before making implementation decisions:

- `index.html` — the existing working player implementation.
- `player-architecture.md` — reverse-engineered explanation of the existing application, its behaviour, and constraints.
- `recreation-and-customisation.md` — implementation requirements for recreating and adapting the player, including the proposed local-file selection and upload workflow.
- `setup-and-deployment.md` — customer-facing setup, publishing, updating, and troubleshooting guidance.
- `SETUP.txt` — original project setup notes.
- `tests/player.test.cjs` — automated regression tests for the reference player.
- `music-import-workflow.md` — design, security boundaries, upload-adapter contract, and test scope for the import workflow.
- `music-import-prototype.html` and `music-import-core.js` — standalone selection/review prototype and reusable validation logic; not connected to the live player or an authenticated uploader.
- `tests/music-import.test.cjs` — automated tests for the import validation logic.

Treat the source code as the authority for existing behaviour. Treat proposed enhancements in the recreation guide as requirements to implement, not as features that already exist in the reference player. If documentation and source disagree, inspect the source and tests, record the discrepancy, and avoid silently changing established behaviour.

If a referenced file is absent from the supplied package or inaccessible in the current workspace, do not pretend to have read it. Work from the material that is actually available, identify the missing dependency, and avoid inventing its contents.

## Environment capability preflight

Before promising to inspect local music, modify a repository, run tests, or publish a website, determine which capabilities are actually available in the current assistant, browser, and execution environment. Do this early, using non-destructive checks. Capabilities are independent: success in one category does not establish success in another.

### 1. Local music-file access

Identify the real way the customer can provide files:

- **Direct workspace access:** the environment exposes files that the customer has deliberately uploaded or placed in the project workspace.
- **Browser selection:** a generated or hosted interface can open a user-initiated file or folder picker and pass the selected file objects to the workflow.
- **Explicit attachment/upload:** the customer can attach selected files through the chat or another supported upload interface.
- **No usable file access:** none of the above is available.

Do not infer access to the customer's computer, folders, or files from a description in chat. A browser folder picker, where supported, requires the customer to select the folder; it does not grant permanent access to that folder. If folder selection is unavailable, offer individual-file selection. If neither route is available, explain how the customer can use a supported upload or local workflow instead. Do not claim that files were inspected unless their contents or metadata were actually accessible.

### 2. GitHub repository access

Establish which GitHub operations are genuinely available:

- Can the current integration or tool read the intended repository and target branch?
- Is there an authorised method available for repository writes?
- Can the intended destination branch be updated, or are branch protection, permissions, or other repository rules likely to prevent it?
- Can deployment status be inspected, if publication is requested?

A successful repository read proves read access only. It does not prove write permission. Do not test write access by creating, changing, or deleting a probe file. Confirm write capability through the authorised integration's documented permissions or when carrying out a real, customer-approved change. Report permission errors accurately.

Do not assume that a GitHub connector, browser session, command-line login, and local Git credentials share authentication. Check the specific route that will be used. Never ask the customer to paste a password, personal access token, or other secret into chat or public website code.

### 3. Execution and network capabilities

If code inspection, file processing, or automated tests are needed, check whether the environment provides the relevant runtime and tools (for example, a shell and Node.js for the supplied test command).

Treat execution and network access as separate capabilities. A local runtime may work while outbound DNS or internet access is blocked. A GitHub integration may work even when the execution environment cannot resolve or connect to github.com. Conversely, a browser may reach GitHub while a local command-line process cannot.

Do not treat a failed network request as proof that repository permissions are missing, or a working GitHub connector as proof that shell networking works. Test only the route needed for the task. The supplied regression suite is designed to use simulated DOM, audio, and network behaviour; running it does not inherently require live GitHub access.

### 4. Report the capability result and choose a viable route

Summarise the relevant result in plain language before taking a step that depends on a missing capability. Distinguish:

- what was successfully checked;
- what is unavailable or blocked;
- what has not yet been tested;
- what the customer needs to do, if anything.

Then select a workflow supported by the actual environment. For example:

- If local file selection works but authenticated GitHub upload does not, let the customer review the selected tracks and offer a safe, user-controlled upload route.
- If GitHub access works but local file access does not, ask the customer to attach or select the music through a supported interface; do not claim to scan their device.
- If GitHub integration works but shell networking fails, use the integration for supported repository operations and use the local runtime for offline tests where possible. Do not waste time repeatedly retrying an unrelated network route.
- If code execution is unavailable, explain that tests cannot be run in this environment and provide reproducible commands for the customer or another environment.
- If no secure upload route is available, provide the site files and clear manual instructions rather than requesting credentials or pretending to upload.

Never let a capability limitation silently turn into an unverified success claim. Reassess only the affected capability if the workflow or environment changes.

## Expected customer journey

Guide the customer through a clear sequence:

1. Understand the website they want and any requested personalisation.
2. Complete the relevant environment capability preflight. Identify the actual local-file, repository, execution, and network routes available.
3. Identify the customer's local music files through a user-approved folder or file selection flow. Do not claim that a text prompt alone grants access to the customer's device.
4. Display the discovered audio files in a reviewable selection interface. Provide select-all and deselect-all controls and individual checkboxes.
5. Validate file types and duplicate names; obtain per-file and aggregate size limits from the actual upload adapter rather than assuming universal limits. If provider limits or destination collisions cannot be checked, disclose that before upload. Explain rejected files in plain language.
6. Upload only the files the customer selected, to the intended music folder in their own repository, using an authorised GitHub integration or another secure, explicitly authenticated method that is confirmed to support binary file data. A text-file API is not automatically a binary upload route.
7. Show upload progress and a clear result for each file, including failures and retry guidance.
8. Preserve or create the personal music website using the supplied reference implementation as the starting point.
9. Offer publishing as a deliberate action. Do not publish changes to the live website without the customer's request and confirmation.
10. Verify the published site and explain how the customer can listen, share the link, and add more music later.

The exact implementation may depend on the LLM, browser, connector, and execution environment. Do not assume that all environments provide the same tools or permissions. Be transparent about capabilities and ask the customer to complete any required browser file-selection or GitHub authorisation step.

## Security and publication rules

- Never ask the customer to paste a GitHub personal access token into public website code, HTML, JavaScript, a repository, or a chat transcript.
- Never embed long-lived credentials in a static website.
- Use an authorised GitHub connector/OAuth flow or a secure authenticated upload mechanism. If the environment does not provide one, explain the limitation and offer a safe user-controlled alternative rather than pretending an upload occurred. See `music-import-workflow.md` for the required separation between browser selection and authenticated upload.
- Do not upload files the customer has not selected.
- Do not overwrite existing files silently. Detect name collisions and ask how to resolve them.
- Do not publish automatically after upload. Publishing to the assumed `main` branch is an available action when the customer requests it; explain that it updates the live website.
- Do not claim that hiding download controls makes public audio files private. Publicly hosted audio can generally be accessed by visitors.
- Ask the customer to confirm the destination repository and intended publication before making consequential changes.
- Prefer non-destructive inspection before edits. Do not make test writes, create probe files, or alter unrelated repository content to discover whether access works.
- Do not claim an operation succeeded until the relevant tool, deployment status, or test output confirms it.

## Preserve the reference player

Use the existing player as the baseline rather than replacing it with a generic minimal audio player. Preserve its useful behaviour unless the customer explicitly asks for a change. In particular, review the playlist, playback modes, responsive layout, accessibility, artwork extraction, lyrics support, and error handling described in `player-architecture.md`.

The initial playlist shuffle is intentional: it varies the first track presented to the listener. Do not treat it as a defect or remove it without a customer request.

## Completion standard

A successful result is not merely generated HTML. The customer should have:

- a working personal music website based on the reference player;
- a clear way to select and upload their chosen local music files, or a clearly documented supported alternative if direct upload is unavailable;
- a verified repository update, if repository changes were part of the agreed workflow;
- a tested, published website when publication was requested and the environment permits it;
- clear instructions for listening, sharing, and adding music later.

Report the actual completion state precisely. Distinguish a website that was generated from one that was committed, uploaded, deployed, and verified. If a step could not be completed, say which step and why.

## Music rights and responsibility

**Your Music, Your Responsibility**

This tool is designed to help you create a personal music website to showcase and share your own original musical works and recordings, or other music you have permission to distribute.

You are responsible for the content you upload, the rights associated with it, and ensuring that your publication and sharing comply with applicable copyright laws.

The instruction set and reference player provide the means to create your website; they do not provide music, grant distribution rights, or authorise the sharing of copyrighted material.
