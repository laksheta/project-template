---
name: new-project
description: >-
  Scaffold a new standalone project repository from project-template. Use when
  starting a new software, firmware, or hardware project.
---

# New Project

Create a self-contained repository for a new project. Use `project-template` once at creation time; after setup, the new repository should stand completely on its own.

## Steps

1. **Name and initialize the repo**:
   - Choose a short, lowercase, hyphenated folder name (e.g. `temperature-logger`).
   - Create the folder and run `git init -b main` inside it.

2. **Copy starter files into the new repo**:
   - Copy `.gitignore`, `tests/README.md`, `AGENTS.md`, and `.agents/skills/verify-and-ship/SKILL.md` from `project-template`.
   - If the project involves hardware, BOMs, wiring, or circuits, also copy `.agents/skills/hardware-design/SKILL.md`.
   - Do **not** copy this `new-project` skill into the new repo (it belongs only in `project-template`).
   - Tailor `.gitignore` to the project's actual stack and fill in the **Project-specific notes** section of `AGENTS.md` as commands and constraints become known.

3. **Write a fresh `README.md`**:
   - Use `project-template/README.md` and `project-template/CONTRIBUTING.md` as layout references, then write a fresh `README.md` for the new project.
   - Open with a short summary, embed an overview visual from `visuals/` (label concept visuals and mockups), add `## Status`, and link key files under `## Project files`.

4. **Define the first milestone in `tests/README.md`**:
   - Record the smallest usable result, required setup or revision, the first repeatable check, and a measurable pass condition (initially `Pending`).

5. **Add domain folders only as needed**:
   - Hardware projects: create `bom/README.md` and, if wiring or circuitry is involved, `schematic/ltspice/` following `.agents/skills/hardware-design/SKILL.md`.
   - Software/firmware/docs: add `app/`, `firmware/`, `docs/`, or `milestones/` only when the work calls for them, and link useful entry points from the root `README.md`.

6. **Initial commit and remote**:
   - Stage and commit with an imperative subject (e.g. `Set up the project repository`).
   - If the user wants a GitHub repository created right away and `gh` is available, run `gh repo create <name> --public --source=. --remote=origin --push` (or report that the remote is still pending).
