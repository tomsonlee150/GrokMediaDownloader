# GrokMediaDownloader

**The ultimate Chrome extension for downloading and managing media from Grok AI.**

[![Chrome Web Store](https://img.shields.io/chrome-web-store/v/niebmpjbnghbfnjbbeajlndkjpgpamhi?label=Chrome%20Web%20Store)](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)
[![Chrome Web Store Users](https://img.shields.io/chrome-web-store/users/niebmpjbnghbfnjbbeajlndkjpgpamhi)](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)

## Links

- **Official Website**: [grokmedia.kario-studio.com](https://grokmedia.kario-studio.com)
- **Chrome Web Store**: [Install GrokMediaDownloader](https://chromewebstore.google.com/detail/grok-media-downloader/niebmpjbnghbfnjbbeajlndkjpgpamhi)
- **Publisher**: [Kario Studio](https://grokmedia.kario-studio.com)
- **Pricing**: [Free & PRO Plans](https://grokmedia.kario-studio.com/pricing.html)
- **FAQ**: [Frequently Asked Questions](https://grokmedia.kario-studio.com/faq.html)

## Features

### Whole Library Download
Scan and download your complete Grok Imagine library through Grok's current media backend (post-July-2026), not just the legacy favourites list. Three download sources: Favorites, Tags, or All Generated Media (grouped by conversation). Free accounts can scan the last 7 days; PRO removes the cap.
[Learn more →](https://grokmedia.kario-studio.com/library-download.html)

### 1080p & HD Upgrade
Download the best available rendition (1080p > HD > original) and upgrade videos SD → HD → 1080p across your favorites or your whole library, with a per-tier preview before you start. 1080p upscaling additionally requires a SuperGrok Heavy account.

### Tag-Based Download
Download media from a specific Grok tag (folder). Each tag keeps its own download history and files are organized under `tags/{tagName}/`.

### Custom Filename Templates
Three filename modes: **Grok Native**, **Prompt Based**, or **Custom** (free-form templates with tokens like `{date}`, `{prompt}`, `{quality}`). Available to all users.

### Delete Old (Bulk Delete)
Permanently delete library items generated within a date range, using the same call as Grok's own Saved page. Generated media only; uploads are never touched.

### Video Generation Queue
Automatically queue and track multiple video generation tasks. Monitor progress and download completed videos in batch.
[Learn more →](https://grokmedia.kario-studio.com/video-gen-queue.html)

### Story Mode
Create multi-scene stories with consistent characters. Interactive filmstrip lets you select any frame for continuation. Frame Lock auto-locks your selection and trims on export for seamless transitions.
[Learn more →](https://grokmedia.kario-studio.com/story-mode.html)

### Stream Capture
Capture media in real-time as Grok generates it. No quality loss — get the original HD output.

### Project Downloads
Download entire Grok projects (source image + generated videos) organized in folders.
[Learn more →](https://grokmedia.kario-studio.com/project-download.html)

## Free vs PRO

| Feature | Free | PRO |
|---------|------|-----|
| Generate List (Smart List) | ✅ | ✅ |
| Favorite image download | ✅ | ✅ |
| Download history tracking | ✅ | ✅ |
| Download source selector | ✅ All 3 sources | ✅ All 3 sources |
| Custom Filename Templates | ✅ | ✅ |
| Whole Library Download | Last 7 days | ✅ Full library |
| Video Generation Queue | 50 uses | ✅ Unlimited |
| Date range filter | ❌ | ✅ |
| Video download | ❌ | ✅ |
| HD / 1080p Upgrade | ❌ | ✅ |
| Tag-Based Download | ❌ | ✅ |
| Project downloads | ❌ | ✅ |
| Delete Old (Bulk Delete) | ❌ | ✅ |
| Export / Import data | ❌ | ✅ |
| Stream Capture | ❌ | ✅ |
| Story Mode (Video Studio export) | ❌ | ✅ |

**PRO License**: One-time purchase, lifetime access, 3 devices per key. [Get PRO →](https://grokmedia.kario-studio.com/pricing.html)

## Changelog

Full release notes: [Changelog](https://grokmedia.kario-studio.com/changelog.html)

### v2.6.0 (Latest, 2026-10-26)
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
- Added Stream Capture for real-time video download
- Added HD Upgrade for image quality enhancement
- Added Project Downloads

## Bug Reports & Feature Requests

Found a bug or have a feature idea? Please [open an issue](https://github.com/tomsonlee150/GrokMediaDownloader/issues) on this repository.

When reporting a bug, please include:
- Chrome version
- Extension version (shown in the extension popup)
- Steps to reproduce the issue
- Screenshots if applicable

## Privacy

GrokMediaDownloader respects your privacy. Downloads run entirely in your browser and we do not collect personal data. Activating a PRO key sends only the license key, a random device id and a browser/OS label to our license server. Read our full [Privacy Policy](https://grokmedia.kario-studio.com/privacy.html).

## License

GrokMediaDownloader is proprietary software published by [Kario Studio](https://grokmedia.kario-studio.com). This repository is for issue tracking and documentation only — it does not contain the extension source code.

[Terms of Service](https://grokmedia.kario-studio.com/terms.html)
