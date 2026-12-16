# Pocket Beam

A browser companion for the original Xteink X4 running CrossPoint 2.1.0. The site runs as static files with no build step or backend.

## Connect

1. Open File Transfer on the reader and join the same trusted Wi-Fi network as your phone or computer.
2. Open Pocket Beam, enter the reader's current local IPv4 address or crosspoint.local, and select Connect. Allow local network access if prompted.
3. If your browser restricts HTTP requests from HTTPS pages, select Open on X4. This opens the copy installed under /plugins/pocketbeam/ on the reader. Your draft stays in the first tab.

The editor supports plain text notes, single-screen cue cards, numbered sermon decks, static QR codes, monochrome images and note backups. Keep the tab open until verification finishes. Use Browse Files on the reader after leaving File Transfer.

## Privacy

Only the application files are hosted on GitHub Pages. The app connects to the reader from your browser and remembers the last successful address in browser storage. Unsent drafts are in memory only. Reader traffic uses local HTTP. Close File Transfer when finished.

## Hosting

Serve the repository root with GitHub Pages from main. Keep index.html and jszip.min.js together. The latter is used only when preparing ZIP backups.
