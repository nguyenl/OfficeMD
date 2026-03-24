# OfficeMD Product Requirements Document

## Overview

OfficeMD is an opinionated Markdown note-taking framework designed to be easy for both humans and AI agents to use. It standardizes how notes are created, organized, and archived so that a notebook remains useful as working memory, reference material, and execution context.

OfficeMD is optimized for agentic workflows. A user should be able to point an agent at a notebook and rely on predictable structure, note types, naming expectations, and archive rules. The system reduces ambiguity for note creation while keeping the content human-readable and easy to maintain over time.

## Problem Statement

Most note systems are flexible, but that flexibility makes them difficult for agents to use reliably. Notes are often inconsistent in format, mixed in purpose, hard to prioritize, and noisy due to stale or historical material remaining in active directories.

OfficeMD solves this by:

- enforcing Markdown as the storage format
- defining note-type templates in `/templates`
- distinguishing active notes from archived notes
- requiring predictable metadata for task tracking
- standardizing dates as `YYYY-MM-DD`
- establishing human and agent operating conventions
- supporting domain-oriented knowledge organization

## Goals

- Create a notebook structure that is easy for humans to navigate.
- Create a framework that agents can use with minimal interpretation.
- Support multiple note types including TODOs, meetings, and general knowledge.
- Make note lifecycle management explicit, especially for archiving completed or stale content.
- Keep active working context small and relevant.
- Make it easy to initialize a new notebook and expand knowledge areas over time.

## Non-Goals

- Real-time collaboration features
- Rich text or non-Markdown storage formats
- Database-backed note storage
- Automatic semantic search or embeddings as a core requirement
- Replacing a user’s preferred editor or git workflow

## Primary Users

- Individual knowledge workers who want structured Markdown notebooks
- Developers and technical users working alongside AI coding assistants
- Teams or individuals who want reproducible note conventions for human and agent collaboration

## Core Principles

### 1. Markdown First

All notes are stored as Markdown files. This keeps content portable, diff-friendly, easy to inspect, and easy for agents to parse.

### 2. Convention Over Configuration

OfficeMD is intentionally opinionated. Templates, required sections, archive behavior, and directory structure are part of the framework.

### 3. Active Context Should Stay Small

Completed TODO notes and stale meeting notes should be archived so humans and agents spend less time traversing irrelevant historical material.

### 4. Knowledge Should Be Domain-Oriented

The `knowledge/` directory should support user-created subdirectories for different areas of knowledge. Each subdirectory must include a `README.md` describing its purpose and what belongs there.

## Supported Note Types

### TODO Notes

TODO tracking in OfficeMD is centered around a single dashboard file at `todos/TODO.md`. This file provides a one-page view of current work and links out to detailed TODO documents when more context is needed.

The dashboard must support:

- three sections: `TODO Today`, `This Week`, and `Ongoing`
- one-line checkbox items for quick scanning
- highest-priority items listed first within each section
- due dates in-line using `YYYY-MM-DD`
- links to detailed TODO documents for deeper context

### Meeting Notes

Meeting notes capture discussions, decisions, action items, and follow-ups. They should be archivable once stale or no longer relevant to active work.

Meeting note filenames must use the convention `YYYY-MM-DD-[Summary].md`.

### Knowledge Notes

Knowledge notes capture durable reference information. These live under `knowledge/` and may be grouped into user-defined domain subdirectories.

## Information Architecture

OfficeMD notebooks should follow a predictable directory structure:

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
│   └── *.md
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

## Functional Requirements

### FR1. Markdown-Based Notes

- The framework must store all notes as `.md` files.
- Templates must also be Markdown documents.
- All dates in notes and templates must use the `YYYY-MM-DD` format.

### FR2. Template-Driven Note Types

- OfficeMD must define note types under `/templates`.
- Humans and agents must be able to reference templates to create or update notes consistently.

### FR3. TODO Note Standard

- The notebook must include a single active TODO dashboard at `todos/TODO.md`.
- `todos/TODO.md` must contain exactly three sections:
  - `TODO Today`
  - `This Week`
  - `Ongoing`
- Each TODO entry in `todos/TODO.md` must be a single checkbox list item.
- Items in each section must be ordered from highest priority to lowest priority.
- Each TODO entry must use this format:
  - `- [ ] Description of Item [YYYY-MM-DD] [Link to TODO Document with more description]`
- The linked TODO document should contain the fuller context, notes, and implementation details for that item.
- Detailed TODO documents should live under `todos/items/`.
- Completed items should be removed from the active dashboard when archived.

### FR4. Meeting Note Standard

- Meeting note filenames must use the convention `YYYY-MM-DD-[Summary].md`.
- Meeting note metadata dates must use the `YYYY-MM-DD` format.

### FR5. Knowledge Directory Standard

- The notebook must include a `knowledge/` directory.
- Users must be able to create subdirectories in `knowledge/` for different domains or areas.
- Every `knowledge/` subdirectory must contain a `README.md`.
- Each subdirectory `README.md` must describe what the domain contains and what kinds of notes belong there.

### FR6. Human and Agent Conventions

- The framework must define instructions for humans on how to organize and maintain the notebook.
- The framework must define instructions for agents on how to operate safely within the notebook.
- These conventions must be available in Markdown within the repository.

### FR7. Agent Rule Files

- The framework must provide both `AGENTS.md` and `CLAUDE.md`.
- These files must explain the operating rules for agent behavior within OfficeMD notebooks.
- The rules should be aligned so different assistants can follow the same notebook conventions.

### FR8. Archive Behavior

- Agents may be asked to archive completed TODO notes.
- Agents may be asked to archive stale meeting notes.
- Archived notes should be moved out of active working directories into archive directories.
- Agents should not inspect archived notes unless the user explicitly requests it.
- Archive behavior exists primarily to reduce irrelevant context for both humans and agents.

### FR9. Notebook Initialization

- A user must be able to ask an agent to initialize a new OfficeMD notebook.
- Initialization should create the standard directory structure and key convention/template files.

### FR10. Knowledge Domain Initialization

- A user must be able to ask an agent to stub a new `knowledge/` subdirectory.
- The stub must include a `README.md` describing the intended purpose of that domain.

## Agent Use Cases

### UC1. Context-Aware Assistance

A user asks an agent to help with a task, and the agent uses the notebook’s Markdown files as structured context.

### UC2. TODO Generation

A user asks an agent to create or update `todos/TODO.md` based on the current notebook context, including linked detailed TODO documents where needed.

### UC3. Archiving Historical Notes

A user asks an agent to archive completed TODO notes or stale meeting notes so active directories stay focused.

### UC4. Knowledge Domain Scaffolding

A user asks an agent to create a new subdirectory under `knowledge/` with the appropriate `README.md` and structure.

### UC5. New Notebook Bootstrap

A user asks an agent to initialize a new OfficeMD notebook with standard folders, templates, and operating rules.

## User Experience Requirements

- A human should be able to understand where new notes belong without reading source code.
- An agent should be able to determine note type from directory placement and template conventions.
- Active work should remain separated from archived material.
- The framework should be easy to inspect in a plain text editor or code editor.

## Success Criteria

- A new notebook can be initialized quickly with a standard structure.
- Humans create notes with consistent formats using the templates.
- Agents can create and maintain a single TODO dashboard plus linked detailed TODO documents with minimal ambiguity.
- Archived material is excluded from normal agent context unless explicitly requested.
- Knowledge domains remain understandable because each domain directory has a `README.md`.

## Risks and Mitigations

### Risk: Users ignore the conventions

Mitigation:
Provide simple templates, lightweight rules, and visible top-level guidance in both human and agent documents.

### Risk: Archive rules are applied too aggressively

Mitigation:
Require explicit user requests for archive operations and preserve archived notes rather than deleting them.

### Risk: Knowledge directories become inconsistent

Mitigation:
Require a `README.md` in every knowledge subdirectory and document the expected structure.

## Open Design Decisions

- Whether TODO and meeting notes should include YAML frontmatter in addition to section-based metadata
- Whether OfficeMD should eventually include validation or linting scripts for notebook compliance

## Initial Deliverables

- `PRD.md`
- `AGENTS.md`
- `CLAUDE.md`
- `AGENT_CONVENTIONS.md`
- `HUMAN_CONVENTIONS.md`
- note templates under `templates/`
