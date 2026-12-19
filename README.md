# Nocket · Plan in your pocket

[Open the companion](https://pocket.notjack.au/) · [Firmware and setup](https://pocket.notjack.au/install/)

Use the original Xteink X4 for the day in front of you. Check Today, tick off rhythms and priorities, capture a quick note, read a book and reflect in three lines. Use the browser every few days to review your writing, plan ahead and organise what you carry.

## Getting started

The 0.13.0 trial targets existing Nocket 0.11 and 0.12 installations on CrossPoint. Keep your dictionary. Check the release instructions and back up the whole card before a firmware change. A new reader may need additional setup. Everyday use of the companion requires no firmware download.

1. On the X4 open File Transfer and join the same trusted Wi-Fi network as your phone or computer.
2. Open the companion in your browser, including Chrome on Android. Expand **Connect your X4 over Wi-Fi**, enter the address shown on the reader, and choose **Connect**. Allow local network access if prompted.
3. Keep the tab active and the reader in File Transfer until verification finishes. If the browser blocks local requests, **X4 file manager** opens CrossPoint’s own file browser for direct file transfers.
4. Close File Transfer to return to the reader.

## A manual review

- **Sync** — Copy writing and planner files to this browser. Search saved text by filename or folder. Send revisions as new Inbox notes. Use Backups for a ZIP of supported notes and planning files. Keep a full card backup separately.
- **Plan** — Load the previous browser plan before editing it. Reflect on the past 14 days and enter commitments through 28 days ahead. Google Calendar is an optional reference. Sending replaces the active browser schedule. Local X4 entries stay separate. If the schedule has changed since loading, save your draft elsewhere, reload and reconcile the changes.
- **Write** — Send a note, a single cue card or a deck.
- **Books** — Send DRM-free EPUBs, list the top level of /Books or save a copy back to the phone or computer. Existing filenames are skipped. Other folders are available through the file manager.
- **Wallet** — Prepare static QR codes and monochrome images. Only pin a pass to the sleep screen if it is safe for others to see.

## Privacy and storage

The X4 holds the main copy. Phone and computer snapshots are separate. Changes do not merge automatically. Unsent drafts disappear when a tab closes or reloads. Only use browser copies on trusted devices. Clearing browser storage can remove them.

GitHub Pages hosts the app and public release files. Reader traffic uses local HTTP. The companion remembers the last successful address and whether setup was dismissed. Choosing to show a Google calendar loads an embedded view from Google with the address you enter.

## Hosting

Serve the repository root with GitHub Pages from main. Keep index.html and jszip.min.js together. The latter is used only when preparing ZIP backups.
