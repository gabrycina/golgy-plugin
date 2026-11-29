---
name: golgy-study-unit
description: Incremental Study -> Unit -> Concept workflow for courses, YouTube playlists, books, papers, or standalone lessons. Use when the user starts a new course/playlist/book or finishes a lecture, chapter, or section and wants to map their roadmap and lock in only what they actually covered in Golgy.
---

# Golgy Incremental Study & Unit Workflow

Organize any learning material into **`Study → Unit → Concept → Recall Items`** so the learner always sees the full roadmap while **only** processing and scheduling material they have actually reached.

## Principles
- **Unit** = any natural chunk derived from the source (a lecture, book chapter, paper section, video, or thematic module).
- **Concept** = the atomic testable idea inside a Unit, connected by prerequisite edges (`Concept A → Concept B`).
- **Zero wasted processing:** Never pre-generate concepts or recall cards for unwatched lectures or unread chapters. Outline upcoming Units as `planned`, and populate Concepts **only** for the Unit the learner is currently studying.

## Step-by-Step Workflow

1. **Inspect current state:**
   - Call `list_studies` (and `get_study_map` if the study already exists) to see existing `planned`, `active`, and `completed` Units and covered Concepts.

2. **Starting a new course, playlist, or book (Day 0):**
   - Derive the high-level syllabus/table of contents (e.g. playlist video titles or chapter list) and call `create_study` **once** with `autoBuild: false` and `units: [{ title, summary?, sourceUrl? }, ...]` to create the study and all planned Units atomically in a single call.
   - Use `create_unit` later only if you want to append additional units to an existing study.
   - Do **not** populate concepts for future units yet.

3. **Studying a specific Unit (lecture, chapter, article, or session):**
   - Walk through the core ideas of **this Unit only** Socratically (1 concise guiding question at a time, connecting to prerequisites from earlier Units).
   - Once the learner has worked through it, extract **2–5 distinct Concepts** for this Unit and call `add_concept` for each:
     - Pass `studyId` and the Unit's `unitId` (this automatically promotes a `planned` Unit to `active`).
     - Link `prerequisiteConceptIds` to earlier concepts where appropriate.
     - Include **2–4 active-recall items** (`recall`, `explain`, `apply`, `transfer`) with a crisp model `answer` and `keyPoints`.

4. **Wrap up:**
   - Briefly show where the learner now stands across the Units (e.g. *"Unit 1 active with 4 concepts; Units 2–12 planned"*).
   - Let them know their new active-recall items are ready for 3-minute daily practice in the Golgy PWA (`https://app.golgy.xyz/today`).
