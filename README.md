# qwatch

Watch a local coding agent in a full-screen Linux terminal. Qwatch displays input and output token counts and rates, follows the newest output, and highlights Blood and TypeScript keywords, strings, numbers, calls and line comments. Press **Q** or **Ctrl+C** to exit.

## Build and run

Use the Blood compiler (built with 0.0.29) and an ANSI terminal at least 24 columns by 7 rows.

```sh
blood build qwatch.main --release -o qwatch
QWATCH_FILE=./tokens.live ./qwatch
```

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
