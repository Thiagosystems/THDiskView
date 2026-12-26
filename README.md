# TH DiskView

**See everything that is using space on your disk — and delete it fast.**
Fast Windows disk analyzer with a visual map (treemap), file-type stats, one-click junk cleanup and built-in hints that tell you what each folder is and whether it is safe to delete.

> 🇧🇷 Versão em português: [LEIAME.md](LEIAME.md)

![platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue) ![.NET](https://img.shields.io/badge/.NET-8-512BD4) ![license](https://img.shields.io/badge/license-MIT-green)

---

## Features

| | |
|---|---|
| **Visual map** | Squarified treemap: the bigger the block, the bigger on disk. Colors by file type (video, image, audio, archive, program, document, game data) plus a *Free space* block. Double-click to zoom into a folder, hover for details. |
| **Folders & files** | Sorted by size with % bars, file counts and dates. Clickable breadcrumb path. |
| **"What is it?" column** | Built-in dictionary of ~70 well-known folders/files (D3DSCache, WinSxS, node_modules, hiberfil.sys, Steam shader cache...) with a color tag: 🟢 safe · 🟠 caution · 🔴 do not delete. |
| **1000 biggest files** | The largest files on the whole drive in one list. |
| **File types** | Total size and count per extension. Double-click to list the biggest files of that type. |
| **Quick cleanup** | Measures and cleans known junk: temp files, DirectX/NVIDIA/AMD shader caches, Windows Update downloads, Delivery Optimization, crash dumps, error reports, Chrome/Edge cache and (optional) the hibernation file. Files in use are skipped. |
| **Fast delete** | `Del` → Recycle Bin · `Shift+Del` → permanent. Multi-select, confirmation, extra warning for system folders, partial-delete recovery (folder is re-measured). |
| **Empty Recycle Bin** | Shows the Recycle Bin size; one click to empty it (sending to the Recycle Bin does not free space). |
| **Filters** | `name` · `*.mp4;*.mkv` · `>500mb` · `<2gb` · `>90d` (modified more than 90 days ago) — combine them: `*.mp4 >1gb >180d`. |
| **Fast scan** | Native `FindFirstFileEx` with large fetch + parallel scanning. Junctions/symlinks are not followed (no double counting). Long paths supported. |

## Keyboard shortcuts

| Key | Action |
|---|---|
| `F5` | Rescan |
| `Ctrl+F` | Focus the filter (`Esc` clears it) |
| `Enter` / double-click | Open folder |
| `Backspace` | Go up one level |
| `Del` | Send to Recycle Bin |
| `Shift+Del` | Delete permanently |
| Right-click | Open, show in Explorer, copy path, rescan folder, delete |

## Build

Requirements: Windows 10/11 x64.

1. Download / clone this repository.
2. Run **`BUILD.bat`** — it installs the .NET 8 SDK via `winget` if missing and publishes a single self-contained file.
3. Run `publish\THDiskView.exe` (it asks for administrator rights to read every folder).

Manual build:

```bat
dotnet publish -c Release -o publish
```

## Safety

- Everything deleted with `Del` goes to the Recycle Bin and can be restored.
- `Shift+Del`, *Quick cleanup* and *Empty Recycle Bin* **cannot be undone**.
- Items in `Windows`, `Program Files`, `ProgramData` or tagged 🔴 show an extra warning. Uninstall programs and games through Windows/their launcher instead of deleting their folders.
- Disabling hibernation also disables Fast Startup. Re-enable with `powercfg /h on`.

## Project structure

```
Core.cs         Node model, native scanner, top files, extension stats, delete/Recycle Bin
Treemap.cs      Visual map control (squarified treemap, DrawingVisual rendering)
Known.cs        "What is it?" dictionary of known folders
Cleaner.cs      Quick cleanup targets
MainWindow.*    UI
App.xaml        Dark theme
```

## License

MIT © Thiagosystems
