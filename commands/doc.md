Write or revise documentation in markdown. The output must read clearly in both rendered and raw/unrendered form.

Rules:
- Do not use bold (`**text**`) or italic (`*text*`). These clutter raw markdown without adding value. Use backticks for inline code, commands, paths, config keys, and technical terms — they provide visual clarity in both forms.
- Tables must have aligned columns with consistent whitespace so they read as clean plaintext. Pad cells to match the widest entry in each column.
- No emoji.
- No trailing summary paragraphs restating what was just written.
- Headings should use `##` / `###` hierarchy. Avoid `#` except for the document title.
- Keep prose direct. Lead with the fact, not the preamble.
- Shell commands go in fenced code blocks with `bash` language tag. Do not add `$` prompts.
- When documenting config files, use `ini` or `yaml` language tags as appropriate.
- Prefer bullet lists over numbered lists unless order matters.
- Do not add comments like "see above" or "as mentioned earlier" — the document should stand alone.

$ARGUMENTS
