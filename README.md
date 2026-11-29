# Squad Skills — Build & Learn SDLC Flow

A focused, 9-skill coding and learning pack designed for **developers building with AI who want to actually level up** — moving from *"just generate this app"* to **scoping clear requirements, understanding system design & state flows, building in small tested slices, reviewing critically, and learning from first principles**.

Inspired by [mattpocock/skills](https://github.com/mattpocock/skills) and [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack).

## The Squad (9 Core Skills)

- **Taichou (隊長)** — Squad Captain & router (`taichou`)
- **Senpai (先輩)** — Senior Engineer & Mentor (`senpai-brainstorm`, `senpai-scope`, `senpai-helpme`, `senpai-review`, `senpai-best-practices`)
- **Sensei (先生)** — First-Principles Teacher (`sensei` — Fast Mode, Depth Mode with HTML/Canvas lessons, and Check Mode)
- **Nakama (仲間)** — Coworker & Builder (`nakama-build`, `nakama-ship`)

## The SDLC & Learning Loop

```mermaid
flowchart LR
    T[taichou<br/>Router] -.-> Scope
    Scope["1. Scope<br/>senpai-brainstorm / senpai-scope"] --> Plan["2. Plan<br/>senpai-scope"]
    Plan --> Build["3. Build<br/>nakama-build"]
    Build --> Review["4. Review<br/>senpai-review"]
    Review -- Pass --> Ship["5. Ship<br/>nakama-ship"]
    Review -- "Review fails" --> Plan
    Review -- "Requirements change" --> Scope
    Build -. "Stuck" .-> Help["senpai-helpme"]
    Help -.-> Build
    Help -. "Concept gap" .-> Sensei["sensei<br/>Fast / Depth / Check"]
    Scope -. "Concept gap" .-> Sensei
    Review -. "Learning opportunity" .-> Sensei
    Sensei -. "Back to flow" .-> Build
```

## Skills Roster

### Taichou (隊長) — Router
| Skill | Purpose |
| :--- | :--- |
| [`taichou`](./skills/taichou/SKILL.md) | Front-door router: frames your goal & done-check, matches a playbook, and tells you which squad skill to run next. |

### Senpai (先輩) — Senior Engineer & Mentor
| Skill | SDLC Phase | Purpose |
| :--- | :--- | :--- |
| [`senpai-brainstorm`](./skills/senpai-brainstorm/SKILL.md) | Pre-Scope | Grills rough ideas in design-tree rounds so you clarify requirements, trade-offs, and non-goals before coding. |
| [`senpai-scope`](./skills/senpai-scope/SKILL.md) | Scope & Plan | Turns agreed ideas into seam-first specs with **User Stories**, **State Machine & Invariants**, and vertical-slice plans. Handles **Re-Plan** and **Re-Scope**. |
| [`senpai-helpme`](./skills/senpai-helpme/SKILL.md) | Build (Unblock) | Socratic debugging with graduated hints when you're stuck — helps you find root causes instead of blindly copy-pasting fixes. |
| [`senpai-review`](./skills/senpai-review/SKILL.md) | Review | Two-axis review (Spec Alignment vs. Standards & Smells) with an explicit verdict: **Pass → Ship**, **Minor Fixes → Build**, **Fail → Re-Plan**, or **Drift → Re-Scope**. |
| [`senpai-best-practices`](./skills/senpai-best-practices/SKILL.md) | System Design | Plain, shared system-design vocabulary (deep modules, seams, single state owner, code smells) + optional visual HTML architecture scan. |

### Sensei (先生) — First-Principles Teacher
| Skill | Modes | Purpose |
| :--- | :--- | :--- |
| [`sensei`](./skills/sensei/SKILL.md) | **Fast** / **Depth** / **Check** | Teaches concepts from first principles. **Fast Mode**: ~5-min mental model to unblock coding. **Depth Mode**: stateful workspace with Tufte-style interactive **HTML + `<canvas>` lessons**, cheat sheets, and learning records. **Check Mode**: spaced "in your own words" retention checks. |

### Nakama (仲間) — Coworker & Builder
| Skill | SDLC Phase | Purpose |
| :--- | :--- | :--- |
| [`nakama-build`](./skills/nakama-build/SKILL.md) | Build | Implements approved vertical slices cleanly using red-green-refactor TDD at pre-agreed seams with **Proof Over Claims** verification. |
| [`nakama-ship`](./skills/nakama-ship/SKILL.md) | Ship | Runs pre-ship checks, real end-to-end verification, clean commits/PR summaries, and a 30-second retro. |

## Installation (`npx skills`)

Install all 9 core skills into Antigravity, Claude Code, Cursor, or Codex:

```bash
npx skills add SohamShirke473/skills
```

Install a single skill:

```bash
npx skills add SohamShirke473/skills --skill sensei
```

List available skills without installing:

```bash
npx skills add SohamShirke473/skills --list
```

> **Manual install:** Copy or symlink `skills/*` into `.agents/skills/` (workspace) or `~/.gemini/config/skills/` (global).
> **Not sure where to start?** Run `taichou` and describe what you're trying to build or learn.
