---
aliases: [CLAUDE]
tags: [meta, claude]
title: CLAUDE
date created: Monday, March 2nd 2026, 12:00:00 am
date modified: Monday, March 2nd 2026, 12:00:00 am
linter-yaml-title-alias: CLAUDE
---

# CLAUDE

This file contains instructions and best practices for Claude when working inside this Obsidian vault. It documents the vault's conventions, structure, and rules that must be followed to keep everything consistent.

---

## Vault Overview

This is **Bramses' Highly Opinionated Vault 2023** — a fully opinionated Obsidian knowledge base combining:

- **PARA method** (Projects, Areas, Resources, Archive) under `_PARA/`
- **Zettelkasten** slip-box notes at the vault root
- **Periodic notes** (daily, weekly, quarterly) under `Calendar/`
- **Computed views** via Dataview and Tasks plugin under `Computed/`
- **Databases** (CRM, Recipes, Workouts) under `Databases/`

---

## Folder Structure

```
/
├── _PARA/                  # PARA method: Projects + Archive
│   ├── Projects/           # Active projects (each has its own subfolder)
│   └── Archive/            # Completed/inactive projects
├── Calendar/               # Periodic notes
│   ├── Daily/              # Daily notes (YYYY-MM-DD.md)
│   ├── Weekly/             # Weekly notes (YYYY-Www.md)
│   └── Quarterly/          # Quarterly notes (YYYY-QN.md)
├── Computed/               # Dataview/Tasks query dashboards (do not edit manually)
├── Databases/              # Structured records
│   ├── CRM/                # People/contacts
│   ├── Recipes/            # Recipe notes
│   └── Workouts/           # Workout logs
├── Inbox/                  # Unprocessed captures
│   ├── Computer Capture/   # Captures from desktop
│   └── Smartphone Capture/ # Captures from phone
├── Private/                # Private notes and attachments
│   └── Attachments/        # All attachments go here
├── Readwise-Example/       # Readwise highlight imports
├── Templates/              # Templater templates (linter ignores this folder)
├── _tests/                 # Test notes
├── _tutorial/              # Tutorial notes
└── [timestamp].md          # Zettelkasten notes at vault root
```

---

## File Naming Conventions

| Note Type | Format | Example |
|---|---|---|
| Zettelkasten | `YYYYMMDDHHmm.md` | `202212090137.md` |
| Daily note | `YYYY-MM-DD.md` | `2022-12-12.md` |
| Weekly note | `YYYY-Www.md` | `2022-W51.md` |
| Quarterly note | `YYYY-QN.md` | `2022-Q4.md` |
| Person (CRM) | Full name | `Jane Doe.md` |
| Recipe | Full name | `Instant Pot Fried Rice.md` |
| Project index | Project name | `Test Project.md` |

**Rules:**
- Never use spaces in Zettelkasten note names — use the timestamp ID only
- Person notes use natural full names (Title Case)
- Project folders and their index notes share the same name

---

## YAML Frontmatter

Every note must have YAML frontmatter. The Obsidian Linter auto-manages many fields on save, but be aware of the schema.

### Standard Fields (all notes)

```yaml
---
aliases: [Human Readable Title]
tags: [tag1, tag2]
title: Human Readable Title
linter-yaml-title-alias: Human Readable Title
date created: Friday, December 9th 2022, 1:37:28 am
date modified: Friday, December 9th 2022, 1:37:28 am
---
```

- **`aliases`**: single-line array — `[Alias One, Alias Two]`
- **`tags`**: single-line array — `[tag1, tag2]` — no `#` prefix
- **`title`**: inserted and managed by Linter (from H1 or filename)
- **`linter-yaml-title-alias`**: managed by Linter — do not edit manually
- **`date created`** / **`date modified`**: format is `dddd, MMMM Do YYYY, h:mm:ss a` — managed by Linter on save

### Zettelkasten Note Extra Fields

```yaml
projects: []
```

### Person/CRM Note Extra Fields

```yaml
phone:
email:
url:
instagram:
twitter:
linkedin:
birthday:
lastContacted:
relationship:
```

### Daily Note Extra Fields

```yaml
location: [lat, lon]
```

### Tag Reference

| Tag | Used For |
|---|---|
| `zettel` | Zettelkasten slip-box notes |
| `daily` | Daily notes |
| `weekly` | Weekly notes |
| `people` | CRM / person notes |
| `meta` | Vault meta notes (like this one) |
| `claude` | Notes created or managed by Claude |
| `readme` | README-style documentation |

---

## Wikilinks and Linking

- Use **shortest path wikilinks**: `[[Note Name]]` not `[[Folder/Note Name]]`
- The vault setting `newLinkFormat: "shortest"` and `alwaysUpdateLinks: true` are active — links auto-update on rename
- Navigation pattern for periodic notes: `<< [[prev]] | [[next]] >>`
- Cross-reference Zettelkasten notes using their ID: `[[202212090136]]`
- Use footnotes for external sources: `[^1]` with definition at bottom of file

---

## Linter Rules (Auto-Applied on Save)

The Obsidian Linter runs on every save (except in `Templates/`). When creating or editing notes, write with these rules in mind — they will be enforced automatically:

- **YAML timestamp**: `date created` and `date modified` auto-updated
- **YAML title**: `title` key inserted from H1
- **Title alias**: `linter-yaml-title-alias` managed automatically
- **Tags**: moved from body to YAML frontmatter; hashtags stripped
- **Array style**: `aliases` and `tags` formatted as single-line arrays
- **Headings**: Title Case enforced (with exceptions: macOS, iOS, JavaScript, TypeScript, etc.)
- **Trailing spaces**: removed (two-space line breaks preserved)
- **Paragraph blank lines**: blank line before and after each paragraph
- **Ordered lists**: ascending style (`1. 2. 3.`)
- **Unordered lists**: consistent marker style
- **Ellipsis**: `...` replaced with `…`
- **Compact YAML**: no leading/trailing blank lines in frontmatter
- **Line break at document end**: always one trailing newline
- **Footnotes**: moved to bottom of document
- **No bare URLs**: wrap URLs in `<>` unless in backticks, brackets, or quotes

---

## Plugins Reference

| Plugin | Purpose |
|---|---|
| **Dataview** | Query notes as a database; powers `Computed/` dashboards |
| **Tasks** | Task management with `tasks` codeblocks |
| **Templater** | Template engine using `<% %>` syntax |
| **Calendar + Periodic Notes** | Daily/weekly/quarterly note creation |
| **Kanban** | Project kanban boards (`Kanban.md` in each project) |
| **Obsidian Git** | Auto-backup to git; commit msg: `vault backup: {{date}}` |
| **Folder Note** | Folder index notes share folder name |
| **Waypoint** | Auto-generates `%% Begin Waypoint %%` TOC in folder notes |
| **QuickAdd** | Quick capture and macro automation |
| **Natural Language Dates** | Parse dates from natural language |
| **Linter** | Enforces formatting rules on save |
| **Dataview JS** | Enabled — can use `dataviewjs` codeblocks |
| **Excalidraw** | Embedded drawings |
| **Map View** | Location-aware notes |

---

## Computed Notes (Do Not Edit)

Notes in `Computed/` are **read-only dashboards** powered by Dataview and Tasks queries. Do not manually add content to them — their output is generated dynamically.

| File | What It Shows |
|---|---|
| `Computed/Tasks.md` | Tasks from daily notes, inbox, and projects |
| `Computed/CRM.md` | All CRM contacts as a Dataview table with social links |
| `Computed/Workouts.md` | Workout database |
| `Computed/Trackers.md` | Habit/tracker data |
| `Computed/To Process.md` | Items queued for processing |

---

## Project Structure

Each project lives in `_PARA/Projects/<Project Name>/` and contains:

```
Test Project/
├── Test Project.md   # Index note with Waypoint TOC and project description
├── Kanban.md         # Kanban board for task tracking
├── Resources.md      # Reference material
└── Scratchpad.md     # Working notes
```

The project index note uses a Waypoint block (`%% Begin Waypoint %%`) that auto-updates with links to all files in the folder. When creating a new project, always create all four files.

---

## Zettelkasten Notes

- Stored at the **vault root** (not in any subfolder)
- Named with a **14-digit timestamp**: `YYYYMMDDHHmm.md`
- Created from `Templates/Zettelkasten Note.md`
- Always include a footnote `[^1]` citing the original source
- Use wikilinks to link related zettels: `[[202212090136]]`
- Tag with `zettel`
- Include a `projects: []` YAML field for project association

---

## Periodic Notes

### Daily Notes (`Calendar/Daily/YYYY-MM-DD.md`)

Structure:
1. Navigation: `<< [[prev-day]] | [[next-day]] >>`
2. Week link: `Week: [[YYYY-Www]]`
3. `## Things I Need To Do` → `### todo/daily` (Tasks plugin target)
4. `## Events That Happened Today`
5. `## Thoughts I Had Today`
6. `## Random Note Review` — three random note links for spaced repetition
7. `## Capture Notes From Today` — Dataview query for inbox captures

### Weekly Notes (`Calendar/Weekly/YYYY-Www.md`)

Structure:
1. Navigation: `<< [[prev-week]] | [[next-week]] >>`
2. Quarterly link
3. `## Retro` — reflection questions
4. `## Open Projects` — Dataview table of active projects
5. `## Commitments` — sections per day (`### todo/monday` … `### todo/sunday`)

### Quarterly Notes (`Calendar/Quarterly/YYYY-QN.md`)

Quarterly planning and review.

---

## Attachments

All attachments (images, PDFs, etc.) go in **`Private/Attachments/`** — this is configured in Obsidian settings (`attachmentFolderPath`).

---

## Privacy

Notes in `Private/` are personal and sensitive. Do not read, copy, or reference their content unless the user explicitly asks. The `.gitignore` may exclude this folder.

---

## Git Practices

- Commit message format: `vault backup: {{date}}`
- Always pull before push (sync method: merge)
- The Obsidian Git plugin handles automated backups
- When committing manually, use descriptive messages about what changed

---

## Capture Workflow (CODE Framework)

The vault follows a **Capture → Organize → Distill → Express** loop:

1. **Capture** — Quick input via QuickAdd, iOS Shortcuts, or Alfred/Shimmering Obsidian
   - Computer captures → `Inbox/Computer Capture/YYYY-MM-DD-HH-mm-ss.md`
   - Smartphone captures → `Inbox/Smartphone Capture/YYYY-MM-DD--HH-mm-ss.md` (double dash)
   - Quick thought → captured with `#to-process` tag
2. **Organize** — Aggregated in `Computed/To Process.md` via Dataview
3. **Distill** — Processed into Zettelkasten notes or assigned to projects
4. **Express** — Published to Digital Garden or delivered via PARA projects

---

## QuickAdd Macros

Configured macros in QuickAdd (do not edit directly in plugin settings):

| Macro | Description |
|---|---|
| Capture Thought | Adds to `Inbox/Computer Capture/{{DATE:YYYY-MM-DD-HH-mm-ss}}` with `#to-process` |
| Add to Project Scratchpad | Appends captured content to a chosen project's `Scratchpad.md` |
| Create New Project | Scaffolds a full project folder (index, Kanban, Resources, Scratchpad) |
| Add to Project Kanban | Adds a task to a project's `Kanban.md` |
| Add Kanban to Weekly | Generates weekly Kanban from project data |
| Move Zettel to Private | Archives a root Zettelkasten note into `Private/` |

Custom scripts live in `_scripts/` — do not modify unless explicitly asked.

---

## Claude-Specific Guidelines

When working in this vault, follow these rules:

1. **Respect the linter** — write frontmatter correctly so the linter can process it cleanly on the next save
2. **Use shortest wikilinks** — `[[Note Name]]` not full paths
3. **No hashtags in YAML tags** — write `tags: [foo, bar]` not `tags: [#foo, #bar]`
4. **Single-line arrays** — `aliases: [One, Two]` not multi-line
5. **Title Case headings** — follow the linter's heading capitalization rules
6. **No bare URLs** — wrap in `<url>` or use `[text](url)` markdown format
7. **One trailing newline** — files end with exactly one blank line
8. **Attachments in `Private/Attachments/`** — never drop files elsewhere
9. **Do not edit `Computed/` notes** — they are auto-generated dashboards
10. **Waypoint blocks are auto-managed** — do not manually edit `%% Begin Waypoint %%` blocks
11. **Templates folder is linter-exempt** — `<% %>` syntax is safe there
12. **Use footnotes for sources** — external references go at the bottom as `[^n]`
13. **Check existing notes before creating** — avoid duplicating a note that already exists
14. **New Zettelkasten notes use current timestamp** — format `YYYYMMDDHHmm`
