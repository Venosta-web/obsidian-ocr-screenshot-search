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

**Indexed folder**:
A folder the user has chosen to include. Images are indexed only when their embedding note is in an indexed folder, regardless of where the image file is stored.
_Avoid_: Included folder, watched folder

**Indexing device**:
A device with indexing turned on. Other devices with the plugin installed only receive recognized text through sync.

**Fingerprint**:
The record of a screenshot's exact bytes, as Editable Screenshots defines it. An image text section records the Fingerprint of the image it was read from, so a changed image is recognised again and an unchanged one is skipped.
_Avoid_: Hash, recognition fingerprint
