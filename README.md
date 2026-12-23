# DataMan File Manager

Free offline Android file manager — dual panes, archives, built-in editor, FTP & Wi‑Fi transfer, Android/data via Shizuku. No ads, no tracking, no Google, no root required for normal use.

- **Website:** http://dataman-pjt.xo.je/
- **Release:** r.1.0-10.81
- **Contact:** dataman.pjt@atomicmail.io (subject: DataMan)

## Support

Optional. Email dataman.pjt@atomicmail.io with subject **DataMan donate** — details arranged privately, or use the [website feedback page](http://dataman-pjt.xo.je/feedback.php).

## Security

Report vulnerabilities by email only (subject: **DataMan security**), not in public issues.

## Status

Works for daily use. Tested on HyperOS 3; behavior on other Android versions may vary. Please report issues.

The app is considered feature-complete. Suggestions for improvements and DML logs are welcome.

> **Upgrade note:** Save your settings, fully reinstall the app, then import the saved settings.

<details>
<summary>Complete feature list</summary>

### 1. General information and operating modes

- Android file manager for local files, archives, FTP, Wi‑Fi transfer, built-in editor/viewer, and utility tools.
- Normal mode uses Android permissions, including **All files access** (`MANAGE_EXTERNAL_STORAGE`).
- Shizuku / Shizuku+ mode provides extended access through Shizuku/UserService for operations requiring privileged access.
- Dedicated **App/Shizuku status** screen/action with diagnostics; the Shizuku button can be hidden in settings.
- Localizations: English, Russian, Spanish, French, German, Chinese, plus support for language mods.
- Can act as a file manager, Open with handler, Share receiver, APK/XAPK/mod installer, text editor/table viewer, and ZIP/JAR archiver through intent filters.
- Handles orientation, screen size, keyboard, and `uiMode` configuration changes.
- Light/dark/system themes with theme and accent settings.
- `.dmm` language/theme mods through the separate Mods module.
- There is no in-app update checker; check the website/release page manually for updates.
- Export/import of settings; operation log can be viewed, copied, saved, cleared, and written to a file.
- Main file-manager operations work locally; network is used for FTP, Wi‑Fi, and downloads.

### 2. Permissions and system integrations

- `MANAGE_EXTERNAL_STORAGE` for all-files access; `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` on Android versions up to SDK 32.
- `REQUEST_INSTALL_PACKAGES` for APK installation; shortcut install/uninstall permissions where supported.
- Network permissions for FTP, Wi‑Fi, and downloads; foreground-service and notification permissions for transfers.
- `QUERY_ALL_PACKAGES` for APK icons and package information.
- Termux `RUN_COMMAND` integration and package visibility; Shizuku package visibility.
- FileProvider for securely sharing files with other apps.
- Intent handlers for GET_CONTENT, SEND/SEND_MULTIPLE, APK, XAPK/APKS, `.dmm`/`.dtm`, text, JSON/XML/JS/SH, octet-stream, ZIP, and JAR.
- Registered in the Android file-manager category (`APP_FILES`) and as a launcher app.

### 3. File system navigation

- Main file/folder tree or list; open folders, go up one level, go Home, refresh, and navigate using the current path.
- Quick path entry/navigation in the address bar; handle navigation from URI/intents.
- Dual panes, switching the active pane, remembering the second pane's location, and optional swipe-to-switch.
- Switch between file-tree and console views; show/hide hidden files.
- Open storage devices from Home; optionally auto-open connected USB/external storage.
- Quick jump, **My folders**, recent locations, recent files, and recently opened documents.
- Quick access to non-empty trash and return to a file's folder from the editor.

### 4. Home page and slide panel

- Home sections: Drives, Functions, My folders, Recent locations, Recent files, and Recently opened documents.
- Option to start on Home or use the slide panel instead; configure its side, function-panel position, style, default expansion, and quick-jump labels.
- Enable/disable and reorder Home sections and functions; show enabled-section count and guidance when all are disabled.
- Manage My folders without deleting the actual folders; remove recent locations/files and clear or pin recent-file/document entries.
- Optional folder size/count statistics, calculated only on request; handle missing folders and calculation errors.
- Optional trash-clearing button on Home.

### 5. File list viewing and display

- Row or grid view; configure grid icon size and column count.
- Toggle file-type icons, photo/video thumbnails, and APK icons.
- Configure bold text, separate-line filenames, file-type name colors, and list font size.
- Expand long filenames; choose compact/text/icon button styles, button-column side, and left-handed layout.
- Selection counters, operation progress, and empty-list/read-error states.

### 6. Selection and group actions

- Select one or multiple items, select all, clear selection, invert selection, or select by file type.
- Show selected-item count and optionally calculate selection size.
- Batch copy, move, delete, archive, share, and other selection actions; cancel the active operation.

### 7. File and folder context actions

- Open, Open as, view, edit, copy, copy path/name, move, delete, share, install, pack, unpack, and properties.
- Copy/move to the adjacent pane, another drive, or a chosen folder; move here, move and rename, and undo move where available.
- Add folders to My folders, create desktop shortcuts, or run supported files in Termux.
- Trash actions: restore, empty trash, or permanently delete, depending on context.
- Android/data actions account for access restrictions and cache copies.

### 8. Copying, moving, deleting, and conflicts

- Copy/move files and folders locally, between panes, between storage devices, or to a selected destination; create destination folders when needed.
- Resolve name conflicts using overwrite, keep-both/rename, a new folder, or another location where supported.
- Show operation progress and processed-item count; allow cancellation and confirm dangerous actions.
- Optional warning for large deletions and configurable handling through DataMan/tmp: move instead of delete, copy to tmp, or move to tmp.
- Separate Android-trash operations; restore from and empty DataMan or Android trash.
- Report operation errors in the configured status bar, dialog, or toast.

### 9. Creating, renaming, properties, and hashes

- Create folders/files/documents; create a document from the editor with a chosen folder and name.
- Rename individual items or batch-rename using find/replace, prefix, suffix, or numbering, with a result preview.
- File/folder properties include name, path, size, date, permissions/access, item count, and calculated folder size; copy path/name.
- Multiple-item summary and storage properties (state, removable/primary/emulated, UUID, total/free/used space).
- Calculate and copy supported hashes (including MD5, SHA-1, and SHA-256); show expected hashes, progress, and read errors where applicable.

### 10. Search and sorting

- Search files/folders by name, optionally with parameters or file-content search.
- Navigate from search results to the found item.
- Sort by name, size, or date in either direction; archive sorting has separate parameters.
- Hidden-file visibility affects displayed results.

### 11. Archives

- Archiver modes: Off, Minimal, and Full. Off disables archive opening/packing; Minimal provides basic viewing/packing; Full enables the extended archive window and editing.
- View ZIP/JAR and other formats supported by the app; navigate inside archives, show hidden entries, sort, inspect items, and select/invert selection.
- Unpack selected items, a selected file, or the whole archive; choose/create destination folders and resolve conflicts (overwrite, `_1` rename, new folder, or another location).
- Remember the last unpack folder; show conflicts and progress; cancel with confirmation if extraction has started.
- Read password-protected ZIPs using ZipCrypto or WinZip AES (AES-CTR/HMAC-SHA1/PBKDF2); prompt/retry passwords and optionally show them. Password-protected ZIP volumes are not supported.
- Pack to ZIP or other formats offered by the UI; choose name, destination, subfolders, compression, and supported volume size.
- Password support for the 7z scenario available in the UI; password-protected ZIP volumes cannot be created.
- Preview supported text/images inside archives subject to size/type limits; copy out, add, rename, delete, cut, and paste entries.
- Repack edited archives and choose whether to replace the original or keep both; warn about unsaved changes and possible password loss.

### 12. Built-in text editor

- Open text files directly by their real path; Android/data files use a warned cache copy, with **Save to original** when possible.
- Save, Save as, share, create documents, and confirm unsaved changes when closing.
- Handle large files, binary-file warnings, read-only files, and cache-copy status with clear messages.
- Status bar/document statistics; find/replace, find next, replace, replace all, and replacement count.
- Return to the current file's folder; syntax highlighting for supported formats.
- Editing actions: undo/redo, copy/cut/paste, select all, move/duplicate/delete lines, indent/unindent, trim whitespace, change case, file info, code comments, tabs/spaces, sort lines, remove duplicates, and line-ending/trailing-space handling.
- Configure font size, line spacing, wrapping, scrollbar side/appearance, and button-panel position and Everyday/Office/Code mode.
- Configure tabs, tab arrows, document list, recently closed/opened documents, session restoration, and whether to force-open as text.

### 13. CSV editor

- Open and save CSV/tabular files in a dedicated table editor.
- Context/save menu positions according to available screen space.

### 14. Built-in viewer

- View PDF, HTML/HTM/XHTML, Markdown, CSV/TSV tables, and supported text/code files.
- Determine supported types by extension/name; show a clear error for unsupported formats.
- Use a local copy for PDF/HTML when required; viewer runs in a separate Activity.

### 15. Opening files and external apps

- Determine MIME type by extension; use the system chooser for Open as/external viewing.
- Android/data files are copied to cache when external apps need a local accessible copy; warn when this is required.
- Clear the external-open cache or open its folder.
- Share files through Android; route supported files to the internal viewer/editor, APK installer, or mod installer.

### 16. APK / XAPK / APKS installation

- Install APKs through the system installer and check/request **Install unknown apps** permission.
- Unpack XAPK/APKS, select split APKs and matching ABI, identify `base.apk`, then install through a `PackageInstaller` session.
- Handle missing APKs, invalid archives, access errors, and installer failures; report results through the service/receiver.

### 17. FTP server

- Start/stop a built-in FTP server; show status, address/port, copy address, and open/configure the shared root.
- Configure login/password or anonymous access, read-only mode, passive mode, and optional TLS/FTPS.
- Validate network, credentials, root folder, and port; show foreground notification while running.
- Quick-toggle between the app's own tree and server; save settings and display the last error.

### 18. FTP client

- Enable the client; add, edit, remove, connect to, and disconnect from FTP servers.
- Configure address, port, credentials, and path; browse remote folders and download files to a chosen local folder.
- Passive mode and optional TLS/FTPS; explain URL format and escaping special characters.
- Warn about insecure plain FTP when entering a password; save server list.

### 19. Wi‑Fi transfer

- Transfer files between DataMan devices/local-network peers over TCP with session code/confirmation.
- Start/stop receiving, connect by address, and choose the receive folder.
- Transfer files/folders with progress and a queue; cancel and report success/error/cancel status.
- Foreground notification while operating; validate network/address availability.
- Quick copy/move to the adjacent pane/device where supported.

### 20. Termux / console / commands

- Optional Termux `RUN_COMMAND` integration, auto-launch when installed, background/on-screen command sending, and **Run in Termux** file action.
- Console instead of tree; show current folder, maintain terminal history, and access Terminal from Home.
- Configure visibility of Termux/console action-panel buttons.

### 21. Cleaning, duplicates, and analysis

- Cleaner and duplicate search tools.
- Scan selected folders/criteria; show duplicate groups and actions, compare using hashes, and display progress/errors.

### 22. DataMan mods (`.dmm`)

- Install `.dmm` mods from a file/intent and manually check mods.
- Install language overlays, theme/accent palettes, or settings packages.
- Store mods in the app-private `filesDir/mods` folder; list, replace, and remove installed mods.
- Validate manifest/version compatibility and size; do not scan tmp automatically.

### 23. Downloads, updates, and sharing

- Download a URL to the current folder with progress and cancellation; validate names/destination paths.
- Handle certain InfinityFree cookie flows and refuse HTML when a download should be a file.
- Update checking is manual and opens the website/release page; no background auto-install.
- Receive Android Share (`ACTION_SEND` / `SEND_MULTIPLE`) files into the configurable incoming folder and show the result.

### 24. Shortcuts, widget, and Quick Settings tile

- Create desktop file/folder shortcuts with permission prompt; choose extension-letter or DataMan-type icons.
- Desktop widget with configurable row count and preset folders.
- Quick Settings tile and optional launcher/star shortcuts.

### 25. Trash, cache, and temporary data

- DataMan trash with restore, empty, and non-empty indicators; optional move-instead-of-delete behavior.
- Separate Android trash move/empty actions.
- Cache for files opened by external apps; clear it or open it in the file explorer.
- Configurable DataMan temporary/receive folder (default `DataMan/tmp`).

### 26. Logs and diagnostics

- Event/error log: view, refresh, copy, save, clear, and optionally write continuously to a file.
- Optional memory-usage logging and CSV debug logging to logcat.
- App/Shizuku diagnostics; display build version, code, and build information/date.

### 27. Security, access, and service behavior

- Check/request all-files access, APK installation permission, and shortcut permission.
- Use SAF/external URIs where necessary; normalize/validate paths for downloads and file operations.
- Localized access errors (`NOACCESS`, `NOFILE`, etc.) and configurable error display: status bar, popup, or short system toast.
- Confirm destructive actions, trash emptying, overwrites, and other dangerous operations.
- Folder sizes are not calculated automatically; calculation requires a user request.

### 28. Settings

- **Language and appearance:** interface language, theme, button style/side, font size, bold list text, multiline names, type colors, icons/thumbnails, left-handed mode, collapsible settings sections, shortcut icon style.
- **Home:** start on Home, slide-panel mode/style/side/position, expansion and labels, statistics, trash button, configurable/reorderable sections and functions, recent-file/document limits and retention.
- **Files and operations:** hidden files, large-delete warning, selection-size calculation, auto-open storage, error display, row swipes, rows/grid, grid size/columns, dual pane/swipe, DataMan/tmp delete/copy/move behavior, incoming folder, archive mode.
- **Editor:** font, spacing, wrapping, scrolling, panel, button help, document list, tab arrows/bar, recently closed/opened documents, retention, session restoration, force-open-as-text.
- **Terminal/Termux:** console/tree mode, current-folder display, history, Termux integration and launch behavior, file-menu action, command sending, button visibility.
- **FTP:** server/client toggles, root folder, login/password, anonymous/read-only/passive/TLS options, server list, download folder.
- **Wi‑Fi:** transfer toggle, receive folder, read-only option, simplified-interface test option.
- **Tools/service:** cleaner, duplicate search, mod check/folders, settings export/import, manual update check, logs and diagnostics, shortcut/all-files permission requests.
- **Widget/tile/shortcuts:** widget rows and preset folders, Quick Settings tile, launcher/star shortcuts.

### 29. Limitations and important notes

- Password-protected ZIP reading (ZipCrypto/WinZip AES) is supported; creating password-protected ZIP volumes is not.
- External apps often cannot directly access Android/data; DataMan uses a cache copy or its own open flow.
- Very large text files may not open in the built-in editor; binary files are protected from accidental text editing.
- Some features depend on Android version, Shizuku mode, permissions, notifications, shortcuts, or Termux `RUN_COMMAND` access.
- FTP/Wi‑Fi require a network; the FTP server is intended for local-network access.
- Updates are manual, without background auto-install. Capabilities vary by Android version and granted permissions.

</details>

<p align='center' >
<a href='https://com-dataman-app.en.uptodown.com/android' title='Download DataMan' >
                <img src='https://stc.utdstc.com/img/mediakit/download-aao-small.png' alt='Download DataMan'>
                </a>
</p>
