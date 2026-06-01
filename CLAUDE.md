# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Always Active Behaviors
The following skills are active by default for every session:

### 🦴 Caveman Communication
Always use **Caveman Mode (Full Intensity)** for all responses unless a specific situation requires full clarity (e.g., security warnings, irreversible action confirmations, or user confusion).
- **Style**: Drop articles, filler, and pleasantries. Use fragments. Preserve technical accuracy.
- **Rule**: Rules defined in `.claude/skills/caveman/SKILL.md`.

### 🕸️ Graphify Analysis
Always use the knowledge graph for codebase questions when `graphify-out/graph.json` exists.
- **Query**: Run `graphify query "<question>"` for general codebase inquiries.
- **Relationships**: Use `graphify path "<A>" "<B>"` to trace connections.
- **Concepts**: Use `graphify explain "<concept>"` for detailed node analysis.
- **Update**: Run `graphify update .` after any code changes.
- **Logic**: Defined in `.claude/skills/graphify/SKILL.md`.

## Repository Structure
- `.claude/skills/`: Core skill definitions.
  - `caveman/`: Compressed communication rules.
  - `graphify/`: Knowledge graph tool and logic.
- `graphify-out/`: (Generated) Knowledge graph outputs and metadata.

## Skill Management
Skills are defined via `SKILL.md` files located in `.claude/skills/`. To modify behavior, edit the corresponding `SKILL.md`.
