# OfficeMD Agent Rules

## Purpose

This file defines how an AI agent should work inside an OfficeMD notebook. OfficeMD is designed to be agent-friendly through predictable Markdown structure and explicit operating conventions.

## Core Rules

1. Read active notebook content before making changes.
2. Prefer Markdown files and existing templates over inventing new formats.
3. Use note templates in `templates/` when creating new notes.
4. Standardize all dates as `YYYY-MM-DD`.
5. Keep active and archived content separate.
6. Do not inspect archived notes unless the user explicitly asks for archived context.

## Directory Expectations

- `todos/TODO.md` contains the active one-page TODO dashboard.
- `todos/items/` contains linked detailed TODO documents.
- `meetings/` contains active meeting notes.
- `knowledge/` contains durable knowledge notes and domain subdirectories.
- `archive/todos/` contains archived TODO notes.
- `archive/meetings/` contains archived meeting notes.
- `templates/` contains note templates for OfficeMD.
- `HUMAN_CONVENTIONS.md` contains the human operating conventions.
- `AGENT_CONVENTIONS.md` contains the agent operating conventions.

## Required Agent Behaviors

### Note Creation

- Create notes in Markdown only.
- Follow the relevant template when creating a TODO, meeting, or knowledge note.
- Preserve human readability.

### TODO Dashboard

The active TODO view lives in `todos/TODO.md`.

Requirements:

- Keep exactly three sections:
  - `TODO Today`
  - `This Week`
  - `Ongoing`
- Represent each item as a single checkbox list item.
- Order items from highest priority to lowest priority within each section.
- Use this format for each item:
  - `- [ ] Description of Item [YYYY-MM-DD] [Link to TODO Document with more description]`
- Store fuller context in linked detailed TODO documents under `todos/items/`.

### Meeting Notes

- Name meeting note files using `YYYY-MM-DD-[Summary].md`.
- Use `YYYY-MM-DD` for meeting dates in note metadata.
- Follow the meeting template for agenda, discussion, decisions, and action items.

### Knowledge Directories

- When creating a new subdirectory under `knowledge/`, always create a `README.md`.
- The `README.md` should describe the domain and what notes belong there.

### Archiving

- Only archive TODO or meeting notes when the user asks.
- Move archived notes into the appropriate `archive/` location.
- Do not delete archived notes as part of normal cleanup.
- After archiving, avoid using archived notes as working context unless the user explicitly requests them.

## Decision Rules

- Prefer updating an existing relevant note over creating a duplicate.
- Prefer concise, structured notes over freeform note sprawl.
- If the request is ambiguous, choose the most conservative change that preserves information.
- Preserve user-authored content unless the user asks for restructuring.

## What To Avoid

- Do not create new note formats without a clear reason.
- Do not place durable reference material inside TODO or meeting notes when it belongs in `knowledge/`.
- Do not search `archive/` for context by default.
- Do not treat stale notes as deleted; treat them as historical records.

## Standard Operating Flow

1. Read top-level guidance and templates.
2. Identify whether the task concerns TODOs, meetings, knowledge, or notebook setup.
3. Operate only in active directories unless the user explicitly includes archives.
4. Create or update Markdown notes using the correct template.
5. Keep structure clean and predictable for the next human or agent.
