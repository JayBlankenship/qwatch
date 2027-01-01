# qwatch

**Written in Blood.**

Watch a local coding agent in a full-screen terminal. Qwatch displays input and output token counts and rates, follows the newest output, and highlights Blood and TypeScript keywords, strings, numbers, calls and line comments. Press **Q** or **Ctrl+C** to exit.

The transcript follows the latest text at the bottom. `>` marks prompt lines and `<` marks generated lines. The header keeps both token rates visible. As new snapshots arrive, the current reply grows in place. Up to 32 previous exchanges remain in memory until you exit. The viewer does not write a transcript to disk.

Up, Down, Page Up, Page Down, Home, and End move through earlier lines. The wheel does the same when the console reports it. End returns to the newest text. While the footer says SCROLLED, the lines on screen stay put and new text waits below them.

Linux uses the POSIX terminal. Windows uses the Win32 console (virtual-terminal mode, raw input, viewport size). Both go through Blood's `terminal` host. A pipe is not a terminal, and Qwatch exits 1 there.

## Themes

Qwatch starts with a **Blood border and Classic syntax**. Change either one while the transcript keeps rolling.

| Key | Changes | Startup setting |
| --- | --- | --- |
| **T** | Border, background, direction markers, meters and animated drips | `QWATCH_BORDER=blood` or `classic` |
| **S** | Syntax colours and ordinary text | `QWATCH_SYNTAX=classic` or `blood` |

Key presses affect the current session. `QWATCH_THEME` still sets both palettes together. The individual settings take precedence. The Blood border uses true colour and animates three pixel drips at the right edge. Every other pass, the outer drip is a rivulet that slides down that edge from the wound. Under that border, classic syntax is the Z13 Breeze palette in true colour: white text, gray comments, mint strings, gold numbers, sky calls, purple keywords, and teal types. The transcript runs to that edge, and the drips are painted over the text. They use the existing 250 ms refresh timer and hide below 54 columns or 12 rows.

PP (prompt processing) lights up amber during PREFILL. TG (token generation) lights up scarlet during GENERATING. Classic uses cyan and green. An asterisk marks the active phase. Each rate stays visible until the next measurement.

## Build and run

Use the Blood compiler 0.0.29 and a real console at least 24 columns by 7 rows. On Windows that is Windows Terminal or conhost, and the build needs Clang 16 or newer plus the Visual Studio C++ tools.

```sh
blood build qwatch.main --release -o qwatch
QWATCH_FILE=./tokens.live ./qwatch
```

```powershell
blood build qwatch.main --release -o qwatch.exe
$env:QWATCH_FILE = ".\tokens.live"
.\qwatch.exe
```

Linking needs the MSVC x64 libraries on the process. Run that build from the x64 Native Tools prompt, or call `vcvars64.bat` first. A normal PowerShell window can typecheck with `blood check` and still fail at the link step.

The default file is `tokens.live` in the current directory. Qwatch refreshes every 250 ms. It reads a local snapshot and makes no model or network calls. The producer supplies the token measurements.

## Snapshot format

Write a small UTF-8 text file and atomically rename it into place. Keep the blank lines and uppercase section markers as shown. Save this example as `tokens.live` for a static preview.

```text
LOCAL   GENERATING   example

IN    128 tokens   180.0 tok/s
OUT   16 tokens    22.0 tok/s

INPUT
Write a function that doubles an integer.

OUTPUT
pub fn double(n: i64) -> i64 {
    n * 2 // twice the input
}
```

The header takes one line. Keep the section delimiters out of the payload. Highlighting is line based. The display replaces non-ASCII bytes and terminal control codes with spaces.

Snapshots may contain private prompts and code. Restrict file access and keep snapshots outside version control. Qwatch displays the text it receives and does not redact secrets.

## License

MIT. See [LICENSE](LICENSE).
