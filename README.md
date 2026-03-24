# OfficeMD

OfficeMD is an opinionated Markdown notebook framework designed for humans working with AI agents. It gives notebooks a predictable structure so notes are easy to read, easy to maintain, and easy for agents to use as working context.

The framework is built around a few simple ideas:

- all notes are Markdown
- all dates use `YYYY-MM-DD`
- active work stays separate from archived material
- templates define how notes should be created
- humans and agents follow the same notebook conventions

## What An OfficeMD Notebook Is

An OfficeMD notebook is a directory of Markdown documents organized for ongoing work, meetings, and durable knowledge.

It is designed to support:

- a single at-a-glance TODO dashboard
- structured meeting notes
- domain-based knowledge organization
- low-noise collaboration with agents

## Directory Structure

```text
/
├── AGENT_CONVENTIONS.md
├── AGENTS.md
├── CLAUDE.md
├── HUMAN_CONVENTIONS.md
├── README.md
├── archive/
│   ├── meetings/
│   └── todos/
├── knowledge/
│   ├── README.md
│   └── <domain>/
│       ├── README.md
│       └── *.md
├── meetings/
│   └── YYYY-MM-DD-[Summary].md
├── templates/
│   ├── KNOWLEDGE_DIRECTORY_README.md
│   ├── KNOWLEDGE_NOTE.md
│   ├── MEETING_NOTE.md
│   ├── TODO_ITEM.md
│   └── TODOS.md
└── todos/
    ├── TODO.md
    └── items/
        └── *.md
```

## Core Conventions

### TODOs

Active task planning lives in `todos/TODO.md`.

This file should contain exactly three sections:

- `TODO Today`
- `This Week`
- `Ongoing`

Each item should be a single checkbox line, ordered from highest priority to lowest priority within its section:

```md
- [ ] Description of Item [YYYY-MM-DD] [Link to TODO Document with more description]
```

Detailed TODO context belongs in linked files under `todos/items/`.

### Meetings

Meeting notes live in `meetings/` and must use this filename format:

`YYYY-MM-DD-[Summary].md`

Meeting dates inside the note should also use `YYYY-MM-DD`.

### Knowledge

Durable reference material lives in `knowledge/`.

You can create subdirectories for topics, projects, or domains, but every knowledge subdirectory must include a `README.md` that explains:

- what the directory is for
- what kinds of notes belong there

### Archives

Archived notes are stored separately to keep active context small:

- `archive/todos/`
- `archive/meetings/`

Agents should not use archived notes as default context unless explicitly asked.

## Templates

Use the templates in `templates/` when creating new notes:

- `templates/TODOS.md` for the main TODO dashboard
- `templates/TODO_ITEM.md` for detailed TODO documents
- `templates/MEETING_NOTE.md` for meeting notes
- `templates/KNOWLEDGE_NOTE.md` for knowledge notes
- `templates/KNOWLEDGE_DIRECTORY_README.md` for new knowledge subdirectory README files

## Human And Agent Rules

OfficeMD includes explicit operating guidance for both humans and assistants:

- `HUMAN_CONVENTIONS.md`
- `AGENT_CONVENTIONS.md`
- `AGENTS.md`
- `CLAUDE.md`

These documents define how to create notes, how to organize the notebook, and how agents should behave around archives and templates.

## Common Workflows

### Start A New Notebook

1. Create the standard directories: `todos/`, `meetings/`, `knowledge/`, `archive/`, and `templates/`.
2. Add the OfficeMD convention files and templates.
3. Create `knowledge/README.md`.
4. Create `todos/TODO.md` from `templates/TODOS.md`.

### Add A New Knowledge Area

1. Create a subdirectory under `knowledge/`.
2. Add a `README.md` using `templates/KNOWLEDGE_DIRECTORY_README.md`.
3. Add notes in Markdown under that directory.

### Add A Meeting Note

1. Create a file in `meetings/` named `YYYY-MM-DD-[Summary].md`.
2. Use `templates/MEETING_NOTE.md`.
3. Record the agenda, discussion, decisions, and action items.

### Add Or Update TODOs

1. Update `todos/TODO.md`.
2. Keep the three required sections.
3. Put highest-priority items first.
4. Link each item to a detailed TODO document when more context is needed.

### Archive Old Material

1. Move completed TODO material to `archive/todos/`.
2. Move stale meeting notes to `archive/meetings/`.
3. Leave archived notes intact as historical records.

## Example Agent Requests

- “Initialize a new OfficeMD notebook.”
- “Create a new knowledge area for project planning.”
- “Add a meeting note for 2026-03-24 roadmap sync.”
- “Update `todos/TODO.md` based on the current project context.”
- “Archive completed TODO items and stale meetings.”

## Purpose

OfficeMD exists to make notebooks easier to use as shared working memory between humans and agents. The goal is not maximum flexibility. The goal is clarity, consistency, and lower context overhead.

