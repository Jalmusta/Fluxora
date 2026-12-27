# Frequently asked questions

This FAQ covers common questions about Fluxora, a native macOS download manager built with SwiftUI. For reporting guidance, also see the support information in this repository.

## Which macOS version do I need?

Fluxora requires macOS 14 Sonoma or later. Check the README for the current release and installation notes before reporting a launch problem.

## How do I install Fluxora?

Download the `.zip` from GitHub Releases, verify its SHA-256 checksum, unzip it, and move Fluxora to Applications. If macOS blocks the first launch, follow the Gatekeeper note in the README.

## Can I download files with a command line tool instead?

Yes. Use `FluxoraCLI download <url> [--to <dir>] [--segments <n>]`. There is no rate limit option.

## Can downloads continue after I quit the app?

Fluxora saves download state locally and restores the queue on the next launch. Paused and interrupted downloads can be resumed from the app when the server supports resume.

## Where are downloaded files and settings stored?

Files go to the download folder you choose. The app database is stored at `~/Library/Application Support/Fluxora/fluxora.sqlite3`, and partial downloads use the `.fluxora-partial` suffix, as described in the README privacy section.

## How do I get support?

Search existing issues first. When you open a new issue, include your macOS version, Fluxora version, the type of link or file involved, and the exact error text. Remove private URLs, tokens and personal file names before posting.

## Troubleshooting

### A download is slow or stops partway

Try fewer parallel connections, check whether the server limits speed per connection, and test the same link in a browser. Note whether the problem affects one host or every download.

### A download cannot resume

Some servers do not support range requests, and some links expire. Start a fresh download from a new link if resume fails repeatedly, and include the server response in your report.

### A magnet link or torrent does not start

Add magnet links in the app. If a torrent does not start, first check that aria2 is installed (`brew install aria2`). Seeding is off, and peer discovery may be blocked by your network, so also try a torrent with active seeders.

### A video download fails

Video downloads need both ffmpeg and yt-dlp in /opt/homebrew/bin, /usr/local/bin or /usr/bin. Your shell PATH is ignored. Install them with Homebrew, then retry with a public video and include the error output in a bug report.

### The browser extension does not send downloads to Fluxora

The extension uses the fluxora:// URL scheme and is loaded unpacked. If a download does not arrive, check that the extension is enabled and confirm the download on the confirmation sheet in Fluxora.
