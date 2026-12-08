# Obsidian OCR Screenshot Search

Find text inside screenshots and other images using Obsidian’s built-in Search. The plugin will run OCR on your device so you can search for something like an error message and open the note that contains the screenshot.

**Status:** Moved. Screenshot text recognition is being built as an optional setting in [Editable Screenshots](https://github.com/Venosta-web/editable-screenshots). Its glossary and ADRs 5–8 there now hold the design. This repository keeps the history of how we got there and will be archived.

## First release

- Target the Obsidian Community directory: Windows, macOS and Linux desktops run OCR inside the plugin, with nothing else to install. Mobile devices find the same text through sync.
- OCR covers PNG, WebP and JPEG images embedded in notes in the folders you choose to index. It uses English plus the language of Obsidian's interface. Language data downloads once and then works offline.
- Run **Index embedded images** to start the first scan. The plugin shows how many notes will change before writing. It then updates affected notes as images or embeds change.
- Store recognized text in a collapsed **Image text** section in each embedding note. These sections are part of the Markdown and follow your vault's sync and backup settings. A cleanup command will remove the generated sections.

## Design and verification

In a disposable vault on Obsidian 1.15.1, built-in Search found text extracted from synthetic PNG and WebP screenshots in collapsed callouts. Clicking a result opened the note that embedded the image. This check covered English OCR and the search layout.

- [Project terminology](CONTEXT.md)
- [How recognized text reaches built-in Search](docs/adr/0001-store-recognized-text-in-embedding-notes.md)
- [Why OCR runs inside the plugin](docs/adr/0003-run-ocr-in-the-plugin-with-wasm.md) (replaces [system Tesseract on Kubuntu](docs/adr/0002-use-system-tesseract-on-kubuntu.md))
- [Evaluation of OCR Extractor](docs/adr/0004-evaluate-ocr-extractor-before-building.md)
- [Why OCR ships in Editable Screenshots](docs/adr/0005-ship-ocr-as-an-optional-setting-in-editable-screenshots.md)
