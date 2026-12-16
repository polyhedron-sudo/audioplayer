# Player Architecture and Behaviour

> Status: initial reverse-engineering reference. This document describes the existing reference application. It distinguishes verified existing behaviour from proposed product enhancements.

## 1. Product purpose

The reference application is a lightweight, browser-based personal music website. It lets a visitor listen to a collection of audio files through a custom playlist and player interface. The intended product extends this foundation so a customer can turn music already saved on their device into their own personal, shareable website.

The guiding product principle is:

> Turn your downloaded and saved music into your own personal music website. Listen to your collection and share it with others.

The existing player is the working reference implementation. Local folder selection, track selection for upload, and authenticated repository uploads are proposed additions; they are not features of the existing player.

## 2. Application architecture

- The application is a single-page implementation in the root `index.html`.
- HTML, CSS, and vanilla JavaScript are contained in that file.
- It has no framework or package dependency for the player itself.
- Playback uses the browser's native `<audio>` element.
- The application is designed for static hosting, with GitHub Pages as the documented deployment target.
- The music collection is stored in the repository separately from the player, in `used-songs/`.

This separation lets the customer update the music collection without having to rewrite the player application.

## 3. Hosting, music storage, and configuration

### 3.1 GitHub Pages model

The site is served as a static website. Audio files placed in `used-songs/` are served as public website assets. The player discovers available tracks through the GitHub Contents API unless a manual track configuration is supplied.

A public GitHub Pages site is not private storage. Visitors who can access the site may also be able to access the audio asset URLs. Do not describe the reference deployment as private or password-protected.

### 3.2 Configuration

The JavaScript `CONFIG` object supports owner, repository, branch, and optional explicit track configuration. Defaults can be derived from the GitHub Pages hostname and path.

Manual track configuration can provide metadata such as filename, title, artist, information, and artwork. When manual tracks are configured, the player uses that list instead of discovering the collection through the GitHub API. Filenames must match the stored files exactly, including case and extension. Note that initialization shuffles the track array after either manual configuration or API discovery, so the order written in `CONFIG.tracks` is not preserved as a guaranteed playback order.

### 3.3 Track discovery

The automatic discovery path reads files from `used-songs/`. Discovery is for files in that folder; it does not recursively scan nested subfolders. Image files can be used as supporting artwork rather than treated as audio tracks.

The application sorts discovered tracks naturally by filename, then shuffles the initial playlist order. The initial shuffle is intentional and provides variety in the first track presented. Preserve this behaviour unless the customer requests otherwise.

The repository also contains an `unused-songs/` directory. Its presence should not be confused with the active playback collection: the player reads from `used-songs/`.

## 4. Supported audio formats

The player recognises these file extensions:

- MP3
- M4A
- AAC
- OGG
- OGA
- WAV
- FLAC
- OPUS
- WEBM

Recognising an extension does not guarantee that every browser can decode every codec. Actual playback depends on browser and device codec support. The website should report playback errors clearly rather than imply every listed format works on every device.

## 5. Playback model and controls

The player uses one native audio element. It does not create a second player or hand playback off to a Web Audio implementation.

The interface supports:

- play and pause;
- next and previous track;
- seek/progress control;
- volume control;
- shuffle;
- repeat off, repeat playlist, and repeat one;
- selecting a playlist track to begin playback.

The Next action selects the next track and starts playback. Previous also selects the previous track and starts playback. Both behaviours are confirmed by the current regression tests. Natural track endings advance through the playlist, subject to repeat mode. Repeat-one restarts the current track.

Shuffle is designed to visit tracks without immediately repeating them within a cycle; when repeat-playlist is active, a new shuffled cycle can begin after the current one is exhausted. The initial playlist order is shuffled to vary the starting track.

There is no autoplay on initial page load: the visitor must initiate playback. The native audio element is configured with metadata preloading and a download-control hint, and the application suppresses the ordinary context menu. These interface choices do not make publicly hosted audio files inaccessible or private.

## 6. Embedded artwork and sidecar images

A significant feature of the reference player is its MP3 embedded-artwork extraction.

The implementation supports ID3v2.2, ID3v2.3, and ID3v2.4 artwork parsing, including APIC/PIC frames, front-cover preference, UTF-16 description handling, and tag/frame unsynchronisation handling. It uses byte-range requests and includes safeguards such as abort/timeouts, an 8 MB maximum tag size, and a bounded cache (up to 24 items / 16 MB).

Sidecar image files provide a fallback when embedded artwork is unavailable. Preserve this capability when recreating the player; do not replace it with a simplistic filename-only artwork lookup without an explicit decision.

## 7. Lyrics

Lyrics are supported through a text file with the same base name as the audio track and a `.txt` extension, stored alongside the music in `used-songs/`.

Lyrics are loaded on demand. On desktop, the panel can open automatically when lyrics are available. Stale requests are aborted or ignored so that lyrics from a previously selected track are not displayed for the current track.

Lyrics are rendered as text content, not interpreted as HTML markup.

## 8. Responsive layout and accessibility

The reference application includes:

- a dark green and charcoal visual theme;
- current "The Soundtrack" / "BAF Soundtrack" branding;
- responsive desktop and mobile layouts;
- desktop playlist and transport controls;
- a mobile-oriented sticky bottom transport arrangement;
- a volume slider hidden on mobile, where device volume controls are expected;
- ARIA labels and live status announcements;
- visible keyboard focus;
- current-track state in the playlist.

The branding is an example and should be customisable for each customer's personal website. Preserve the responsive and accessibility behaviour when adapting the design.

## 9. Error handling and defensive behaviour

The implementation handles empty or unavailable track lists by displaying messages and disabling relevant controls. It also guards against stale asynchronous playback errors and stale artwork/lyrics responses, so late network responses do not incorrectly update the newly selected track.

These safeguards are part of the working implementation and should be retained during recreation.

## 10. Original setup and automated tests

The repository includes:

- `SETUP.txt` — original deployment and configuration notes;
- `tests/player.test.cjs` — automated regression tests;
- `.github/workflows/move-songs.yml` — a manually triggered workflow for moving eligible root-level MP3 files into `used-songs/`.

The test suite is run with:

```sh
node --test tests/player.test.cjs
```

The current `tests/player.test.cjs` contains 32 test declarations. `SETUP.txt` still reports 30, so that count in the setup notes is stale. The tests use simulated DOM, audio, and network behaviour; they are not a substitute for real playback tests in desktop browsers and mobile Safari.

The GitHub Actions workflow is separate from the proposed customer upload experience. It moves root-level MP3 files (including uppercase `.MP3`) into `used-songs/`, avoids overwriting an existing destination file, and can stop on a duplicate. It does not provide a local folder picker, per-track checkbox selection, general-format upload, or a progress UI. Do not run it as part of customer setup without understanding its effects.

## 11. Proposed enhancements — not present in the reference player

The product instruction set should guide an agent to add a simple customer-facing music import workflow:

1. Let the customer choose a local folder where supported, or select individual files.
2. Display candidate audio files in a review list with individual checkboxes, Select All, and Deselect All.
3. Validate formats, duplicate filenames, individual file sizes, aggregate upload size, and current GitHub/hosting constraints before upload.
4. Upload only selected and approved files to the customer's repository using authorised GitHub access.
5. Show per-file progress, success, and failure information.
6. Offer publishing as an explicit action, not an automatic side effect of file selection or upload.

A browser file picker requires the customer to select the files or folder. A text prompt alone does not grant an LLM access to the local filesystem. The browser selection mechanism and the authenticated GitHub upload mechanism are separate capabilities and both must be addressed.

## 12. Source of truth and maintenance

When a behaviour is uncertain, inspect the current `index.html` and relevant tests rather than relying on this summary alone. Update this document when the reference implementation changes. Keep existing behaviour and proposed enhancements clearly separated.
