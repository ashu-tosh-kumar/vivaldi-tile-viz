# Security Policy

## Supported Versions

This repository is archived and no longer receives maintenance or security updates. The mod has no officially supported Vivaldi versions.

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :x:                |

## Security Hardening

Because Vivaldi mods execute within the browser's own UI context (`window.html` / `browser.html`), they run in a highly privileged environment. Therefore, this mod adheres to the strictest security standards to keep your browser safe:

- **Zero External Network Requests**: The mod does not make any external network calls (no `fetch`, `XMLHttpRequest`, or tracking pixels). It works entirely offline and locally on your machine.
- **Zero Dynamic Code Execution**: The codebase uses strictly static JavaScript. There is no usage of `eval()`, `new Function()`, `setTimeout(string)`, or `document.write()`.
- **Strictly Scoped Execution**: All script logic is wrapped in a strict-mode (`'use strict'`) Immediately Invoked Function Expression (IIFE). This ensures variables do not pollute the browser's global window scope or clash with other modifications.
- **Safe DOM Interactions**: The mod does not parse or insert unescaped HTML content. It uses safe DOM-manipulation techniques, such as class assignments (`classList.add` / `remove`) and CSS custom variables (`style.setProperty`) to apply styles dynamically.
- **No Page Content Access**: The mod only observes tab elements in the browser interface. It does not read, parse, or observe any data from the actual websites or page content loaded inside your tabs.

## Reporting a Vulnerability

This project is archived and no longer accepts or processes vulnerability reports.

### Vulnerability Disclosure Policy & Timelines

This repository is archived, so vulnerability reports will not be investigated or patched:

- **Response**: No response or maintenance activity is promised.
- **Assessment**: Vulnerability reports will not be investigated or remediated.
- **Disclosure**: Do not rely on this archived code for continued security support.
