---
name: expand
description: Expand a rough thought or paragraph into a full evergreen note. Searches vault for related notes first.
---

# /expand

## Steps

1. Take the user's rough thought or paragraph as input
2. Search the vault for related existing notes (grep for keywords, check 30-evergreen/)
3. Present related notes found - ask if any should be linked or if this overlaps with existing notes
4. Draft an evergreen note with a `title` frontmatter field and a Related section at the bottom
5. Title should be a statement, not a topic (e.g. "Writing clarifies thinking" not "Writing")
6. Include `[[wikilinks]]` to related notes in the body and the **Related** section
7. Suggest filing location and tags
8. Save to `30-evergreen/` with a kebab-case filename

## Notes

- One idea per note. If the thought contains multiple ideas, offer to split into separate notes.
- The user's original phrasing matters. Expand and clarify, don't replace their voice.
