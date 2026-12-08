# Use system Tesseract on Kubuntu

Superseded by [ADR 0003](0003-run-ocr-in-the-plugin-with-wasm.md).

The first version targets Obsidian desktop on Kubuntu 26.04 and uses the system Tesseract executable with the English and German language packs. This keeps OCR binaries and language data out of the plugin package. The packages are a one-time setup dependency, and OCR runs offline using the installed data.
