---
name: consolidate
description: Review recent journal entries, identify recurring themes, and suggest evergreen notes to extract.
---

# /consolidate

## Steps

1. Read journal entries from the last 7 days (or a user-specified range)
2. Identify recurring themes, ideas mentioned more than once, and unresolved threads
3. Present findings as a summary:
   - **Recurring themes** - ideas that keep coming up
   - **Evergreen candidates** - thoughts worth extracting into permanent notes
   - **Open threads** - unresolved questions or follow-ups
4. For each evergreen candidate, offer to run `/expand` on it
5. Check if any themes map to existing areas or projects
6. Offer to update relevant CONTEXT.md files with new developments

## Notes

- This is a review tool, not an editing tool. Present findings and let the user decide what to act on.
- Default to last 7 days, but accept custom ranges (e.g. "last month", "since Jan 1")
