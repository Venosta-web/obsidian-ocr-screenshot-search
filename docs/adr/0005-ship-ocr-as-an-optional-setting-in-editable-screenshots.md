# Ship OCR as an optional setting in Editable Screenshots

Supersedes the build-or-contribute decision in [ADR 0004](0004-evaluate-ocr-extractor-before-building.md). Its evaluation result still applies.

OCR becomes an optional setting, off by default, in [Editable Screenshots](https://github.com/Venosta-web/editable-screenshots), our own plugin, which is already listed in the Obsidian Community directory. We will neither contribute to OCR Extractor nor publish a separate OCR plugin. Editable Screenshots already opens, saves and fingerprints the same PNG, JPEG and WebP images, runs on desktop only, and has a German and English interface. That lets us refresh recognized text whenever a screenshot is saved, without a second plugin watching the same files. It also keeps the team's vault on one plugin that we control.

The design decisions in ADRs 0001, 0003 and 0004 carry over: recognized text goes into the embedding note, OCR runs locally with WASM, and the plugin keeps a fingerprint, removes stale text and is limited to indexed folders.

## Consequences

- **Only the embedded Screenshot is read.** OCR reads the image the note shows, with its marks and crop, and never reads anything in the Originals folder. With reversible pixelation, the Original still holds the clear pixels, so reading it would put hidden text into the note in plain text. No setting changes this.
- **`main.js` grows from about 50 KB to several MB for every user.** The developer policies forbid downloading code after install, so the WASM engine is bundled. We chose this over calling an installed Tesseract executable: although the plugin is already desktop-only, that would mean Windows users have to install Tesseract themselves.
- **Language data comes from the plugin's own GitHub release.** The `.traineddata` files are attached to each release, downloaded on first use, checked against their SHA-256 and cached on each device. The README discloses this network use. No vault content leaves the device, which complies with the team vault's rule against plugins that send vault content to external services. Users can import the files manually on offline machines.
- **Text refreshes when screenshots change.** After the **Index embedded images** command, recognized text updates when the editor saves a screenshot, when an image is pasted and when an outside edit is detected. This applies only in indexed folders.
- **The Image text section records the Screenshot's Fingerprint.** This is the same SHA-256 of the exact bytes that Editable Screenshots already uses, so the term keeps one meaning.
- **This repository is archived.** Its glossary terms and ADRs move to the Editable Screenshots repository.

## Image text section format

Each embed of a Screenshot in an indexed folder gets a collapsed callout directly beneath it:

```markdown
![[QNAP – Speicherpool erstellen.webp]]

> [!image-text]- Image text
> <!-- fingerprint: <SHA-256 of the Screenshot> -->
> <recognized text>
```

The plugin identifies its own sections only by the `image-text` callout type, never by the title. The title is always "Image text", whatever language Obsidian's interface uses. If it followed each user's language, re-indexing by teammates with different languages would keep rewriting it and show up as Git changes. Because the section sits right under its embed, it stays attached when Obsidian rewrites the link after a rename. Clicking a search result also lands next to the image. If a note embeds the same Screenshot more than once, only the first embed gets a section. Once notes contain this format, changing it means migrating them, so it is fixed before the first release.
