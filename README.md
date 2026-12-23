# JSON Formatter

A local-first JSON workbench from Eleanor Ridge. Format, minify, validate, sort, and explore JSON without uploading the content to a server.

## Features

- Format with 2-space, 4-space, or tab indentation.
- Minify JSON into a compact single line.
- Inspect nested objects and arrays in an expandable tree.
- Validate without changing the source.
- Sort object keys recursively.
- Highlight strings, keys, numbers, booleans, and null values.
- Report parse errors with line and column context.
- Copy output or download a `.json` file.
- Restore the last input from this browser's local storage.

## Privacy and limitations

Parsing and formatting happen in the browser; pasted JSON is not sent to an application server. The last input is stored in local storage on the current browser profile. Do not use a shared browser profile for sensitive payloads, and clear local browser data when appropriate. Clipboard access depends on browser permissions and a secure context.

## Run locally

Open `index.html` in a modern browser. No build step or third-party dependencies are required. Press Ctrl/Cmd + Enter in the input area to format.

## License

MIT — see [LICENSE](LICENSE).
