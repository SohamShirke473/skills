# HTML & Canvas Lesson Guide

Every Depth Mode lesson (and optional Fast Mode visual) is a **short, beautiful, self-contained HTML file** saved to `lessons/0001-<dash-case-name>.html`.

## Design & Aesthetics (Think Tufte)

- **Clean, readable typography:** Generous line-height (`1.6`), constrained prose measure (`65ch`), warm paper-like background (`#fcfbf7` or clean dark mode toggle), high-contrast ink (`#1c1917`), subtle accent color.
- **Shared assets first:** Create `assets/base.css` on the first lesson and link it (`../assets/base.css`). Extract reusable `<canvas>` helpers (e.g., `assets/canvas-kit.js`) and quiz widgets (`assets/quiz.js`) so the workspace grows into a cohesive course rather than one-off pages.
- **Short & scannable:** Respect working memory. One lesson = one tightly-scoped concept + one tangible interactive win (~5–10 minutes to complete).

## Interactive `<canvas>` Visuals & Sandboxes

Whenever a concept involves **state, flow, memory, geometry, timing, graphs, or algorithms**, include an interactive HTML5 `<canvas>` widget where the learner can:
- **Step through** execution (Play / Pause / Step / Reset)
- **Manipulate inputs** (sliders, toggles, click-to-insert/mutate) and watch the mechanism respond in real time
- **Inspect invariants** rendered directly on the canvas (pointers, stack frames, packets, queues, coordinates)

Keep canvas rendering crisp on Retina/HiDPI displays by scaling by `window.devicePixelRatio`.

## Required Lesson Sections

1. **Header & Navigation:** Lesson number, title, mission tie-in, and anchor links to previous/next lessons and `../reference/` docs.
2. **First-Principles Core:** Clear explanation starting from the fundamental constraint/primitive, with inline citations linking to primary sources from `RESOURCES.md`.
3. **Interactive Canvas / Sandbox:** Hands-on visual exploration with 1–2 guided micro-experiments ("Try setting X to Y — notice what happens to Z").
4. **Retrieval Practice (Immediate Feedback):**
   - 2–4 interactive quiz or prediction prompts that test *understanding*, not trivia.
   - **Quiz fairness rules:** Make every answer choice roughly the **same word and character length**, and **vary the position** of the correct answer across questions so formatting never gives away the answer.
   - Give immediate, specific feedback explaining *why* each option is right or wrong.
5. **Further Reading & Follow-Up:**
   - 1 recommended primary source to read or watch.
   - A closing note reminding the learner to ask **Sensei** follow-up questions on anything that still feels fuzzy.
