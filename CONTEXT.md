# Obsidian OCR Screenshot Search

This plugin makes text in vault images discoverable through Obsidian’s built-in Search. It recognizes text on-device and works offline after any initial language download.

## Language

**Recognized text**:
Text extracted from a vault image by OCR.
_Avoid_: Screenshot metadata, transcription

**Embedding note**:
A vault note that displays an image as an embed and is a destination for search matches on that image’s recognized text.
_Avoid_: Parent note, owning note

**Standalone image**:
An image in the vault with no embedding note. Standalone images are outside the first version's search scope.

**Image text section**:
The plugin-managed part of an embedding note that contains the recognized text from its current image embeds.
