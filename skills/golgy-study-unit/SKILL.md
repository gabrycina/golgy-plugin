---
"name": "golgy-study-unit"
"description": "Turn a course, playlist, book, paper or lesson into a Golgy study, and save recall items for the part the learner has covered. Use when the user starts a new course or book, or finishes a lecture, chapter or section, and wants it in Golgy."
---

# Golgy study map

## Workflow: map a study and log what was covered

Organize any learning material (a course, YouTube playlist, book, paper, or standalone lesson) into **Study → Unit → Concept → Recall items**, so the learner always sees the full roadmap while **only** processing and scheduling high-value concepts they have actually reached.

Principles:
- **Unit** = any natural chunk derived from the source (a lecture, book chapter, paper section, video, or thematic module).
- **Concept** = one load-bearing mental model inside a unit, connected by prerequisite edges (Concept A → Concept B).
- **Zero wasted processing:** never pre-generate concepts or recall cards for unwatched lectures or unread chapters. Outline upcoming units as `planned`, and populate concepts **only** for the unit the learner is currently studying.

Steps:
1. **Inspect current state:** call `list_studies`, and `get_study_map` if the study already exists, to see its `planned`, `active` and `completed` units and the concepts covered so far.
2. **Starting a new course, playlist, or book (day 0):** derive the high-level syllabus or table of contents (for example playlist video titles or the chapter list) and call `create_study` **once** with `units: [{ title, summary?, sourceUrl? }, ...]` to create the study and all planned units atomically. Use `create_unit` later only to append units to an existing study. Do **not** populate concepts for future units yet.
3. **Logging a finished unit (lecture, chapter, article, or session):**
   - **Do not jump straight into Socratic quizzing unasked.** When the learner says they finished a lecture or chapter, update Golgy first so their recall items are ready in the app.
   - Check the items against the item rules (keep every genuinely load-bearing concept for this unit; cut any trivia, binary questions, or vague prompts).
   - Call `add_concept` for each load-bearing concept in **this unit only**: pass `studyId` and the unit's `unitId` (this promotes a `planned` unit to `active`), link `prerequisiteConceptIds` to earlier concepts so there are no orphan nodes, and include 3 to 4 recall items (`recall`, `explain`, `apply`, `transfer`) with a crisp model `answer` and concrete `keyPoints`.
   - Briefly show the concepts you saved (so the learner can ask to tweak or drop any), where they now stand across the units (for example "Lecture 2 active with 6 concepts; Lectures 3 to 35 planned"), and tell them the items are ready to practice in Golgy Today.
4. **Offer next steps (opt-in Socratic walkthrough):** after updating Golgy, propose what to do next and **wait for the learner to choose**, for example: "Want to do a quick Socratic walkthrough here to stress-test these ideas, practice them in Golgy Today, or move on to the next unit?" Only start Socratic questions (one concise guiding question at a time, logging mastery with `log_evidence`) if the learner opts in or explicitly asks to be quizzed or tutored right away.

## Concept and recall item rules (Anti-Trivia Standard)

Follow Andy Matuschak's prompt-writing rules so the learner's future daily reviews feel sharp and compounding, never like a chore.

1. **The Load-Bearing Test (expert heuristic):** only create a concept if forgetting it would break the learner's ability to understand later units, predict what happens in a new scenario, or reason like a practitioner. **Use no fixed concept count:** create as many concepts as the unit genuinely needs. Keep concepts chunky: one coherent mental model per concept, never split one idea into many tiny micro-nodes, never drop a real prerequisite and never pad with trivia. For a single topic, chapter, or article, use 1 unit rather than forcing a multi-unit course.
2. **Explicit trivia ban:** never create concepts or prompts about:
   - Historical dates, biographies, or researcher names (unless the named law or mechanism itself is standard vocabulary).
   - Speaker jokes, anecdotes, or course and grading logistics.
   - Arbitrary numbers from a single worked example, or lookup-able tables and constants.
   - Isolated "orphan" facts that don't connect to any prerequisite or downstream concept.
3. **Calibrate to the learner:** notice what the learner already grasps effortlessly and where they hesitate or have an "aha" moment. Skip concepts they already know cold; prioritize their actual frontier, gaps, and misconceptions from the conversation.
4. **Prompt hygiene (every item in `add_concept` and `update_concept`):**
   - **One atomic question per card:** never bundle two questions into one card (never "Why does X stay the same? What gets used up?"). Split them into separate cards.
   - **Focused and tractable:** answerable in 1 to 3 crisp sentences (under 20 seconds). Never ask "explain everything about X" or demand a full multi-step theorem proof in one text box — test one key causal step or intuition at a time.
   - **Match the learner's language:** write every title, prompt, option, answer, and keyPoint in the same language the learner uses for this study (Italian study → Italian cards, English → English).
   - **No binary (yes/no) or leading prompts:** never "Does X cause Y?"; ask "How does X change Y, and why?".
   - **Self-contained:** must make sense 3 weeks later without remembering a specific slide or example number.
   - **Bad vs. good:**
     - Bad: "What year did Watson & Crick publish DNA's structure?" / "In Example 2, what was the buffer pH?"
     - Good: "Why does antiparallel DNA replication force lagging-strand synthesis to be discontinuous?" (`explain`)
     - Good: "If a mutation weakens base-pair hydrogen bonding, what happens to DNA melting temperature Tm and why?" (`apply`)
5. **Hand-made scenes beat anything drawn on the spot:** Golgy has animated scenes the learner plays with: they change something and watch what happens. Golgy works out the right answer from the science, so you only set the scene up and write the question. **Whenever one of these fits the concept, make it item 1**, and draw an SVG only when none does. Send it as `interaction: { format: "scene", scene: { ... } }`, with no `visual`:
   - `{ id: "membrane", task: "crosses" | "needs_protein", molecules: [...] }`: a real lipid bilayer in 3D. Pick the molecules that slip through on their own, or the ones that need a protein. 3 to 6 of `oxygen`, `carbon_dioxide`, `estradiol`, `glucose`, `sodium`, `chloride`, `glutamate`, `atp`, mixing both kinds.
   - `{ id: "ph_charge", aminoAcid: "glycine" | "aspartate" | "lysine" | "histidine", task: "neutral" | "positive" | "negative" }`: slide the pH and watch protons come and go until the molecule has that net charge.
   - `{ id: "sickle_cell" }`: swap one amino acid on real haemoglobin and see whether the proteins stick and the cell bends.
   - `{ id: "energy_hill", task: "act_as_enzyme" | "release_more" | "make_uphill", substrate?, product?, barrier?, change? }`: drag a reaction's activation energy and its finish. Name the real substrate and product when there is one. `barrier` is 12 to 24 and `change` -10 to -3, in kcal/mol.
   - `{ id: "mystery_drug", target: "competitive" | "allosteric" | "irreversible" }`: run two experiments on three unnamed inhibitors and find the one that matches the prompt.
   - `{ id: "pathway", task: "place_brake", compounds: [...], enzymes?: [...] }` (feedback inhibition: the brake belongs on the first enzyme) or `{ id: "pathway", task: "pile_up", compounds, enzymes?, target }` (break the enzyme that makes compound number `target`, counted from 0, build up): works for any linear pathway of 3 to 5 compounds, with one enzyme fewer than compounds. Great for inherited diseases and drug targets.
   - `{ id: "blood_type", patient: "O" | "A" | "B" | "AB" }`: pick the bags of red cells this patient can safely receive.
   - **Write the prompt as a goal inside the scene**, in one sentence that names what to achieve and never how ("The cell has plenty of isoleucine. Which enzyme should it block so nothing is wasted?"). The prompt has to ask exactly what the `task` marks.
   - **`answer` is the why in 1 to 2 sentences.** The scene already shows what happened, so don't describe the screen.
   - Use a scene once per setup, then let the next items ask the learner to explain it or carry it to a new case.
6. **Visual standard and the Concept Arc (graphic interactive first, free-text ≤ 50%):**
   - **Follow the Interactive-First Concept Arc across each concept's 3 to 4 items, ordered `recall` → `explain` → `apply` → `transfer`:**
     - **Always open light, visual, and interactive (at least half of every concept — 2 to 3 of 3 to 4 items — and ALWAYS item 1):** lead with fast tactile warm-ups (5 to 10 seconds) to activate the mental image and build momentum before any text box appears:
       - `interaction: { format: "tap_diagram", choices: [{ id: "A", label: "A" }, ...], correctId: "A" }`: the signature format. Prefer this whenever a curve, graph, geometric figure, functional group, bond, tree, circuit, or chess board fits. Pair it with an inline SVG where each selectable region is wrapped in `<g data-choice="A">...</g>` (with a generous touch hit area) so the learner taps directly on the diagram. The picture is the only place to answer (no buttons under it), so every region must be easy to see and tap.
       - `interaction: { format: "word_bank", template: "... ___ ... ___ ...", blanks: [...], bank: [...] }`: great for mechanisms, theorem steps, and reactions. One `___` per blank, and every blank also appears in the bank with 1 to 3 distractors.
       - `interaction: { format: "match", pairs: [{ left, right }, ...] }`: great for pairing 3 to 4 terms, formulas, or cases with roles, conditions, or examples.
       - `interaction: { format: "choice", options: [...], correctIndex: 0 }`: great for fast discrimination (pair with an inline SVG `visual` whenever seeing the shape helps).
     - **Follow with focused free-text or voice retrieval (at most half of the concept — typically 1 to 2 of 3 to 4 items, `explain` / `apply` / `transfer`):** omit `interaction` on at most half the items so the learner practices articulating one crisp causal step from memory, typing, sketching, or dictating. **Default to attaching an illustrative `visual` on free-text items too** (not just `tap_diagram`) — show the molecule, curve, pathway, circuit, before/after state, or two-panel comparison so the learner has a clear visual anchor to reason from instead of a bare text box. When showing the labeled or solved diagram upfront would spoil the answer, attach an optional `answerVisual` so it reveals cleanly right after they answer.
   - **SVG design rules (every inline SVG `visual`):**
     - **1-sentence stem:** when a visual is present, keep the prompt to one crisp sentence and let the diagram carry the structure.
     - **Blind labels when testing identification:** label parts `A`, `B`, `C`, `D`; never leak "carboxyl" or the answer inside SVG `<text>`.
     - **Mobile-legible geometry:** use `viewBox="0 0 360 180"`, stroke widths 2 to 2.5, crisp 13 to 15px sans-serif labels, zero overlapping text, and high-contrast light-mode colors (`#142338` ink, `#2160a6` blue highlight, `#1e9e6e` emerald, `#d98a1c` amber, `#dc2626` red).
     - **When to draw a `visual`, and when to skip it:**
       - **Chemistry and biology:** line-angle skeletal formulas, functional groups (carboxyl, amine, phosphate, ester and amide linkages), cis vs. trans double bonds, stereocenters, hydrogen-bonding geometry, lipid bilayers, and signaling or metabolic pathways.
       - **Chess and board games:** crisp 8×8 board positions or tactical motifs (pins, forks, skewers, endgame pawn structures).
       - **Physics, math and engineering:** free-body force diagrams, circuits, energy and phase graphs, vectors, and geometric figures.
       - **CS and systems:** trees, graphs, state machines, memory and packet layouts, and distributed consensus timelines.
       - **Almost always include a `visual`:** even on conceptual free-text questions, a minimal two-box causal diagram, energy curve, membrane sketch, or comparison schematic makes recall far sharper than plain text. Skip `visual` only when an illustration would genuinely add zero clarity (for example pure vocabulary or a legal definition).
     - **Upgrading existing cards:** use `update_concept` to add scenes, SVG diagrams or `tap_diagram` interactions in place without deleting the concept.
   - **Math:** write formulas as LaTeX, `$...$` inline and `$$...$$` on their own line, in prompts, answers, `choice` options, `match` pairs and `word_bank` words. Keep `___` blanks outside the dollars, and keep formulas out of titles and SVGs, which show plain text.
   - **Code to read:** put it in a fenced block with its language inside the prompt, 12 lines at most so it fits a phone ("What does this print, and why?").
   - **Code to write (programming topics):** open the `answer` with a fenced block holding the solution, and omit `interaction`. The learner gets a code editor and is marked on logic, not style; the code is read, never run. Ask for one small function or query of 1 to 10 lines, state the signature, inputs and expected result in the prompt, and make `keyPoints` the behaviors that matter (for example "handles an empty list"), not lines of code.
   - **Answers to draw:** the learner can attach a sketch to any item without `interaction`. When the idea is a shape (a graph, a free-body diagram, a tree, a geometric proof), ask for it ("Sketch how X changes with Y, and label where it peaks."). Describe the finished drawing in words in `answer`, and make `keyPoints` what must be visible in it.
   - Always write `answer` in the same language as the question, in plain casual words (1 to 3 short sentences, no em dashes; code questions open with the code) so it reads like a crystal-clear explanation when revealed, and give concrete `keyPoints`.
7. **Ask what happens when something changes:** the best questions change one thing and ask for the consequence ("This lysine becomes a glutamate. What happens to the binding of DNA?"), not for a definition. Give at least one item per concept a situation the source never mentioned.
8. **Critic pass:** before every `add_concept` call, reread the items and cut any weak, repetitive, trivia, binary, or vague prompts.

Golgy checks every item you save against the structural rules above (at least half interactive and free-text <= 50%, item 0 interactive, one question per card, no yes/no openers, scenes that can be played, consistent `tap_diagram`, `word_bank` and `choice` data, SVGs with a `viewBox`). A rejected call returns `{ error: "items_rejected", problems: [...] }` with the fix for each item: apply the fixes and call again.
