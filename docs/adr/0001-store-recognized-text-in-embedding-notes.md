# Store recognized text in embedding notes

Use a plugin-managed Markdown section in each embedding note so Obsidian’s built-in Search can return that note for a match on text in its images. Separate generated notes would make those files the search results and require an extra step to reach the original note. This choice makes recognized text part of the vault’s Markdown and therefore subject to the vault’s existing sync and backup behavior.

The first vault-wide scan starts with an explicit **Index embedded images** command. Subsequent image and embed changes update the affected notes, and re-indexing can replace manual edits to the generated section. Removing an embed removes its stale text, and a cleanup command removes the generated sections across the vault.

Verify the layout on a disposable copy of the sysadmin vault before enabling indexing in the working vault. Search for text that appears only inside embedded PNG and WebP screenshots and confirm that clicking each result opens its embedding note in Obsidian. Use a collapsed **Image text** section in Reading view if that passes, with a visible section at the bottom of the note as the fallback.

## Compatibility check

On Obsidian 1.15.1, built-in Search returned the embedding note for text from synthetic PNG and WebP screenshots stored in collapsed Markdown callouts. Clicking each match opened its embedding note. Control notes that embedded the same images without the generated text did not appear in the results. Use the collapsed callout for the first version.
