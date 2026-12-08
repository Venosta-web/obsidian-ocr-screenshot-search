# Evaluate OCR Extractor before building a separate plugin

[OCR Extractor](https://github.com/jritzi/ocr-extractor), a plugin already listed in the Obsidian Community directory under the MIT license, takes the same approach as ADRs 0001 and 0003. It runs Tesseract.js on the device and writes the recognized text into an expandable callout under each embed, so built-in Search returns the embedding note. Obsidian's developer policies ask authors to contribute to existing projects rather than duplicate them. Before we write a separate plugin, we will test OCR Extractor on a disposable copy of the sysadmin vault and offer what it lacks as contributions.

The evaluation checks the behavior we decided on for a public release:

- **Languages:** English plus the language of Obsidian's interface by default. Language data is downloaded on first use from a pinned source, checked against a SHA-256 hash, and cached in IndexedDB on each device, outside the vault. A manual import works for offline machines. OCR Extractor's README says its Tesseract engine supports only English.
- **Multiple devices:** Each generated section records an image fingerprint, so an unchanged image is neither recognized again nor rewritten, and two synced devices do not cause conflicts. A per-device setting decides whether that device indexes.
- **Scope:** Indexing is off until the user chooses indexed folders. Before writing, the plugin shows how many notes it will change. Writes use `Vault.process` and change only the generated section.
- **Stale text:** Removing an embed removes its text. A cleanup command removes every generated section in the vault.
- **Formats:** PNG, WebP and JPEG embedded in notes. Standalone images are out of scope.
- **Platforms:** Windows, macOS and Linux desktops run OCR. Mobile gets search through the synced Markdown.

If OCR Extractor's maintainer accepts these changes, we contribute them instead of building our own plugin. If not, we build our own plugin under the name **Image Text Search** (ID `image-text-search`, which was not in the community list on 2026-12-08), and the decisions above become its first release.

## Evaluation result

On 2026-12-08 we tested OCR Extractor 2.4.2 with the default Tesseract engine in Obsidian 1.15.1 on Kubuntu. The test used a disposable copy of the sysadmin vault (75 notes, 23 real screenshots) and synthetic English and German PNG, WebP and JPEG screenshots. Extracting text from all notes took 12 seconds for 25 images and wrote each result into a collapsed `[!ocr-extractor]` callout under the embed. Built-in Search returned the embedding note for every synthetic marker, and an image embedded in two notes appeared in both.

| Checklist item | Result |
| --- | --- |
| Languages | Missing. The source calls `createWorker("eng")`, which hard-codes English, and there is no language setting. German text lost its umlauts ("Schlüsseldatei" became "Schlusseldatei"). Built-in Search ignores diacritics, so those words were still found. However, "ß" was read as "l", which broke search for "Grünwaldstraße". Clear German headings were readable, but dense German UI text was partly garbled. |
| Language data and network | Tesseract.js defaults: on first use, the worker script, WASM core and English data are fetched from cdn.jsdelivr.net. The README does not mention this network use. |
| Repeated runs and sync | Satisfied for unchanged content. Running again skipped every embed that already had a callout and rewrote no file, so synced devices do not conflict. |
| Changed images | Missing. After an image was replaced, its callout kept the old text. Nothing records which image version the text came from. |
| Stale text | Missing. Removing an embed left its callout in the note, and no command removes generated callouts. |
| Scope | Partly met. Commands cover the current note, a chosen folder or all notes, and right-click works on files and folders. There is no persistent list of indexed folders. The all-notes confirmation warns about backups but does not say how many notes will change. |
| Automatic updates | Satisfied for local edits. With **Auto-extract attachments** enabled, adding an embed to a note open in the editor added its callout within seconds. A note that was never opened on the device is not tracked, so embeds that arrive through sync are not extracted automatically. |
| Formats and platforms | Exceeds the requirement. It handles PNG, WebP and JPEG, plus PDFs. Its manifest allows mobile, where extraction is limited to the active note. |

### Conclusion

OCR Extractor already provides the core of ADRs 0001 and 0003 on every platform: local Tesseract, text in Markdown under the embed, and built-in Search. What it lacks falls into self-contained changes. In priority order: a language setting with bundled or downloaded language data, refreshing text when an image changes, removing text when an embed is removed, a cleanup command, and disclosing network use in the README. The maintainer asks for a GitHub Discussion before any code contribution, so we will start there. Persistent indexed folders may conflict with the plugin's "simple" principle, so we propose them last.
