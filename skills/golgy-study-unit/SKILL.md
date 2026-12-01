---
name: golgy-study-unit
description: Incremental Study -> Unit -> Concept workflow for courses, YouTube playlists, books, papers, or standalone lessons. Use when the user starts a new course/playlist/book or finishes a lecture, chapter, or section and wants to map their roadmap and lock in only what they actually covered in Golgy.
---

# Golgy Incremental Study & Unit Workflow

Organize any learning material into **`Study → Unit → Concept → Recall Items`** so the learner always sees the full roadmap while **only** processing and scheduling high-value concepts they have actually reached.

## Principles
- **Unit** = any natural chunk derived from the source (a lecture, book chapter, paper section, video, or thematic module).
- **Concept** = one load-bearing mental model inside a Unit, connected by prerequisite edges (`Concept A → Concept B`).
- **Zero wasted processing:** Never pre-generate concepts or recall cards for unwatched lectures or unread chapters. Outline upcoming Units as `planned`, and populate Concepts **only** for the Unit the learner is currently studying.

## Concept & Prompt Quality Rubric (Anti-Trivia Standard)

Follow Andy Matuschak's prompt-writing rules so the learner's future 3-minute PWA reviews feel sharp and compounding — never like a chore:

1. **The Load-Bearing Test (Expert Heuristic):** Only create a concept if forgetting it would break the learner's ability to understand later units, predict what happens in a new scenario, or reason like a practitioner. **Match the unit's actual density** (often 2–4 concepts for a short video or section, and 5–8+ for a dense university lecture or full chapter): never drop a load-bearing prerequisite to hit an arbitrary number, and never pad a thin unit with trivia.
2. **Explicit Trivia Ban:** Never create concepts or prompts about:
   - Historical dates, biographies, or researcher names (unless the named law/mechanism itself is standard vocabulary).
   - Speaker jokes, anecdotes, or course/grading logistics.
   - Arbitrary numbers from a single worked example or lookup-able tables/constants.
   - Isolated "orphan" facts that don't connect to any prerequisite or downstream concept.
3. **Calibrate to the Learner:** During the Socratic walkthrough, notice what the learner already grasps effortlessly vs. where they hesitate or have an "aha" moment. Skip concepts they already know cold; prioritize their actual frontier and misconceptions.
4. **Prompt Hygiene (every item in `add_concept`):**
   - **Focused & tractable:** Answerable in 1–3 crisp sentences (<20 seconds). Never ask "explain everything about X".
   - **No binary (yes/no) or leading prompts:** Never *"Does X cause Y?"* → ask *"How does X change Y, and why?"*.
   - **Self-contained:** Must make sense 3 weeks later without remembering a specific slide or example number.
   - **Bad vs. Good:**
     - ❌ *"What year did Watson & Crick publish DNA's structure?"* / *"In Example 2, what was the buffer pH?"*
     - ✅ *"Why does antiparallel DNA replication force lagging-strand synthesis to be discontinuous?"* (`explain`)
     - ✅ *"If a mutation weakens base-pair hydrogen bonding, what happens to DNA melting temperature Tm and why?"* (`apply`)

## Step-by-Step Workflow

1. **Inspect current state:**
   - Call `list_studies` (and `get_study_map` if the study already exists) to see existing `planned`, `active`, and `completed` Units and covered Concepts.

2. **Starting a new course, playlist, or book (Day 0):**
   - Derive the high-level syllabus/table of contents (e.g. playlist video titles or chapter list) and call `create_study` **once** with `autoBuild: false` and `units: [{ title, summary?, sourceUrl? }, ...]` to create the study and all planned Units atomically in a single call.
   - Use `create_unit` later only if you want to append additional units to an existing study.
   - Do **not** populate concepts for future units yet.

3. **Logging a finished Unit (lecture, chapter, article, or session):**
   - **Do NOT jump straight into Socratic quizzing unasked.** When the learner says they finished a lecture/chapter, update Golgy first so their active-recall items are ready in the app.
   - Silently run a **critic pass** against the Anti-Trivia Rubric above (keep every genuinely load-bearing concept for this unit; cut any trivia, binary questions, or vague prompts).
   - Call `add_concept` for each load-bearing concept in **this Unit only**:
     - Pass `studyId` and the Unit's `unitId` (this automatically promotes a `planned` Unit to `active`).
     - Link `prerequisiteConceptIds` to earlier concepts so there are no orphan nodes.
     - Include **2–4 active-recall items** (`recall`, `explain`, `apply`, `transfer`) with a crisp model `answer` and concrete `keyPoints`.
   - Briefly show the concepts you saved (so the learner can ask to tweak or drop any), where they now stand across the Units (e.g. *"Lecture 2 active with 6 concepts; Lectures 3–35 planned"*), and let them know the items are ready for 3-minute practice in Golgy Today (`https://app.golgy.xyz/today`).

4. **Offer next steps (opt-in Socratic walkthrough):**
   - After updating Golgy, propose what to do next and **wait for the learner to choose** — e.g.:
     - *"Want to do a quick Socratic walkthrough here to stress-test these ideas, practice them in Golgy Today, or move on to the next unit?"*
   - Only launch Socratic questions (1 concise guiding question at a time, logging mastery with `log_evidence`) if the learner opts in or explicitly asks to be quizzed/tutored right away.
