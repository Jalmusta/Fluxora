# Frequently asked questions

This FAQ covers common questions about Fluxora, a native macOS download manager built with SwiftUI. For reporting guidance, also see the support information in this repository.

## Which macOS version do I need?

Fluxora requires macOS 14 Sonoma or later. Check the README for the current release and installation notes before reporting a launch problem.

## How do I install Fluxora?

Download the latest `.dmg` from GitHub Releases, open it, and drag Fluxora to Applications. If macOS blocks the first launch, follow the Gatekeeper note in the README.

## Can I download files with a command line tool instead?

Yes. The README documents the `fluxora-dl` command for terminal based downloads, including output path, connection count and rate limit options.

## Can downloads continue after I quit the app?

Fluxora saves download state locally and restores the queue on the next launch. Paused and interrupted downloads can be resumed from the app when the server supports resume.

## Where are downloaded files and settings stored?

Files go to the download folder you choose. App settings, history and download state are stored locally under your user Library folder, as described in the README privacy section.

## How do I get support?

Search existing issues first. When you open a new issue, include your macOS version, Fluxora version, the type of link or file involved, and the exact error text. Remove private URLs, tokens and personal file names before posting.

## Troubleshooting

### A download is slow or stops partway

Try fewer parallel connections, check whether the server limits speed per connection, and test the same link in a browser. Note whether the problem affects one host or every download.

### A download cannot resume

Some servers do not support range requests, and some links expire. Start a fresh download from a new link if resume fails repeatedly, and include the server response in your report.

### A magnet link or torrent does not start

Confirm that Fluxora is set to handle magnet links, check that peer discovery is not blocked by your network, and try a torrent with active seeders.

### A video download fails

Check that the optional `yt-dlp` helper is installed and current, then retry with a public video. Include the helper version and error output in a bug report.

### The browser extension does not send downloads to Fluxora

Confirm that the extension is enabled, that Fluxora is running or can be launched, and that the browser has permission to communicate with the native messaging host.
