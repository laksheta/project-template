# Agent instructions

<!-- Copy this file into each new project repository and fill in the Project-specific section at the bottom. -->

- Keep the root `README.md` short. Open with a brief description, embed an overview visual from `visuals/` immediately after the intro (with descriptive alt text; caption concept visuals and mockups), summarize current **Status**, and link key files under **Project files**. Put detailed assembly, setup, or operating notes in `docs/` and link them from the root README.
- Keep detailed checks and measurements in [tests/README.md](tests/README.md). Record build, software test, simulation, and physical hardware/bench results separately with date, setup, and observed outcome. Report which checks you ran and which remain pending.
- Keep decisions, measurements, blockers, and next steps inside the repository so future sessions never depend on external chat history.
- For hardware projects, keep the bill of materials (`bom/README.md`), native LTspice schematic (`schematic/ltspice/`), firmware pin assignments (`firmware/`), and test instructions (`tests/README.md`) in sync whenever any of them changes. Follow `.agents/skills/hardware-design/SKILL.md` when present.
- When finishing a task or milestone, follow `.agents/skills/verify-and-ship/SKILL.md` to run applicable checks, update `tests/README.md` and `README.md`, commit cleanly, and push completed work to the configured remote.
- Keep Git commits focused on one coherent change. Start the subject with an imperative verb, keep the first line short, and omit the trailing period. Add a blank line and body only when reasoning or trade-offs need explanation.

## Project-specific notes

<!-- Replace these placeholders with this repository's actual commands, target hardware, and constraints. -->
- **Stack / target:** (e.g. Python 3.14 on Windows / ESP32-WROOM-32 / static HTML)
- **Run / build:** (command)
- **Test / verify:** (command or manual procedure)
- **Constraints / gotchas:** (anything an agent must know before editing)
