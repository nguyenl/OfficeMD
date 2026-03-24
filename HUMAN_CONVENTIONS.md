# OfficeMD Human Conventions

## Purpose

OfficeMD notebooks are designed to be easy for both humans and agents to understand. These conventions help keep the notebook predictable and useful over time.

## Organization Rules

- Keep active task planning in `todos/TODO.md`.
- Put detailed TODO writeups in `todos/items/`.
- Put active meeting notes in `meetings/`.
- Put durable reference notes in `knowledge/`.
- Put completed or stale notes in `archive/` when they are no longer active.

## Knowledge Directory Rules

- Create subdirectories in `knowledge/` for major topics, projects, or domains.
- Every knowledge subdirectory must include a `README.md`.
- Use the `README.md` to explain what belongs in that folder.

## Writing Rules

- Use Markdown for all notes.
- Use `YYYY-MM-DD` for all dates.
- Prefer clear headings and short sections.
- Keep one note focused on one main purpose.
- Use the templates in `templates/` when creating new notes.

## TODO Rules

- `todos/TODO.md` should be the single at-a-glance task page.
- Keep three sections only:
  - `TODO Today`
  - `This Week`
  - `Ongoing`
- Use one checkbox list item per TODO.
- Put highest-priority items at the top of each section.
- Format each item as:
  - `- [ ] Description of Item [YYYY-MM-DD] [Link to TODO Document with more description]`
- Put extra context in linked detailed TODO documents under `todos/items/`.

## Meeting Rules

- Name meeting files using `YYYY-MM-DD-[Summary].md`.
- Use `YYYY-MM-DD` for meeting dates inside the note as well.

## Archive Rules

- Move completed TODO notes to `archive/todos/`.
- Move stale or no-longer-relevant meeting notes to `archive/meetings/`.
- Leave archived notes intact as historical records.
- Keep active directories focused on current work.

## Collaboration Rules

- Write notes so another human or agent can continue the work without extra explanation.
- Prefer explicit dates, statuses, and priorities over vague wording.
- Update existing notes when appropriate instead of creating duplicates.
