# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

retropad is a Petzold-style Win32 Notepad clone written in mostly plain C (compiled as C++ via `/EHsc`). It targets the classic Notepad feature set: menus/accelerators, word wrap, status bar, find/replace, Go To, font picker, time/date insertion, drag-and-drop, and BOM-aware load/save. Printing and page setup are intentionally stubbed (they show a "not implemented" notice).

## Build

Requires a Visual Studio Developer Command Prompt (x64 Native Tools) so `cl`, `rc`, and `nmake` are on `PATH`.

```bat
nmake /f makefile          :: builds retropad.exe in the repo root
nmake /f makefile clean    :: removes exe, .obj, .res
```

There is no test suite, linter, or CI — verification is compile-and-run.

Note: both `makefile` and `Makefile` are tracked and currently hold the **same MSVC `nmake` script** (the README describes `Makefile` as a MinGW/gcc build, but the checked-in content is not). Windows' case-insensitive filesystem collapses them to one file; edit `makefile`.

Compiler flags of note: `/DUNICODE /D_UNICODE` — the app is Unicode throughout (all `...W` APIs, `WCHAR`). Links against `user32 gdi32 comdlg32 comctl32 shell32`.

## Architecture

Three translation units:

- **`retropad.c`** (~815 lines) — `WinMain`, `MainWndProc`, all UI logic, menu command dispatch, find/replace, Go To/About dialog procs, layout.
- **`file_io.c` / `file_io.h`** — the `OpenFileDialog`/`SaveFileDialog` wrappers plus encoding-aware `LoadTextFile`/`SaveTextFile`. Encoding is a `TextEncoding` enum (UTF-8, UTF-16LE, UTF-16BE, ANSI); load detects BOMs then falls back to a UTF-8/ANSI heuristic, save defaults to UTF-8 with BOM.
- **`retropad.rc` / `resource.h`** — menus, accelerator table, Go To and About dialogs, version info, and the app icon (`res/retropad.ico`). All IDs live in `resource.h`; menu command IDs are `IDM_*`, dialogs `IDD_*`.

### Key design points

- **Global singleton state.** All app state is one `AppState g_app` struct (window/edit/status handles, current path, wordWrap/status flags, encoding, modified flag, find/replace state). There is no per-instance context — functions read and mutate `g_app` directly.

- **The edit control *is* the document.** A single child multiline `EDIT` control holds the text; there is no separate document buffer. To read the contents, code allocates via `GetEditText` (`HeapAlloc` on `GetProcessHeap`). `EM_SETLIMITTEXT, 0` removes the default size cap so large files load.

- **Word wrap requires recreating the edit control.** The wrap style (`WS_HSCROLL | ES_AUTOHSCROLL`) is fixed at creation time, so `CreateEditControl` destroys and recreates the control when wrap toggles. Any code path that changes wrap must preserve/restore text, font, selection, and modified state around the recreate. While wrapped, the status bar auto-hides (tracked by `statusBeforeWrap`) and Go To is disabled.

- **Find/replace uses the standard common dialogs.** `FindText`/`ReplaceText` post `FINDMSGSTRING` (registered into `g_findMsg`); `MainWndProc` catches that message and routes to `HandleFindReplace`. The actual search is a manual `wcsstr` scan in `FindInEdit` (case-insensitive via `CharLowerBuffW` on copies), with wrap-around.

- **Message flow.** `MainWndProc` handles `WM_CREATE` (InitCommonControls + create edit), `WM_SIZE` (→ `UpdateLayout`), `WM_DROPFILES`, and dispatches `WM_COMMAND` to a `switch` over the `IDM_*` menu IDs. `UpdateLayout` positions the edit control and status bar together.

When adding a menu item: define the `IDM_*` in `resource.h`, add it to the menu (and accelerator, if any) in `retropad.rc`, and add a `case` in the `WM_COMMAND` switch in `retropad.c`.
