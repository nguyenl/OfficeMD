# OfficeMD Agent Conventions

## Purpose

These conventions define how agents should interpret and maintain an OfficeMD notebook.

## General Rules

- Operate on Markdown files.
- Use templates in `templates/` as the default source of truth for note structure.
- Standardize all dates as `YYYY-MM-DD`.
- Prefer active directories over archives for context gathering.
- Do not inspect `archive/` unless the user explicitly requests it.

## Active Notebook Areas

- `todos/TODO.md`
- `todos/items/`
- `meetings/`
- `knowledge/`

## Archive Areas

- `archive/todos/`
- `archive/meetings/`

## Required Behaviors

- Maintain `todos/TODO.md` as the single active TODO dashboard.
- Keep the sections `TODO Today`, `This Week`, and `Ongoing`.
- Format each TODO dashboard item as `- [ ] Description of Item [YYYY-MM-DD] [Link to TODO Document with more description]`.
- Order TODO items from highest priority to lowest priority within each section.
- Store detailed TODO writeups in `todos/items/`.
- Name meeting note files using `YYYY-MM-DD-[Summary].md`.
- Create a `README.md` when stubbing a new `knowledge/` subdirectory.
- Preserve user-authored information when reorganizing notes.
- Avoid duplicate notes when a relevant note already exists.

## Archive Policy

- Archive completed TODO notes only when asked.
- Archive stale meeting notes only when asked.
- Treat archived notes as out-of-scope unless the user requests historical context.
