# SakuraSmartUnpacker

[简体中文](README.md) | English

**SmartUnpacker v1.3.5 — Smart Recursive Archive Extractor**

by 风掠雪  ·  Updated: 2026-12-26

SmartUnpacker is a local recursive archive extractor for Windows, built for multi-layer nests, volume sets, disguised suffixes, and password-protected archives. It runs entirely locally, with no network access and no file uploads.

This repository only publishes the compiled Windows release; the source code is not public.

![SmartUnpacker main window](docs/screenshot.png)

## Features

- The interface uses the Sun Valley ttk theme (sv-ttk 2.6.1, MIT): Windows 11-style buttons, checkboxes, entries, lists, and progress bars, with a blue accent button for Start Extraction.
- Processes only the files/folders you add, with no scanning elsewhere; the native Windows folder picker supports multi-selection and opens enlarged to about 1500×960 and centered.
- Detects real formats by magic bytes, supporting RAR / ZIP / 7Z / TAR / GZ / BZ2 / XZ and more; when magic bytes do not match, common archive suffixes are still tried.
- Detects renamed archives and archives embedded in or appended to images, videos, audio, PDFs, and other files; when 7-Zip cannot open a mixed file directly, the valid ZIP range is carved into a temporary ZIP first; encrypted disguised archives are checked against existing password candidates during detection; self-extracting `.exe` archives (reported by 7-Zip as zip, etc.) are probed and extracted, while ordinary PE applications are not treated as archives; original files are never deleted.
- When several disguised files in the same folder each provide part of a volume set, all are extracted first and then grouped by volume name and number; only complete sets are extracted, and grouping never crosses folders.
- Configurable protected types: `.dll`, `.bytes`, `.dat`, and Office/OpenDocument/WPS documents are not recursively unpacked by default; they are still released and kept as normal files.
- Special-file list: records path, size, header type, layer, source archive, and action for protected files; saved automatically as CSV under the program's `清单` folder on completion or stop, and available from the UI.
- Volume grouping: `.partN.rar`, `.rar + .rNN`, `.zip + .zNN`, `.001` / `.zip.001`, etc.; each set is processed once from its first volume.
- Browse password candidates in the read-only list on the main window, then double-click an entry or click "Manage Password Candidates..." to open a dedicated manager for add, edit, delete, search, clear, bulk add (spaces/commas/semicolons, duplicates removed), and reordering with Move Up One, Move to Top, Move Down One, and Move to Bottom. Candidates are tried per layer, with inheritance from the previous layer and optional derivation from folder names; the candidate list is saved automatically to the local config in plain text and can be removed entry by entry or cleared.
- Recursion depth 1–50, stoppable at any time; each layer extracts to a same-named folder, kept separately without merging or flattening.
- Two independent delete switches: original archives and intermediate archives; both off by default; only verified archives can be deleted.
- A single archive failure skips only that branch; other tasks continue, and a failure/incomplete list is produced.
- Overall progress plus current-stage progress; reading archives, password verification, next-layer scanning, and deep detection show clear stage labels and percentages where measurable; deep detection is off by default.
- Optional per-layer file limit: when a layer extracts more files than the configured count, that branch stops further scanning/extraction, with priority over deep detection; off by default, default 5000.
- Local config stores depth, switches, the per-layer file limit, protected types, processing scope, the password candidate list (plain text), etc.

## Download

Download the latest version from **Releases**:

https://github.com/Sakura9983/SakuraSmartUnpacker/releases/latest

The repository itself only contains release notes, documentation, and the license; the compiled program is published as a ZIP attachment in Releases.

Requirements:

- Windows 10/11 64-bit
- [7-Zip](https://www.7-zip.org/) installed
- No Python required
- No administrator rights, no network access

## Usage

1. Extract the downloaded ZIP and keep the whole `SmartUnpacker` folder.
2. Double-click `SmartUnpacker.exe`.
3. Add files/folders, browse password candidates in the read-only list (double-click an entry or click "Manage Password Candidates..." to edit), then set recursion depth, switches, and protected types.
4. Start extraction; after finishing, use "Failure List" for incomplete items and "Special File List" for protected-file details.

For details, see [docs/USAGE_EN.txt](docs/USAGE_EN.txt) / [docs/使用说明.txt](docs/使用说明.txt), [docs/VERSION_NOTES_EN.txt](docs/VERSION_NOTES_EN.txt) / [docs/版本说明.txt](docs/版本说明.txt), and [docs/CHANGELOG_EN.txt](docs/CHANGELOG_EN.txt) / [docs/更新日志.txt](docs/更新日志.txt).

## Local Configuration and Privacy

- The config is saved next to the program as `SmartUnpacker.config.json`.
- Maximum recursion depth, delete switches, password-derivation/deep-detection switches, protected types, processing scope, the password candidate list, etc. are saved automatically.
- Password candidates are always written to the local config; there is no separate remember-password toggle. Delete individual candidates or use Clear All in the manager to remove them.
- Passwords are stored as plain text in JSON; do not share or commit the config file.
- Delete `SmartUnpacker.config.json` from your local folder before packaging or releasing.
- The generated `清单` folder contains full local paths; delete or exclude it before packaging/releasing.

## Third-Party Components

The Windows release archive includes runtime components such as Python, Tcl/Tk, and PyInstaller; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). 7-Zip is not bundled and must be installed by the user.

## License

This project is licensed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)**.

- Permits personal, educational, research, and other noncommercial use.
- **Commercial use is prohibited**, including sales, paid distribution, and integration into commercial products/services.
- This is not an OSI open-source license.
- The full terms are in [LICENSE](LICENSE).

Required Notice: Copyright (c) 2026 风掠雪

The interface uses sv-ttk (Sun Valley ttk theme) 2.6.1, which is MIT-licensed; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the full copyright and license text.
