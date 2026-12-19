# JSON Formatter

A small, fast JSON tool that lives in a single HTML file. Paste in a blob of
JSON and it comes back formatted with syntax highlighting, minified down to one
line, or expanded into a collapsible tree you can click through.

When the JSON is broken, it tells you the exact line and column where parsing
failed and points at the offending character, which is usually all you need to
spot the stray comma.

## Features

- Format with 2-space, 4-space, or tab indentation
- Minify to a single line
- Tree view with expandable objects and arrays
- Validate-only mode with a summary (top-level type, key count, max depth)
- Sort object keys A-Z recursively
- Copy output or download it as a `.json` file
- Remembers your last input in local storage

Everything runs locally in the browser. Nothing you paste is sent anywhere,
which makes it safe for payloads with tokens or customer data in them.

## Run it

Open `index.html` in any modern browser. No build step, no dependencies.
Press Ctrl/Cmd + Enter in the input box to format.

## License

MIT - see [LICENSE](LICENSE).
