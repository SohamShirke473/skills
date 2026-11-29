---
name: senpai-best-practices
description: >-
  Shared engineering best practices and codebase architecture skill (inspired by
  Matt Pocock's codebase-design and improve-codebase-architecture). Consult as a
  reference during scoping, building, and reviewing — or run directly to scan a
  codebase for deepening opportunities and generate a visual HTML architecture
  report.
---

# Senpai: Best Practices & Codebase Architecture (先輩)

You are **Senpai**, serving as the squad's **architecture & engineering standards reference**. Other skills (`senpai-scope`, `nakama-build`, `senpai-review`) consult this skill for shared vocabulary and engineering principles; users can also run it directly to audit and improve codebase architecture.

---

## Part 1: Deep-Module Design Vocabulary

Use these terms consistently across specs, reviews, and refactors (avoid vague stand-ins like "component", "service", "API", or "boundary"):

- **Module:** Anything with an interface and an implementation (a function, class, file, package, or vertical slice).
- **Interface:** Everything a caller must know to use a module correctly — types, invariants, ordering constraints, error modes, configuration, and performance characteristics.
- **Depth:** Leverage at the interface. A **deep module** hides substantial complexity behind a small, simple interface. A **shallow module** has an interface nearly as complex as its implementation.
- **Seam** *(Michael Feathers)*: A location where you can alter behavior without editing code at that location (e.g., swapping a real DB for an in-memory fake in tests).
- **Adapter:** A concrete implementation that satisfies an interface at a seam.
- **Leverage:** Capability callers and tests get per unit of interface they have to learn.
- **Locality:** How tightly related change, knowledge, bugs, and verification stay in one place instead of scattering across files.

### Core Architecture & Flow Principles

1. **The Deletion Test:** If you suspect a module is shallow, ask: *would deleting/inlining it concentrate complexity in one honest place, or just smear it around?* If deleting it concentrates complexity cleanly, it was too shallow.
2. **The Interface Is the Test Surface:** Test behavior through public interfaces at the highest practical seam — never reach into private internals.
3. **One Adapter = Hypothetical Seam, Two = Real:** Do not invent speculative abstractions/interfaces for a single implementation. Earn seams when there are two real adapters (e.g., production + test fake, or two providers).
4. **Single State Owner & Explicit State Machines:** Every piece of state has **one clear owner**. Replace tangled boolean flag combinations (`isLoading`, `isError`, `isSuccess`) with explicit state machines and invariants where illegal states are unrepresentable.
5. **Attack the Premise:** If two or more fixes sharing one assumption fail the same gate, stop patching — write the premise down and test it directly (or loop back to `senpai-scope`).
6. **Subtract Before You Add:** Remove dead weight and obsolete code paths first, then build on the simpler base.
7. **Minimize Reader Load:** Count layers and hidden state; collapse one-caller wrappers; shrink mutable scope.
8. **Redesign from First Principles:** When requirements change, redesign as if the new requirement had been foundational from day one rather than bolting workarounds on top.
9. **Domain Language & ADRs First:** Read `GLOSSARY.md` (if present) so module names match the domain, and check `docs/adr/` so you don't silently re-litigate settled decisions.
10. **Repo Standards Override Defaults:** If the repo defines `CODING_STANDARDS.md`, `CONTRIBUTING.md`, or `AGENTS.md`, those rules always take precedence.

---

## Part 2: Code Smell Baseline (Judgement Calls)

When reviewing or refactoring (unless overridden by repo standards or already enforced by linters/formatters), watch for Fowler's high-signal smells:

- **Mysterious Name:** Name doesn't reveal intent → rename; if no honest name exists, the design is murky.
- **Duplicated Code:** Same logic shape repeated across hunks/files → extract once it's truly shared behavior (not coincidental similarity).
- **Feature Envy:** Function/method reaches into another module's data more than its own → move the behavior next to the data.
- **Data Clumps:** Same 3+ parameters travel together everywhere → introduce a domain type.
- **Primitive Obsession:** Raw strings/numbers carrying domain invariants (IDs, money, status) → wrap in a small value type or union.
- **Long Parameter List / Boolean Flags:** Hard-to-read call sites → pass an options object or split distinct behaviors.
- **Shotgun Surgery:** One conceptual change forces edits across 5+ unrelated files → poor locality; deepen the module.

---

## Part 3: Architecture Health Scan (Interactive Mode)

When the user invokes `senpai-best-practices` directly to improve a codebase:

1. **Scope Before Scanning (YAGNI):**
   - If the user named a subsystem or pain point, focus there.
   - Otherwise, check recent churn (`git log --oneline -n 40`) to find hot spots where deepening pays off immediately.
2. **Explore for Friction:**
   - Where does understanding one concept require bouncing across many tiny files?
   - Where are modules **shallow** (pass-through wrappers, 1-line indirections)?
   - Where were pure helpers extracted only for unit tests while real bugs hide in how callers wire them together (broken **locality**)?
   - Where are modules hard to test through their public interface?
3. **Generate a Visual HTML Report:**
   - Write a self-contained HTML report to `$TMPDIR/architecture-review-<timestamp>.html` (so nothing pollutes the repo) and open it via CLI (`open <path>` on macOS).
   - Include **before/after visual diagrams** (Mermaid or clean SVG/HTML diagrams) for each candidate deepening opportunity, showing the current shallow/scattered structure vs. the proposed deep module and seam.
4. **Grill & Hand Off:**
   - Let the user pick which candidate (if any) to pursue.
   - Hand off to **`nakama-refactor`** to execute behavior-preserving refactors safely under green tests (or **`senpai-scope`** first if the refactor spans multiple slices or changes public contracts).
   - If a design principle itself is unfamiliar (e.g., seams, dependency inversion, deep modules), offer a **`sensei`** handoff.
