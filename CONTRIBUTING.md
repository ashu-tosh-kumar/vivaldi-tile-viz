# Contributing

> [!WARNING]
> This repository is archived. The maintainer is not accepting bug reports, feature requests, pull requests, or questions about future compatibility.

The source remains available under the MIT license for reference or for anyone who chooses to fork and maintain it independently.

## Forking and Independent Maintenance

If you fork this project, treat the existing code and documentation as a starting point rather than an actively maintained baseline:

- Review the latest Vivaldi UI compatibility before continuing.
- Run `pnpm install`, `pnpm lint`, and `pnpm test` from the fork.
- Revisit the security and privacy documentation before changing browser API usage or network behavior.
- Maintain your fork's own issue tracker and support policy.

## Development & Debugging Guidelines

Because Vivaldi mods execute in a highly privileged context, any modifications must meet strict standards.

### 1. Code Guidelines

- **Privacy First**: Never introduce external dependencies, analytics, telemetry, or network-bound calls.
- **Strict Scope**: Keep all script code wrapped inside the Immediate Invoked Function Expression (IIFE) and enforce `'use strict';`.
- **Safe DOM Manipulation**: Avoid using unsafe APIs like `innerHTML` or `eval`. Prefer classes, styles, and safe DOM traversal methods.
- **Minimize Performance Impact**: Vivaldi's UI frame handles thousands of operations. Use debouncing/throttling (like `scheduleUpdate` in `custom.js`) to limit layout calculations and prevent tab-switching lag.

### 2. Inspecting and Debugging

To debug the mod inside Vivaldi's UI:

1. Open Vivaldi.
2. Navigate to `vivaldi://inspect/#apps`.
3. Locate the row for **Vivaldi** (usually the first main application entry containing `browser.html` or `window.html`).
4. Click **Inspect** to launch the Vivaldi UI Developer Tools.
5. In the DevTools window:
   - Check the **Console** tab for logs/errors (you can toggle `TILE_DEBUG = true` in `custom.js` to enable console tracing).
   - Use the **Elements** tab to inspect `.tab` and `.tab-wrapper` elements to ensure the custom classes (`.tab-tiled-link`, `.tab-tiled-wrapper`) and CSS variables (`--tile-group-color`) are applied correctly.
