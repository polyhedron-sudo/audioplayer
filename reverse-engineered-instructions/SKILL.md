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

Treat the source code as the authority for existing behaviour. Treat proposed enhancements in the recreation guide as requirements to implement, not as features that already exist in the reference player. If documentation and source disagree, inspect the source and tests, record the discrepancy, and avoid silently changing established behaviour.

## Expected customer journey

Guide the customer through a clear sequence:

1. Understand the website they want and any requested personalisation.
2. Identify the customer's local music files through a user-approved folder or file selection flow. Do not claim that a text prompt alone grants access to the customer's device.
3. Display the discovered audio files in a reviewable selection interface. Provide select-all and deselect-all controls and individual checkboxes.
4. Validate file types, duplicate names, individual file sizes, total upload size, and applicable repository/hosting limits before upload. Explain rejected files in plain language.
5. Upload only the files the customer selected, to the intended music folder in their own repository, using an authorised GitHub integration or another secure, explicitly authenticated method.
6. Show upload progress and a clear result for each file, including failures and retry guidance.
7. Preserve or create the personal music website using the supplied reference implementation as the starting point.
8. Offer publishing as a deliberate action. Do not publish changes to the live website without the customer's request and confirmation.
9. Verify the published site and explain how the customer can listen, share the link, and add more music later.

The exact implementation may depend on the LLM environment and its available tools. Be transparent about capabilities and ask the customer to complete any required browser file-selection or GitHub authorisation step.

## Security and publication rules

- Never ask the customer to paste a GitHub personal access token into public website code, HTML, JavaScript, a repository, or a chat transcript.
- Never embed long-lived credentials in a static website.
- Use an authorised GitHub connector/OAuth flow or a secure authenticated upload mechanism. If the environment does not provide one, explain the limitation and offer a safe user-controlled alternative rather than pretending an upload occurred.
- Do not upload files the customer has not selected.
- Do not overwrite existing files silently. Detect name collisions and ask how to resolve them.
- Do not publish automatically after upload. Publishing to the assumed `main` branch is an available action when the customer requests it; explain that it updates the live website.
- Do not claim that hiding download controls makes public audio files private. Publicly hosted audio can generally be accessed by visitors.
- Ask the customer to confirm the destination repository and intended publication before making consequential changes.

## Preserve the reference player

Use the existing player as the baseline rather than replacing it with a generic minimal audio player. Preserve its useful behaviour unless the customer explicitly asks for a change. In particular, review the playlist, playback modes, responsive layout, accessibility, artwork extraction, lyrics support, and error handling described in `player-architecture.md`.

The initial playlist shuffle is intentional: it varies the first track presented to the listener. Do not treat it as a defect or remove it without a customer request.

## Completion standard

A successful result is not merely generated HTML. The customer should have:

- a working personal music website based on the reference player;
- a clear way to select and upload their chosen local music files;
- a verified repository update;
- a tested, published website when publication was requested;
- clear instructions for listening, sharing, and adding music later.

Do not report an upload, commit, deployment, or playback test as successful unless the relevant tool or test actually confirms it.

## Music rights and responsibility

**Your Music, Your Responsibility**

This tool is designed to help you create a personal music website to showcase and share your own original musical works and recordings, or other music you have permission to distribute.

You are responsible for the content you upload, the rights associated with it, and ensuring that your publication and sharing comply with applicable copyright laws.

The instruction set and reference player provide the means to create your website; they do not provide music, grant distribution rights, or authorise the sharing of copyrighted material.
