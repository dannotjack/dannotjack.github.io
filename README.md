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

- **Sync** — Preview recent text changes, then keep a temporary copy in this browser. Search by filename or folder. Send a revision as a new Inbox note.
- **Plan** — Load the previous browser plan before editing it. Reflect on the past 14 days and enter commitments through 28 days ahead. Google Calendar is an optional reference. Sending replaces the active browser schedule. Local X4 entries stay separate. If the schedule has changed since loading, save your draft elsewhere, reload and reconcile the changes.
- **Write** — Send a note, a single cue card or a deck.
- **Books** — Send DRM-free EPUBs, list the top level of /Books or save a copy back to the phone or computer. Existing filenames are skipped. Other folders are available through the file manager.
- **Wallet** — Prepare static QR codes and monochrome images. Only pin a pass to the sleep screen if it is safe for others to see.

## Weekly planning · companion 0.15

Open Plan on your phone or computer. Load from X4 reads the last browser schedule, local day entries, dated reflections, open tasks and rhythm history. Use Sync copy works without connecting to the reader if this browser already holds a copy. Loading replaces weekly drafts after confirmation.

Use the arrows to review a week at a time. The three shaded areas represent 10 am–1 pm, 1–4 pm and 4–7 pm. Choose a day to write an entry. Reflect on what to remember and release, then choose up to three priorities. Each week starts on Monday. On a week crossing New Year, select a day in the year you want before editing the year word.

Save word and phrase checks the loaded originals and keeps previous wording in Nocket/Trash before replacing it. Blank fields leave existing text alone. Sending a weekly review creates a new Inbox note. Sending the schedule is a separate action. Review notes and print priorities never change task status.

Print a Pocket Mod previews an eight-panel A4 sheet for the selected week and the next. Use landscape at 100%, no margins, headers or footers. Check overflow warnings before printing. The privacy option hides appointment titles. Priorities, rhythms, the year word and phrase remain visible. Journal entries and private review prompts stay off the sheet.

## Sync and Backup · companion 0.14

**Sync** stores a temporary working copy in IndexedDB. It includes up to 40 recent or undated notes, recent journal entries, active tasks, rhythms and a rolling schedule from 14 days back through 28 days ahead. The copy is capped at 1 MiB of text and 500 files. A new sync replaces this copy after confirmation. Copies expire in 14 days and are removed when the site runs again. Earlier snapshots stay until you replace or clear them.

**Backup** creates a dated ZIP on your computer. On a phone open Sync → More options → Backup. Connect to the X4, review the file list, choose any optional media or preferences, prepare the archive and save it. Select the saved ZIP again for verification. The reminder uses the last verified backup in this browser, not the last download attempt.

The archive holds visible Nocket writing, planner and journal history, IDs, notebook assignments, favourites, cue cards, legacy notes and clippings. Optional extras include EPUBs in /Books and the card root, wallet files and selected display and reading preferences. The archive is private and unencrypted. The 128 MiB limit protects browser memory. Keep a separate card copy for larger collections, dictionaries, hidden files and full recovery.

**Replacement reader** — Extract your trusted ZIP on a computer. Set up an empty compatible Nocket reader first. In Backup choose the extracted folder containing Nocket-backup.json. Review the restore count before confirming. Missing files are staged and verified individually. Conflicts stop the operation. A retry skips identical files. Rebuild the index by holding Back on Today after leaving File Transfer. Preferences are for reference only. Restore has been tested with simulated storage and still needs hardware validation.

## Privacy and storage

The X4 holds the main copy. Phone and computer snapshots are separate. Changes do not merge automatically. Unsent drafts disappear when a tab closes or reloads. Only use browser copies on trusted devices. Clearing browser storage can remove them.

GitHub Pages hosts the app and public release files. Reader traffic uses local HTTP. The companion remembers the last successful address and whether setup was dismissed. Choosing to show a Google calendar loads an embedded view from Google with the address you enter.

## Hosting

Serve the repository root with GitHub Pages from main. Keep index.html and jszip.min.js together. The latter is used only when preparing ZIP backups.
