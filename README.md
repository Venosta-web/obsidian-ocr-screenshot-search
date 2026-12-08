# Obsidian OCR Screenshot Search

Find text inside screenshots and other images using Obsidian’s built-in Search. The plugin will run OCR on your device so you can search for something like an error message and open the note that contains the screenshot.

**Status:** Design and compatibility testing. There is no installable release yet.

## First release

- Target Obsidian desktop on Kubuntu 26.04, using system Tesseract with English and German language packs.
- Start with PNG and WebP images embedded in vault notes. OCR, indexing, and search work offline after setup.
- Run **Index embedded images** to start the first scan. The plugin will then update affected notes as images or embeds change.
- Store recognized text in a collapsed **Image text** section in each embedding note. These sections are part of the Markdown and follow your vault’s sync and backup settings. A cleanup command will remove the generated sections.

## Design and verification

In a disposable vault on Obsidian 1.15.1, built-in Search found text extracted from synthetic PNG and WebP screenshots in collapsed callouts. Clicking a result opened the note that embedded the image. This check covered English OCR and the search layout.

- [Project terminology](CONTEXT.md)
- [How recognized text reaches built-in Search](docs/adr/0001-store-recognized-text-in-embedding-notes.md)
- [Why the first release uses system Tesseract](docs/adr/0002-use-system-tesseract-on-kubuntu.md)
