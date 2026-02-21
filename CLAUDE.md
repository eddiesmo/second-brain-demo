# Second Brain

Personal knowledge vault. Obsidian-based, git-managed, LLM-collaborative.

## Folder Structure

Folders are numbered for sort order, not priority:
- `00-meta/` - Conventions and repo docs
- `01-journal/` - Daily entries (YYYY/YYYY-MM-DD.md)
- `10-areas/` - Ongoing life/work areas (open-ended, no end date)
- `20-projects/` - Time-bound projects (have a finish line)
- `30-evergreen/` - Permanent notes, one idea per note (zettelkasten-style)
- `40-references/` - Raw reference material, articles, book notes

## Obsidian Conventions

- **Links**: Always use `[[wikilinks]]`, never markdown links
- **Images**: Embed with `![[filename.png]]`
- **Dates**: Always YYYY-MM-DD when used

## Context Loading

When the user mentions an area or project by name, read its context before doing anything else. Context lives at:
- `10-areas/<area>/CONTEXT.md` - areas are always folders
- `20-projects/<project>.md` - simple projects are a single file
- `20-projects/<project>/CONTEXT.md` - complex projects with sub-files get a folder

Projects start as single files. Promote to a folder when you need to store additional files alongside the context.

## Skills

Available skills in `.claude/skills/`:
- `expand` - Turn a rough thought into a full evergreen note
- `consolidate` - Review recent journal entries, extract themes and evergreen candidates
- `commit` - Commit changes to git with concise messages

## Working Principles

- **Never delete content without asking.** Archive or ~~strikethrough~~ instead.
- After significant work, offer to update the relevant CONTEXT.md.
- After significant work, offer to commit changes.
- Match the existing tone - concise, plain language, no filler.
- Don't over-structure. Let notes grow organically.
