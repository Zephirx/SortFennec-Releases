# SortFennec

**Sort smarter. Play more.** · Windows x64 · Deutsch / English · Freeware

I have about 35,000 games on Steam. I wanted to spend my evenings picking a game, not dragging thousands of titles into collections. So I built SortFennec.

[Download the Windows beta](https://github.com/Zephirx/SortFennec-Releases/releases/tag/v4.0.0-beta.7) · [Deutsche Anleitung](README.de.md) · [Report a problem](https://github.com/Zephirx/SortFennec-Releases/issues)

![SortFennec overview with fictional games](screenshots/overview.png)

## From a library to Steam collections

Choose a static Steam collection as your source. It can include games you haven't installed. Group them by genre, decade, perspective or your own rules. Review the proposed names and games before you write anything.

![Choosing category groups in SortFennec](screenshots/organize.png)

1. Extract the ZIP and run `SortFennec.exe` on Windows x64 with .NET Framework 4.8. Use `--demo` for fictional games.
2. Select your profile and a static source in Settings. In Organize, generate a preview. Start with one small new collection.
3. Exit Steam completely using **Steam → Exit**. Closing the window may leave it running.
4. Choose **Apply to Steam → Review changes**. Check the count. Select all includes suggestions on every page. Existing collection names are skipped when creating new ones.
5. Confirm and wait for completion. Reopen Steam and check **Library → Collections**. Check the import history in Steam status again after a restart.

**Experimental file access.** SortFennec backs up three local Steam files before writing. To undo the last import, keep Steam closed and use the undo control before reopening it. The files must still match the recorded result. If interrupted, keep Steam closed and use recovery in Steam status. Never delete queue files to force an import. Steam updates can change file formats. Local success does not confirm cloud synchronization.

## Find a game you forgot

![Hidden gems in the demo library](screenshots/gems.png)

Screenshots show fictional data from an earlier demo build. Controls may differ. Local artwork depends on the Steam cache.

Free to use, closed source, ad-free, no registration. This repository distributes binaries and documentation. No Steam password or API key required. The beta is unsigned. Verify the ZIP with `Get-FileHash -Algorithm SHA256 .\SortFennec-4.0.0-beta.7-win-x64.zip` against the release checksum.

Independent software by Ebersbach Media. No affiliation with or endorsement by Valve. [Privacy](PRIVACY.md) · [Impressum](IMPRESSUM.md) · [Datenschutz](DATENSCHUTZ.md)

[Support SortFennec on Ko-fi](https://ko-fi.com/zephirx) · Entirely optional. All features are free.
