# Repository conventions

## Start a project

Use a short, lowercase, hyphenated repository name such as `temperature-logger`. Create a new folder and run `git init -b main` there (or generate from this repository on GitHub).

Copy `.gitignore`, `tests/README.md`, `AGENTS.md`, and `.agents/skills/verify-and-ship/SKILL.md` from `project-template` into the new repository. For hardware projects, also copy `.agents/skills/hardware-design/SKILL.md`. Keep `.agents/skills/new-project/SKILL.md` in `project-template` only. After setup, the new repository stands on its own and does not need to reference `project-template`.

Tailor `.gitignore` by removing unused stack sections, fill in the **Project-specific notes** in `AGENTS.md` as commands become known, write a fresh `README.md` using the example layout, embed an overview visual, and define one small first milestone with a repeatable check in `tests/README.md`. Choose a license if you want to grant reuse rights.

## Minimum content

| Path | What belongs there |
| --- | --- |
| `README.md` | A short project description, an embedded overview visual, current status or finished result, and links to the project files. Include a short quick start if useful. |
| `AGENTS.md` | Portable agent rules plus a short **Project-specific notes** section with this repo's commands, target hardware, and constraints. |
| `visuals/` | A project photo, screenshot, or concept illustration that shows what the project looks like or how its main parts work together. Use descriptive alt text in the README and caption mockups. |
| `tests/README.md` | Repeatable checks (with check type, expected result, and actual result) plus current next steps or blockers. |
| `bom/README.md` (hardware projects) | A sourced bill of materials for the first build, with Shopee Indonesia as the first marketplace to check. Link it from the main README. |
| `schematic/ltspice/` (hardware with wiring or circuitry) | The native LTspice `.asc` schematic and a README that links to it. Link that README from the main README. |
| `.gitignore` | Local files and generated output that should stay out of Git. Trim or extend the starter rules for the tools this project uses. |

## Project folders

Add folders as the work calls for them. Link useful entry points from the root README.

| Folder | Content |
| --- | --- |
| `docs/` | Detailed assembly, setup, operating instructions, design decisions, or supporting notes. Link each useful document from **Project files**. |
| `app/` | Standalone application source and instructions to build or run it. Use the framework's normal layout within the app. |
| `firmware/` | Microcontroller source, board and toolchain details, and build and flash steps. |
| `milestones/` | Milestone plans and acceptance criteria when they need more room than the root README. |

## Bill of materials

List each part, the quantity for one build, and the model or key specifications. Add schematic reference designators when available. Check Shopee Indonesia first and use another Indonesian marketplace when a suitable Shopee listing is unavailable. Link the matching listings, record prices in rupiah (Rp) with the date checked, and say whether each price is per part or per line item. Label estimates and mark any unconfirmed choices or unavailable parts.

## Circuit schematic

Use LTspice for circuit schematics. Save the editable `.asc` file in `schematic/ltspice/` and link it from `schematic/ltspice/README.md`. Use that README to describe what the schematic covers and record any checks or simulations you ran. Link this page under **Project files** in the main README.

## Document the finished result

Finish the applicable hardware deliverables before marking the project complete. Confirm that the linked BOM reflects the parts used and that the editable LTspice schematic reflects the wiring or circuit built.

Update **Status** on the main README with what was built and what you verified. Show the finished project there with a build photo or app screenshot when available. If you have a demo video or release, link it from the same section. Use `tests/README.md` for the steps, measurements, and results behind the summary, keeping build, software test, simulation, and physical hardware results separate.

## Git commits

Use as many commits as the work needs. Keep each commit focused on one coherent change.

Start the subject with an imperative verb and name what changed. Keep the first line short and omit the trailing period. Use a blank line and a body when the reasoning or trade-offs need explanation.

```text
Set up the project repository
Add a wiring diagram for the first prototype
Fix the CSV export timestamps
Document the first bench test
```

## Push completed work

Once the requested work is complete and you have run the applicable checks, push the completed commits to the project's configured public GitHub remote. Follow the project's branch workflow and verify that the remote branch contains the finished commits. If the project has no configured public remote yet, create one (e.g. `gh repo create <name> --public --source=. --remote=origin --push`) or report that the push is pending.
