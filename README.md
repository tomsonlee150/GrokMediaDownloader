# GrokMediaDownloader

**A Chrome extension that downloads your Grok Imagine images and videos in bulk, sorted into folders with the file names you choose.**

Made by Kario Studio. Not affiliated with, endorsed by or sponsored by xAI or Grok.

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/niebmpjbnghbfnjbbeajlndkjpgpamhi?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)
[![Chrome Web Store Rating](https://img.shields.io/chrome-web-store/rating/niebmpjbnghbfnjbbeajlndkjpgpamhi)](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)

## Links

- **Official Website**: [grokmedia.kario-studio.com](https://grokmedia.kario-studio.com)
- **Chrome Web Store**: [Install GrokMediaDownloader](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)
- **Publisher**: [Kario Studio](https://grokmedia.kario-studio.com)
- **Pricing**: [Free & PRO Plans](https://grokmedia.kario-studio.com/pricing.html)
- **FAQ**: [Frequently Asked Questions](https://grokmedia.kario-studio.com/faq.html)

## Features

### Whole Library Download
Scan and download the images and videos you generated in Grok Imagine, sorted into folders by conversation. Free accounts get images from the last 7 days; PRO adds videos and removes the 7-day limit. Files you uploaded yourself are not included.
[Learn more →](https://grokmedia.kario-studio.com/library-download.html)

Two more sources are available: **Tags** and **Favorites**. Favorites reads Grok's older Favorites list. Grok now keeps everything you make in your Library, so to save it all, use the whole library.

### HD & 1080p Upgrade (PRO)
Ask Grok to upscale your videos to 720p in batches, across your whole library or your Favorites, with a count per quality before you start. 1080p also needs a SuperGrok Heavy subscription on your Grok account. Upgrade first, then download: a video you already downloaded from the whole library or a Tag is not downloaded again in the higher quality.

### Tag-Based Download
Download everything in one Grok tag. Each tag keeps its own download history, and files go into a folder named after the tag. Images are free; videos need PRO.

### Custom Filename Templates
Three filename modes: **Grok Native**, **Prompt Based**, or **Custom** (templates with `{date}`, `{time}`, `{datetime}`, `{id}`, `{shortid}`, `{prompt}` and, for videos from Favorites and Tags, `{quality}`). Available to all users.

### Delete Old (PRO)
Permanently delete generated items created in a date range you choose, using the same call as Grok's own Saved page. Dates follow the calendar on your own computer. You see the count and confirm before anything is deleted. Files you uploaded yourself are not touched.

### Video Gen Queue
Click "🎯 Queue" in the popup and keep the queue panel open. Open an image's page on Grok, click the 🎯 button on the page, enter a prompt and click "Add to Queue". Repeat for other images, then click Start in the panel. The extension generates the videos one after another in your Grok tab. Free accounts can generate 50 videos with it; PRO has no limit. The generated videos appear in your Grok library.
[Learn more →](https://grokmedia.kario-studio.com/video-gen-queue.html)

### Stream Capture (PRO)
Turn it on and the extension collects images while Grok generates them on the page. Click "Download Captured" to save them, before you reload or close the tab. Images only.
[Learn more →](https://grokmedia.kario-studio.com/stream-capture.html)

### Group by Project
For Favorites: puts a source image and the videos made from it into one folder. Videos need PRO.
[Learn more →](https://grokmedia.kario-studio.com/project-download.html)

## Free vs PRO

| Feature | Free | PRO |
|---------|------|-----|
| Image downloads (whole library, Tags, Favorites) | ✅ | ✅ |
| Video downloads | ❌ | ✅ |
| Whole library | Images from the last 7 days | ✅ Images and videos, no time limit |
| Conversation and tag folders, custom file names, .json metadata | ✅ | ✅ |
| Download history | ✅ | ✅ |
| Video Gen Queue | 50 videos in total | ✅ No limit |
| Date filter | ❌ | ✅ |
| HD / 1080p Upgrade | ❌ | ✅ |
| Stream Capture | ❌ | ✅ |
| Delete Old | ❌ | ✅ |
| Export / import download history | ❌ | ✅ |

**PRO License**: one-time purchase, 3 devices per key. [Get PRO →](https://grokmedia.kario-studio.com/pricing.html)

## Changelog

Full release notes: [Changelog](https://grokmedia.kario-studio.com/changelog.html)

### v2.6.13 (Latest, 2026-12-30)
- **Fix: Delete Old and the download date range use the dates on your own computer**: a day runs from midnight to midnight where you are. Before, a range could start and end some hours early or late, so items near its first or last day could be left out or included by mistake
- Fix: if a date is only partly filled in, Delete Old and Generate List now ask you to complete it instead of treating that side as unlimited. A side you leave blank still means no limit
- Fix: after Generate List, the popup now asks you to press "Start Download". Before, it could say "Downloading Images" although nothing had started yet
- Fix: files that Chrome did not save are now counted as failed, and the summary says why, for example because the save window was closed or the disk is full. Click the download button again, even if it says "Completed", to retry those images and videos
- If you made a list with a date range before this update, the popup asks you once to click Generate List again. Your download history is kept

### v2.6.12 (2026-12-26)
- **Prompts are saved while they are being fetched**: Generate List now saves them on your computer after every 50 conversations instead of once at the end. If Chrome crashes, or the Grok tab is closed or reloaded, at most the prompts of the last 50 conversations are lost, and the next Generate List reuses the saved ones

### v2.6.11 (2026-12-25)
- **Fix: "Reset Download History" clears the history of the source you selected** (Favorite, Tag or All Generated Media). Before, it only cleared the Favorite history, so files from All Generated Media still counted as downloaded. With Tag selected, it clears the history of all tags. With All Generated Media selected, the saved prompts are cleared too and fetched again when needed. After a reset, click Generate List again
- Fix: the download button no longer switches back to "Stop Download" after a download has finished
- Fix: Delete Old only deletes the items on the list you confirmed. If a scan in another Grok tab has replaced that list, nothing is deleted and you are asked to scan again
- Fix: with an empty Custom filename template, videos from Favorites and Tags, and files saved with Group by Project, get a default name instead of "null"
- Fix: HD Upgrade no longer opens Grok's Saved page when it finishes, so it no longer interrupts a download, a scan or the queue running in the same tab
- Story Mode's side panel now says that it is out of service and lists what still works. Saved storyboards are not deleted

### v2.6.10 (2026-12-22)
- Fixed: in the free version, "2. Start Download" no longer turns grey for All Generated Media after you cancel the summary or close the popup during the scan. "Stop Download" also works again for free users while such a download is running

### v2.6.9 (2026-12-15)
- **Video Gen Queue and HD Upgrade wait their turn**: Grok now runs one generation at a time per account. When Grok is busy, the queue and HD Upgrade wait and send the same item again instead of failing at once
- **Video Gen Queue works again** on Grok's new post-page editor, and your video length, resolution and mode settings reach Grok again
- The planned pause every 250 videos no longer runs long when the screen is locked or the tab is in the background
- Generate List shows how many newer items it has checked when you pick an older date range
- Story Mode's popup entry is hidden: on Grok's new editor its submit button edits an image instead of making a video

### v2.6.8 (2026-12-13)
- Simplified Chinese interface; Traditional Chinese wording fixes

### v2.6.7 (2026-12-10)
- The popup no longer loads the extension's scripts into sites other than grok.com
- A download that finishes within a second or two shows its summary in the open popup

### v2.6.6 (2026-12-09)
- One-time card about Grok Media Manager, our extension for searching, tagging and sorting a Grok library

### v2.6.5 (2026-12-08)
- The download summary shows the real totals and appears once per run
- The rating card no longer appears right after a download with failures

### v2.6.4 (2026-11-29)
- One-time "rate us / report a problem" card after three downloads without failures; popup link to Grok Media Manager

### v2.6.3 (2026-11-23)
- **Works on any grok.com page**, including grok.com/library, after Grok moved Imagine into its main app

### v2.6.2 (2026-11-11)
- Reopening the popup during your very first library scan shows the live progress again

### v2.6.1 (2026-11-02)
- Correct progress bar with an estimated time left
- Delete Old's scan keeps running when the popup is closed; nothing is deleted without your confirmation
- Library scans wait longer and retry when Grok limits requests
- Activation falls back safely if the license server answers in an unexpected format

### v2.6.0 (2026-10-26)
- **License activation moves to Kario's own license server**; existing keys keep working. Already-activated devices need nothing. On a new computer or after a reinstall, enter the same key you received by email. If the license server cannot be reached, the extension falls back to the original Lemon Squeezy activation by itself
- **Device slots counted sensibly**: each key covers 3 devices. A fixed device id in Chrome sync storage means reinstalling on the same computer no longer uses up a slot, and removing the extension frees its slot. The popup shows the masked key and "Devices: n / 3"
- **Clear activation errors in all six languages**: invalid key, key for a different product, device limit reached, key disabled after a refund, server unreachable
- Keys in the new `GMD-XXXX-XXXX-XXXX-XXXX` format are accepted alongside existing UUID keys. No new permissions
- Includes the v2.5.7 changes below (not published separately)

### v2.5.7 (included in v2.6.0)
- **Fix: Delete Old (formerly "Remove Old") reads the new media library** — it used to scan Grok's old favourites list, which stopped receiving new media in July 2026, so a recent date range found nothing. It now scans the same library as Whole Library Download (generated media only, never uploads) and deletes with the same call as Grok's Saved page. Removing from Saved is a permanent delete
- **Renamed and simplified**: "Remove Old" → "Delete Old", "Bulk Remove" → "Bulk Delete". "Batch Select & Delete", "Remove All", "Last N hours" and "Also delete posts" were removed — Grok's own Saved page has Select → Delete

### v2.5.6
- Chrome Web Store resubmission of v2.5.5 with an unused FFmpeg wrapper removed. No functional change

### v2.5.5
- **Fix: tag downloads returned only the newest file** — tags are now read from both of Grok's tag stores (old and new) and merged
- **Fix: prompts missing from metadata, filenames and folder names** — Grok removed prompts from the library listing in September 2026; they are now recovered from each generating conversation, with a persistent cache so regenerating a list is fast
- Prompt recovery only runs when your filename / metadata settings need it

### v2.5.1
- **Fix: default download and upgrade source is now the whole library** — Grok's July 2026 backend change left the legacy Favorites list without newly generated media ("Generate list finds nothing", "HD upgrade says everything is already upgraded")
- The download source selector is free for everyone; free accounts can scan the whole library capped to the last 7 days

### v2.5.0
- **New: "All Generated Media (by Conversation)" source** — reads your complete library through Grok's current API, with per-conversation folders
- **New: 1080p support** — download the best rendition and upgrade SD → HD → 1080p (1080p needs SuperGrok Heavy)
- **New: HD upgrade across your whole library**, with a per-tier breakdown and a cancellable scan
- Meaningful filenames for library downloads; stable, repeatable scan results; adaptive throttling so 8,000+ item libraries scan to completion

### v2.4.0
- Security and reliability hardening: escaped side-panel text, validated cross-window messages, safer IndexedDB writes, download history that survives parallel tabs, Video Studio export watchdog

### v2.3.6
- **New: configurable Queue generation timeout** (default 180 s, range 30–600 s)
- Generate List keeps partial results when a scan is interrupted
- Faster scans when a start-date / "last N hours" filter is set

### v2.3.5
- **New: auto-clean Chrome download history** after bulk downloads to prevent Chrome's download database from bloating (files on disk are untouched); manual "Clear Chrome Download History" button
- Fix: popup scroll bounced back during rate-limit cooldown

### v2.3.0
- **Tag-Based Download**: Download media by tag folder with separate download history per tag
- **Custom Filename Templates**: Three-mode filename selector (Grok Native / Prompt Based / Custom with tokens)
- **Frame Lock & Trim**: Select any frame via filmstrip for video continuation, auto-trim on export for seamless transitions
- **Queue fixes**: Fixed video post page redirect loop, "Make Video" button disabled state, and retry logic
- **HD Upgrade**: Proper await for upscale requests with rate limit handling and accurate failure tracking
- **Download abort**: Fixed cancel button state not updating properly

### v2.2.6
- Video download rate limit protection (auto-pause every 250 videos to avoid Grok 429 errors)
- Improved button naming (Clear Download Preview List / Reset Download History)
- Resume progress display (X/Y completed, click to continue)
- Button shows "Continue Download" after interruption
- Generate List real-time progress display
- Fixed 64MB Chrome messaging limit with large media items
- Memory usage optimization

### v2.2.5
- Bug fixes and performance improvements

### v2.2.0
- Added Video Generation Queue feature
- Multi-video batch generation and download

### v2.1.0
- Added Story Mode for multi-scene narratives
- Consistent character generation across scenes

### v2.0.0
- Major UI overhaul
- Added Stream Capture
- Added HD Upgrade
- Added Project Downloads

## Bug Reports & Feature Requests

Found a bug or have a feature idea? Please [open an issue](https://github.com/tomsonlee150/GrokMediaDownloader/issues) on this repository.

When reporting a bug, please include:
- Chrome version
- Extension version (shown in the extension popup)
- Steps to reproduce the issue
- Screenshots if applicable

## Privacy

GrokMediaDownloader respects your privacy. Scanning and downloading run in your browser, and your prompts, images and videos are never sent to us. Activating a PRO key sends the license key, a random device id, a browser/OS label and the extension version to our license server; older Lemon Squeezy keys are also checked with Lemon Squeezy. If you uninstall after activating, Chrome opens a page on our server that frees your device slot. Read our full [Privacy Policy](https://grokmedia.kario-studio.com/privacy.html).

## License

GrokMediaDownloader is proprietary software published by [Kario Studio](https://grokmedia.kario-studio.com). This repository is for issue tracking and documentation only — it does not contain the extension source code.

[Terms of Service](https://grokmedia.kario-studio.com/terms.html)
