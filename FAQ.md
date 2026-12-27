# Frequently asked questions

This FAQ covers common questions about Fluxora, a native macOS download manager built with SwiftUI. For reporting guidance, also see the support information in this repository.

## Which macOS version do I need?

Fluxora requires macOS 26 Tahoe on Apple silicon. Intel Macs are not supported. Check the README for the current release and installation notes before reporting a launch problem.

## How do I install Fluxora?

Download the `.zip` from GitHub Releases, extract it, and move Fluxora to Applications. If macOS blocks the first launch, right-click Fluxora and choose Open, and follow the Gatekeeper note in the README.

## Can I download files with a command line tool instead?

No. There is no command line tool. Use the Fluxora app to add and manage downloads.

## Can downloads continue after I quit the app?

Downloads are interrupted when you quit the app and do not continue automatically. After relaunching Fluxora, resume them manually from the app when the server supports resume.

## Where are downloaded files and settings stored?

Files go to the download folder you choose. Settings and download state are stored in state.json in the app container, as described in the README privacy section.

## How do I get support?

Search existing issues first. Use the issue templates when you open a new issue, and include your macOS version, Fluxora version, the type of link or file involved, and the exact error text. Remove private URLs, tokens and personal file names before posting.

## Troubleshooting

### A download is slow or stops partway

Try reducing the number of segments in Settings (1 to 32 segments), check whether the server limits speed per connection, and test the same link in a browser. Note whether the problem affects one host or every download.

### A download cannot resume

Some servers do not support range requests, and some links expire. Use Resume rather than restarting, because restarting may overwrite the partial file. If Resume fails, remove the download and add it again, and include the server response in your report.

### A magnet link or torrent does not start

Paste the magnet link into Add Download, check that peer discovery is not blocked by your network, and try a torrent with active seeders.

### A video download fails

yt-dlp is bundled with Fluxora, so there is nothing to install separately. Update Fluxora to the latest release, retry with a public video, and include the yt-dlp log and error output in a bug report.

### Is there a browser extension?

Not yet. A browser extension is planned but has not shipped. For now, copy the download link and paste it into Add Download in Fluxora.
