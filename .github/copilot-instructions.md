# Copilot instructions

## Project structure and architecture

This repository is a static, single-page portfolio. `index.html` contains the page markup, all CSS in an inline `<style>` block, and the JavaScript in an inline script at the end of the document. There is no application framework, package manifest, or build pipeline. Images are served directly from the repository root; the first project preview is embedded as a base64 data URL.

The page has Home, Projects, and Contacts content sections. Navigation buttons and in-page calls to action share a `data-tab` value; the script toggles the matching section and navigation button using the `active` class. Project cards use the `ID()` and `App()` handlers to navigate to their respective deployed projects.

## Build, preview, and checks

- No build, test, or lint commands are configured in this repository.
- To preview locally in VS Code, use the Live Server extension; `.vscode/settings.json` configures its port as `5501`.
- There is no automated single-test command. Verify page and navigation changes in a browser using the local preview.
- `.mcp.json` configures the Playwright MCP server for browser checks; it requires Node.js 18 or newer and `npx`.

## Repository conventions

- Keep the implementation self-contained in `index.html`; there are currently no separate source, style, or script modules.
- Keep local image references relative to the repository root, and preserve the existing filenames' capitalization.
- Keep tab controls and their target sections aligned through matching `data-tab` values and section IDs; the existing script relies on this relationship and the `active` class.
- Project-card navigation is wired through the inline `onclick` handlers and the corresponding global functions in the bottom script.
