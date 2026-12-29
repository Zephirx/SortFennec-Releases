# SortFennec · Windows x64

**SortFennec creates many collections in your Steam library in one go.**

I have about 35,000 games on Steam. I wanted to spend my evenings picking a game, not dragging thousands of titles into collections. So I built SortFennec.

Sort smarter. Play more. · English and German · Free, closed source, no ads, no account.

**[Download the Windows beta](https://github.com/Zephirx/SortFennec-Releases/releases/tag/v4.0.0-beta.8)** · [Deutsche Anleitung](README.de.md)

## Your first collection

1. Check the ZIP against `SHA256SUMS.txt`: `Get-FileHash -Algorithm SHA256 .\SortFennec-4.0.0-beta.8-win-x64.zip`. Extract it and run `SortFennec.exe` (Windows x64, .NET Framework 4.8). The beta is unsigned, so Windows SmartScreen may warn you. `--demo` shows fictional games.
2. In **Settings**, check the profile name and choose a static Steam collection as your source. It can include games you have not installed.
3. In **Organize**, pick categories and create a preview. Nothing is written yet. Start with one small new collection.
4. Exit Steam with **Steam → Exit**. Closing the window is usually not enough.
5. Choose **Apply to Steam → Review changes**, check profile, names and count, then confirm. Existing names are skipped. **Select all** includes suggestions on every page.
6. Reopen Steam and check **Library → Collections**. After another restart, use **Steam status → Check import history**.

## Saving, applying, undoing

- **Save in SortFennec** keeps a list inside SortFennec only. Steam does not see it.
- **Apply to Steam** edits three local Steam files, after backing them up.
- **Undo Steam** reverts the last import. Use it before Steam starts again. Once Steam has changed the files, remove unwanted collections in Steam.
- After an interruption, keep Steam closed and use **Steam status → Recover interruption**.
- Do not delete Steam queue files to force an import.

## Good to know

This is an experimental importer. It relies on observed, undocumented Steam file formats which a Steam update can change. A successful local write does not confirm Steam Cloud synchronization. Valve has not approved this method. Section 4 of the [Steam Subscriber Agreement](https://store.steampowered.com/subscriber_agreement/english/#4) restricts unauthorized third-party software and automation; decide for yourself whether to use it. No statement about VAC or account safety is made.

Backups stay in `%LOCALAPPDATA%\ShelfPilotPrivate32`. They contain your collection data.

Independent software by Ebersbach Media. No affiliation with or endorsement by Valve. [Feedback](https://github.com/Zephirx/SortFennec-Releases/issues) · [Privacy](PRIVACY.md) · [Impressum](IMPRESSUM.md) · [Support on Ko-fi](https://ko-fi.com/zephirx) (optional, all features stay free)
