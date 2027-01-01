# qwatch

Watch a local coding agent in a full-screen terminal. Qwatch displays input and output token counts and rates, follows the newest output, and highlights Blood and TypeScript keywords, strings, numbers, calls and line comments. Press **Q** or **Ctrl+C** to exit.

Linux uses the POSIX terminal. Windows uses the Win32 console (virtual-terminal mode, raw input, viewport size). Both go through Blood's `terminal` host. A pipe is not a terminal, and Qwatch exits 1 there.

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
