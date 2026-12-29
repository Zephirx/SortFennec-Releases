# Local data and optional connections

SortFennec reads local Steam metadata, static collection membership and available play history. Local preferences, rules, saved lists and comparison baselines live in your local user profile. The optional import backs up and edits local Steam files. Backups can contain profile data and collection names. Exports can contain game names, IDs, playtime or personal rule terms. Diagnostic reports contain the app version, counts, flags and fixed status codes without collection keys, account identifiers or paths.

No telemetry or Steam credentials are collected. Optional update checks contact the public SortFennec-Releases repository API on GitHub, which receives the client IP address and the SortFennec user agent. The Steam store, feedback and a configured Ko-fi support page open in the browser. Payment is handled by the external provider.

Use fictional game data for shared screenshots. Leave Steam files, account identifiers, paths and library exports out of public reports.

The display name, profile number and most recently used account are read from Steam's local loginusers.vdf to choose the profile; sign-in names and passwords are not used. Import backups are kept in %LOCALAPPDATA%\ShelfPilotPrivate32, settings and saved lists in %LOCALAPPDATA%\ShelfPilotFree, until you delete them.

Controller: Pascal Ebersbach, Ebersbach Media, Panoramaweg 14, 77955 Ettenheim, Germany, support@ebersbach-media.de. You may request access, correction, deletion or restriction, object where applicable, and complain to a data protection authority. Full details (German): [DATENSCHUTZ.md](DATENSCHUTZ.md).
