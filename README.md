# Golgy Claude Plugin

Official Claude Plugin Bundle for **[Golgy](https://golgy.xyz)** — combining Golgy's remote MCP server (`https://app.golgy.xyz/mcp`) with built-in **Socratic tutoring** and **incremental `Study → Unit → Concept`** skills.

## What's Included

- **MCP Server (`golgy`):** Connects via OAuth to `https://app.golgy.xyz/mcp` with 7 tools:
  - Read: `list_studies`, `get_study_map`, `get_due_items`
  - Write: `create_study`, `create_unit`, `add_concept`, `log_evidence`
- **Skills:**
  - `golgy-tutor` — Socratic tutoring anchored to your Golgy mastery levels (`0–5`), automatically logging observations and capturing new concepts.
  - `golgy-study-unit` — Maps any course, YouTube playlist, book, or paper into lightweight `planned` Units and populates Concepts + FSRS active-recall items only for the Units you actually cover.

## Install

Add this repository as a Claude Plugin Bundle (or submit via `https://claude.ai/directory/manage` → **Submit new → Plugin bundle**), then sign in to your free Golgy account at [app.golgy.xyz](https://app.golgy.xyz).
