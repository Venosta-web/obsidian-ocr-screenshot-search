# Run OCR inside the plugin with WASM

Supersedes [ADR 0002](0002-use-system-tesseract-on-kubuntu.md).

The first release is a plugin listed in the Obsidian Community directory, not a Kubuntu-only build for one vault. To make that work, OCR runs inside the plugin with Tesseract compiled to WebAssembly (Tesseract.js), and its WASM core is bundled into `main.js`. A listed plugin installs only `main.js`, `manifest.json` and `styles.css`, and the developer policies forbid plugins that "install or update themselves or their dependencies," so the engine cannot be downloaded after install.

We considered calling a Tesseract executable installed by the user. It is faster and more accurate. However, Windows and macOS users would have to install it and configure its path, it would require `isDesktopOnly`, and each operating system would need its own code path. A WASM engine runs the same way on every platform, and nothing outside Obsidian needs to be installed.

The costs are a `main.js` several megabytes in size and slower OCR than the native program. If that speed becomes a real problem, the installed executable can return as an optional backend. It will not replace WASM as the default.
