# Repository guide

## Project shape

This is a static, single-page bicycle AR/model-viewer demo. `index.html` contains the page markup, styles, and inline JavaScript; it loads Google's `<model-viewer>` web component from unpkg. The component displays a GLB model, supports camera controls and AR, and contains a thumbnail carousel. The model files and their poster images live in `assets/models/`; the AR prompt and button image are in `assets/`.

The carousel calls `switchSrc` with a model basename. That function updates both the component's `src` (`.glb`) and `poster` (`.png`), then updates the selected thumbnail. The inline `onclick` handlers depend on `switchSrc` being exposed on `window`. The `beforexrselect` handler on `.slider` prevents carousel interactions from selecting objects in the XR scene.

## Build, preview, and checks

There is no package manifest, build pipeline, test suite, or linter configured. Serve the repository root over HTTP for local browser testing:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/`. For a focused manual smoke check, select each carousel thumbnail and confirm its matching model and poster load; then check the AR entry point on a supported device/browser. There is no automated single-test command.

The repository's VS Code MCP configuration at `.vscode/mcp.json` provides the Playwright MCP server for browser-based checks.

## Repository-specific conventions

- Keep each carousel model's basename consistent across its `.glb` file, `.png` poster, and the `switchSrc` call in `index.html` (currently `bike`, `bicycle`, and `bmx`).
- When adding or renaming a model, update the carousel button and provide both matching assets under `assets/models/`.
- Preserve the global `window.switchSrc` binding while the markup uses inline `onclick` handlers, or update both sides together.
- Keep carousel/XR input isolation on `.slider` so its controls do not also interact with the AR scene.
