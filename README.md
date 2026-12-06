# ZoneId Cleaner

**English** | [日本語](README.ja.md)

A Windows app that removes the Mark of the Web (the `Zone.Identifier` alternate data stream, or "ZoneId") that is automatically attached to files downloaded from the internet, in bulk.

---

## Features

- **Drag & drop**: Drop files or folders onto either of the following. You can drop multiple items at once.
  - The `ZoneId-Cleaner.exe` icon (the app starts and processes them right away)
  - The window of the running app (anywhere in the window is accepted)
- **Long path support**: Uses extended-length paths (`\\?\`), so paths of 260 characters or more and UNC paths such as `\\server\share\...` also work.
- **Unicode support**: Paths containing characters outside the Shift_JIS (cp932) range are handled correctly.
- **High DPI support**: The window follows the display scaling. Text and window size adapt when you move it between monitors with different scaling.
- **Multilingual**: The UI is shown in Japanese or English, following the Windows display language. Any other display language falls back to English.
- **Lightweight**: Built on .NET Framework; starts and runs fast.

---

## Usage

1. Get `ZoneId-Cleaner.exe`. No installation is required.
2. Specify the files or folders (multiple allowed) whose ZoneId you want to remove, in any of these ways:
   - Drop them onto the `ZoneId-Cleaner.exe` icon
   - Start `ZoneId-Cleaner.exe` and drop them onto its window
   - Start `ZoneId-Cleaner.exe` and use the "Select files..." / "Select folders..." buttons
3. The results are shown in the list area as follows:
   - 🟩 `[Removed]` : The file had a ZoneId and it was removed successfully
   - 🟥 `[Failed]` : The ZoneId could not be removed (for example, insufficient permissions)
   - ⬜ `[Not needed]` : The file had no ZoneId to begin with

---

## Requirements

- OS: Windows 10 (version 1803 or later) / Windows 11
- .NET Framework 4.7.2 or later (included with Windows 11)

---

## License

[MIT License](LICENSE)
