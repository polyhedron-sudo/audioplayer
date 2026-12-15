# Setup and Deployment Guide

> Customer-facing guide for turning music already saved on your device into a personal music website. Exact steps may vary slightly with browser and GitHub interface changes.

## 1. What you are creating

You are creating a personal website for your own music collection. You choose the music, customise the website, and control the GitHub repository where the site is stored.

You can listen to your collection through the website and share its link with other people.

This is a lightweight static website, not a commercial streaming subscription or a dedicated media server. You do not need to operate a separate music server.

## 2. What you need

- Music files saved on your computer or another device from which your browser or AI tool can select files.
- A GitHub account and a repository for your website.
- An AI assistant or coding agent capable of working with the supplied instruction set and reference files.
- An authorised way for that agent or its upload workflow to write files to your GitHub repository.
- A browser that supports the selected audio formats.

The instruction package includes the working reference player, its architecture notes, recreation instructions, and tests.

## 3. Create or choose your website repository

Use your own GitHub repository for the website and its music. The initial workflow assumes the site is published from the repository's `main` branch.

If you already have a suitable repository, the agent should inspect it before making changes. If you need a new repository, ask the agent to guide you through creating one and enabling GitHub Pages.

Do not give an AI agent a password or place a long-lived GitHub token in website source code. Use an authorised GitHub connection or a secure upload method supported by the environment.

## 4. Select music from your device

The music import experience should offer two ways to choose files:

- **Choose a folder:** select a folder containing your music, where the browser supports folder selection.
- **Choose individual files:** select particular tracks instead.

Folder selection is a convenient way to scan a collection, but it is not a permanent link to that folder. You may need to select it again when adding more music later.

After selection, the website-building workflow should show a review list. You can select individual tracks, select all, or deselect all. Check the list before proceeding.

## 5. Review and validate the selection

Before anything is uploaded, review:

- which tracks are selected;
- which file formats are supported;
- any files that are too large for the chosen upload route or hosting platform;
- the total size of the selected files;
- filenames that already exist in the destination.

The agent should explain any rejected files. Existing files should not be overwritten or silently renamed. Resolve duplicate names before uploading.

The reference player recognises MP3, M4A, AAC, OGG, OGA, WAV, FLAC, OPUS, and WEBM extensions, but browser codec support varies. MP3 is a broadly compatible choice.

## 6. Upload the selected tracks

Once you approve the selection, the workflow uploads those files to the `used-songs/` directory in your repository.

You should see progress and a result for each file. If some uploads fail, the workflow should identify them and explain how to retry without duplicating successful uploads.

Selecting files on your computer does not itself grant permission to write to GitHub. The upload step requires a separate, authorised GitHub connection or secure upload mechanism.

## 7. Personalise your website

You can ask the agent to customise the website's name, colours, typography, artwork presentation, layout, and introductory text.

The supplied player already includes playlist controls, shuffle and repeat modes, artwork support, optional lyrics, responsive layouts, and accessibility features. Ask the agent to preserve these capabilities while making visual changes.

The initial playlist is shuffled to provide variety in the first track presented. This is intentional.

## 8. Publish your website

Uploading music and publishing the website are separate steps. When you are ready, ask the agent to publish the approved changes.

The initial workflow assumes publication from `main`. Before publishing, the agent should tell you what will change and confirm the destination repository. Publishing updates the live website.

GitHub Pages may take a short time to rebuild and display the latest changes. The agent should check deployment status where possible and give you the website address once it is available.

## 9. Listen and share

Open the published website and test several tracks. Check the playlist, artwork, controls, and layout on a desktop and a mobile device if possible.

You can share the website link with friends and other listeners. Remember that a normal GitHub Pages website and its hosted audio files are public. Anyone who can access the site may also be able to access its music files directly. Hiding download controls does not make the audio private.

If you need a genuinely private music service, ordinary public GitHub Pages hosting is not sufficient by itself; a separate access-control solution would be required.

## 10. Add more music later

When you want to add tracks, select the folder again or choose the new individual files. Review the selection, resolve any duplicate filenames, and upload the approved files.

Ask the agent to publish the additions when you are ready for them to appear on the live website.

## 11. Troubleshooting

### A track does not appear

Check that it is in `used-songs/`, that its extension is supported, and that the file is not hidden in a nested subfolder. The reference player does not recursively scan subfolders.

### A track appears but will not play

The browser or device may not support the audio codec inside the file, even if its extension is recognised. Try a broadly supported format such as MP3.

### Artwork is missing

The player can extract embedded artwork from supported MP3 ID3 tags and can use sidecar images. Check that the file contains embedded artwork or that the matching image is stored alongside the track in the expected form.

### Lyrics are missing

Lyrics are loaded from a `.txt` file with the same base filename as the track, stored alongside it in `used-songs/`.

### An upload fails

Check the reported reason, repository authorisation, filename collisions, file size, and current GitHub limits. Retry only the files that did not upload successfully.

### The published site has not changed

Check whether the repository commit succeeded and whether the GitHub Pages deployment completed. A successful upload or commit does not necessarily mean the live website has finished rebuilding.

## 12. Your music and your responsibility

**Your Music, Your Responsibility**

This tool is designed to help you create a personal music website to showcase and share your own original musical works and recordings, or other music you have permission to distribute.

You are responsible for the content you upload, the rights associated with it, and ensuring that your publication and sharing comply with applicable copyright laws.

The instruction set and reference player provide the means to create your website; they do not provide music, grant distribution rights, or authorise the sharing of copyrighted material.
