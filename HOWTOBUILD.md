# ZoneId Cleaner

**English** | [日本語](HOWTOBUILD.ja.md)

---

## Building

The build uses the C# compiler (`csc.exe`) that ships with Windows. No additional tools are needed.

```
build.bat
```

This produces `ZoneId-Cleaner.exe`. The build uses these files:

| File | Description |
| --- | --- |
| `ZoneId-Cleaner.cs` | Application source |
| `ZoneId-Cleaner.Strings.cs` | Per-language table of UI strings (Japanese and English) |
| `ZoneId-Cleaner.ico` | Application icon |
| `ZoneId-Cleaner.manifest` | High DPI declaration |
| `build.bat` | Build script |
| `make-icon.cs` | Source for regenerating the icon (`.ico`); not needed for a normal build |

### Adding a language

In `ZoneId-Cleaner.Strings.cs`, add a dictionary with the same keys as the English one (`En`), and add one `case` for the language in `Select()`. Any missing key is shown in English.
