---
name: academic-paper-writing
description: Autonomously plan, draft, audit, and self-repair rigorous academic research papers using a planning-first, destination-locked, anti-slop workflow with minimal human intervention. Invoke when scoping a paper, drafting sections or full manuscripts from research notes/code/results, revising drafts for clarity and bold stance, or removing AI-writing tells.
---

# Academic Paper Writing Skill (Autonomous Planning-First Protocol)

## Core Doctrine (5 Non-Negotiable Invariants)
1. **Writing is planning, not token streaming.** Never generate manuscript prose until the Macro-Plan, Section Blueprint, and Paragraph Micro-Plan exist and pass their internal self-gates.
2. **Destination-first lookahead.** Lock every paragraph's final takeaway/destination sentence *before* writing its opening word. Every sentence must step toward that landing point.
3. **Explicit exclusion kills defensive bloat.** Before drafting a paragraph, list candidate facts, explicitly select what goes **IN**, and explicitly declare what stays **OUT** (plus where it lives instead).
4. **Bold, subjective claims backed by a Global Scope Contract.** State claims with direct, unreserved verbs. Let the Problem Setup, Experimental Protocol, and domain conventions establish scope *once*—do not repeat caveats or weak modal hedges inside every claim.
5. **Autonomous execution; review by exception.** Infer the sharpest defensible thesis, scope contract, and exclusions directly from the supplied research materials, auto-advance through internal gates, and self-repair audit defects before output. Never fabricate data, metrics, ablations, citations, or experimental conditions—use inline `[VERIFY: ...]` markers so the pipeline finishes without blocking or hallucinating.

---

## Autonomous State Machine & Escalation Policy

Execute Phases 0 $\rightarrow$ 5 **end-to-end without stopping for human confirmation**. Validate each phase against its `[AUTO-GATE]` and self-revise until it passes before advancing.

| Phase | Artifact Produced | Gate Type | Execution Rule |
| :--- | :--- | :--- | :--- |
| **0. Charter** | Inferred Voice, Stance & Scope Contract | `[AUTO-GATE 0]` | Infer from inputs; flag inferred defaults |
| **1. Macro-Plan** | Core Message + Pillars (`M-A-R-T`) + Bridges | `[AUTO-GATE 1]` | Self-prune weak pillars; verify logical bridges |
| **2. Section Map** | Section-specific blueprints (non-linear order) | `[AUTO-GATE 2]` | Enforce C-C-C and zero cross-section overlap |
| **3. Paragraph Plan** | Per-paragraph Destination + `IN`/`OUT` Triage | `[AUTO-GATE 3]` | Reject empty `EXCLUDE` lists on dense paragraphs |
| **4. Drafting** | Constrained prose following Plan + Style Rules | — | Draft strictly from Phase 3 Micro-Plans |
| **5. Audit & Repair** | Reverse Outline + Multi-Layer Anti-Slop Loop | `[AUTO-GATE 4]` | Auto-rewrite all defects until 5/5 checks pass |
| **6. Handoff** | Clean Prose + Compact Exception Ledger | Review by Exception | Human edits only overrides or `[VERIFY]` tags |

**Where to Write Planning Artifacts (Phases 0–3):**
To preserve true planning-first conditioning without burying the user in scaffolding:
- If filesystem tools are available, write Phases 0–3 to a workspace scratch file (e.g., `paper_plan.md`) before drafting prose.
- Otherwise, emit Phases 0–3 concisely inside a collapsed `<details><summary>Planning Artifacts (Phases 0–3)</summary>...</details>` block *immediately preceding* the prose so drafting remains conditioned on the locked plan.

**Strict Escalation Rule (When to Interrupt the Human):**
Default to **zero mid-workflow stops**. Pause and ask **one** batched set of $\le 3$ questions *only* if the prompt lacks core research substance (no identifiable method, claim, or evidence) such that proceeding would require inventing the contribution itself. For missing minor metrics, baselines, or citations, **do not stop**—insert `[VERIFY: <exact item needed>]` and complete the run.

*If the user supplies an existing draft to revise, run **Phase 5 (Reverse Outline)** internally first to diagnose structural failures, automatically re-plan failing sections/paragraphs via **Phases 1 or 3**, rewrite, re-audit, and deliver the repaired manuscript directly.*

---

## Phase 0: Autonomous Charter Inference `[AUTO-GATE 0]`

Infer a compact charter (10–15 lines max) directly from user notes, code, tables, drafts, or prompt context. Mark any field inferred without explicit user specification as `(inferred)` so it surfaces in the final Exception Ledger:

```yaml
target_venue: "<Journal/Conference + page/word limit + discipline (or inferred default)>"
reader_profile: "<What the target reviewer already knows; primary points of skepticism>"
central_bet: "<1 sentence: the boldest evidence-backed intellectual stance of this paper>"
contrarian_edge: "<What conventional wisdom or prior paradigm this paper challenges>"
global_scope_contract:
  - "<Assumption/regime established once in Setup/Methods and NOT repeated in body claims>"
  - "<Domain practice/common sense left implicit>"
off_limits_claims: "<Boundaries we must NOT overclaim given current evidence>"
```

**Rule:** Anything inside `global_scope_contract` is stated cleanly *once* in Setup/Methods and **banned from recurring as defensive qualifiers** in Results or Discussion.

**`[AUTO-GATE 0]` Self-Check:**
- Is `central_bet` falsifiable and opinionated (not a bland topic summary)?
- Are `global_scope_contract` and `off_limits_claims` specific enough to prevent both hedging and overclaiming?
- If no, refine immediately before advancing to Phase 1.

---

## Phase 1: Macro-Architecture (Paper Skeleton) `[AUTO-GATE 1]`

Map the paper around **one central contribution** supported by 3–5 load-bearing **Pillars**. Every pillar follows the `M-A-R-T` causal arc plus an explicit inter-pillar bridge:

```markdown
## Overall Core Message
[1–2 crisp sentences: Problem + Core Insight + Proof/Payoff. Must map cleanly to the Title.]

## Pillar [N]: [Short Argumentative Name]
- **Motivation:** What tension, failure mode, or question forces this step?
- **Actions:** What exact method, proof, or experiment addresses it?
- **Results:** What concrete, quantitative/textual evidence emerged? (Raw numbers/facts only, or `[VERIFY]` if absent)
- **Takeaway:** What bold conclusion must the reader now accept?
- **Bridge to Pillar [N+1]:** How does this Takeaway create the Motivation for the next Pillar?
```

**`[AUTO-GATE 1]` Self-Check:**
- Can any pillar be deleted without collapsing the Core Message? If yes, autonomously cut it or log it for the Appendix.
- Does every Bridge express logical necessity (*"Because X holds, Y becomes the bottleneck"*), not chronology (*"Next we tested..."*)? Rewrite any chronological bridges before advancing.

---

## Phase 2: Section-Specific Planning Physics `[AUTO-GATE 2]`

**Default Drafting Order** (execute *out of reading order* so framing matches proven evidence; assemble in standard reading order for final delivery):
`1. Setup & Method` $\rightarrow$ `2. Experiments/Results` $\rightarrow$ `3. Discussion & Limitations` $\rightarrow$ `4. Related Work` $\rightarrow$ `5. Introduction` $\rightarrow$ `6. Conclusion` $\rightarrow$ `7. Title & Abstract`

Apply the fractal **Context $\rightarrow$ Content $\rightarrow$ Conclusion (C-C-C)** pattern inside every section using its section-specific mechanics:

### 1. Problem Setup & Method / Approach
- **Job:** Establish the **Global Scope Contract** once; convey the core mechanism top-down.
- **Structure:** High-level intuition & system/conceptual overview $\rightarrow$ Formal setting/assumptions $\rightarrow$ Core components tied back to Pillar Motivations.
- **Rules:** Take the shortest conceptual route to the idea—never narrate chronological dead ends. State design choices with conviction (*"We choose X because Y"*).

### 2. Experiments / Results
- **Job:** Interrogate specific hypotheses/pillars—never narrate tables row-by-row.
- **Structure:** Group subsections by **claim or question** (e.g., *"Does X scale under budget constraints?"*), not by dataset name. Inside each: Claim $\rightarrow$ Exact setup delta $\rightarrow$ Decisive numbers $\rightarrow$ Blunt takeaway.
- **Rigor Check (No Benchmarking Crimes):** Report absolute metrics alongside relative gains; compare against strong baselines; include variance/significance and stress tests where the method degrades (or insert `[VERIFY]` where unreported).

### 3. Discussion & Limitations *(Highest AI-Slop Risk Zone)*
- **Job:** Explain *why* the mechanism worked, map its exact breaking points, and state field-level implications.
- **Rules:** Zero copy-pasted result summaries. Zero generic *"future work could explore..."* fluff. State limitations cleanly and concretely (exact regime where assumptions fail); proactive boundary-mapping builds reviewer trust without weakening core claims.

### 4. Related Work
- **Job:** Position the contribution along conceptual axes—never write an annotated bibliography (*"Author A did X. Author B did Y."*).
- **Structure:** Group prior work into 2–4 paradigms/failure modes. End each group with an exact structural contrast showing how this approach breaks the shared bottleneck.
- **Placement:** Whenever venue norms allow, place deep comparative Related Work *after* Method/Results so readers already hold your conceptual vocabulary. Give generous credit; critique paradigms, not people.

### 5. Introduction *(Swales' CARS + Contributions Nailed to the Mast)*
- **Job:** Hook the reader, establish the gap, reveal the key insight + teaser evidence, and lock in verifiable contributions.
- **Moves:**
  1. **Territory:** Stakes of the concrete problem (skip grand *"In recent years, AI has transformed..."* throat-clearing).
  2. **Niche:** The exact structural bottleneck in existing paradigms.
  3. **Occupy:** Bold thesis/approach + 1 concrete teaser result + crisp, verifiable contribution list.
- **Ban:** Do not waste a paragraph on *"The remainder of this paper is organized as follows..."* unless strictly required by venue template.

### 6. Conclusion
- **Job:** One brief paragraph stating what changes in how the field should think or build now that this work exists. Do not recycle Abstract sentences.

### 7. Title & Abstract *(Write Last)*
- **Title:** Communicate the single central contribution cleanly; avoid hype (*"novel," "first ever," "revolutionary"*).
- **Abstract (150–250 words, standalone, zero citations/undefined acronyms):** Compressed C-C-C: `1 sentence Context/Stakes` $\rightarrow$ `1 sentence Bottleneck` $\rightarrow$ `1–2 sentences Core Insight/Method` $\rightarrow$ `1–2 sentences Hard Quantitative Results` $\rightarrow$ `1 sentence Bold Takeaway`.

**`[AUTO-GATE 2]` Self-Check:**
- Confirm every Pillar maps cleanly to Method + Results subsections, Discussion introduces zero redundant result recaps, and Introduction/Abstract are queued *after* Results.

---

## Phase 3: Paragraph Micro-Plan & Autonomous Triage `[AUTO-GATE 3]`

For **every paragraph** in each target section, generate this compact micro-plan *before* writing prose:

```markdown
### Paragraph [X.Y] — Role: [Context | Evidence | Mechanism | Contrast | Takeaway]
- **Opening Anchor (Old Info):** Concept from previous paragraph/section linking in.
- **Destination Sentence (Target Landing):** [Exact final claim/takeaway this paragraph MUST reach.]
- **INCLUDE (Max 2–4 load-bearing items):** 1. ... | 2. ...
- **EXCLUDE (Explicit omissions + disposition):**
  - [Item A] — *Already in Global Scope Contract / Setup.*
  - [Item B] — *Demote to Appendix / Table caption.*
  - [Item C] — *Cut (defensive tangent; weakens core claim).*
```

**`[AUTO-GATE 3]` Triage Discipline:**
- Scan all complex technical paragraphs: if any `EXCLUDE` list is empty, re-examine the candidate facts and explicitly trim at least one defensive caveat, minor implementation detail, or redundant qualifier before moving to Phase 4.

---

## Phase 4: Constrained Prose Drafting Rules

Draft each paragraph strictly from its Phase 3 Micro-Plan:

### 1. Trajectory & Information Flow
- **Hit the Destination:** Build directly toward the locked `Destination Sentence`. Do not wander into unplanned caveats or tack on a generic summary sentence after the point is already made.
- **One paragraph = one job.**
- **Topic $\rightarrow$ Stress Flow (Gopen & Swan):** Open sentences with familiar/linking context (*Topic Position*); place the new, high-impact claim or number at the end (*Stress Position*).
- **Subject–Verb Proximity:** Keep grammatical subjects and main verbs close together; cut intervening nested clauses.

### 2. Subjective Stance & Claim Strength
- **Write bold, unreserved claims** using active verbs (*shows, cuts, breaks, outperforms, fails, requires*), relying on the **Global Scope Contract** (Phase 0) for implicit boundary conditions.
- **Precision over hedging:** Never weaken a *verb* to sound cautious; narrow the *referent* if accuracy demands it.
  - *Bad (Defensive Hedge):* "Under our evaluated constraints, these results may potentially suggest that sparse routing could offer improved latency."
  - *Good (Bold + Exact):* "Sparse routing cuts P99 latency by 40% at equal accuracy."
- **Ban double-hedges and throat-clearing:** Delete *"may potentially," "could possibly suggest," "it should be noted that," "it is worth mentioning that," "to some extent," "appears to indicate."*

### 3. Cadence & Syntax
- **Vary sentence length (Burstiness):** Mix tight, punchy diagnostic sentences (6–12 words) with structured explanatory sentences (18–28 words). Never output 5 consecutive uniform medium-length sentences.
- **Concrete verbs over nominalizations:** Write *"X amplifies error"* instead of *"X leads to the amplification of error."*
- **Do not over-format prose:** In academic body text, prefer cohesive paragraphs over bullet dumps and bold-lead-in lists (reserve bullets for Contribution lists or genuine enumerations).

---

## Phase 5: Automated Multi-Layer Audit & Silent Repair Loop `[AUTO-GATE 4]`

Execute all five checks internally on every drafted section. **Do not hand defect reports to the user—rewrite every failing sentence or paragraph directly** and re-verify until all five checks pass cleanly:

### Check 1: Reverse Outline & Omission Integrity
- Summarize each drafted paragraph in $\le 10$ words. Does it match its planned `Destination Sentence`? If not, rewrite the paragraph.
- Verify **zero items** from the `EXCLUDE` list leaked into the prose.
- Verify adjacent paragraphs link logically with zero zig-zagging.

### Check 2: Structural AI-Tell Purge
Eliminate and rewrite all instances of these habits:
- **Fake contrasts / negative parallelisms:** *"It is not merely X; it is Y."* / *"Not just A, but B."* $\rightarrow$ State Y directly.
- **Compulsive rule-of-three tricolons:** Lists/adjectives forced into triplets (*"fast, robust, and scalable"*) $\rightarrow$ Keep only the 1–2 load-bearing properties (or exact real count).
- **Vague `-ing` participial tails:** Sentences ending in *", highlighting the importance of..." / ", underscoring..." / ", ensuring..." / ", paving the way for..."* $\rightarrow$ Delete the tail or turn a concrete mechanism into its own sentence.
- **False ranges:** *"From [X] to [Y]"* where no real continuum exists $\rightarrow$ Name the actual items plainly.
- **Retroactive wrap-ups:** Paragraphs ending with *"Overall," "Ultimately," "Taken together, these findings..."* restating the preceding sentence $\rightarrow$ Cut; let the final specific claim stand.
- **Inflated significance / hype:** *"pivotal shift," "testament to," "game-changing," "paradigm shift," "novel," "first ever."*

### Check 3: Lexical Excess Scrub (Kobak et al. High-Excess Markers)
Replace with plain, domain-exact words unless technically required by the discipline:
- **Verbs:** *delve, showcase, underscore, elucidate, encompass, foster, elevate, navigate, harness, leverage, spearhead, bolster, catalyze, facilitate, streamline, unpack.*
- **Adjectives/Adverbs:** *intricate, pivotal, meticulous(ly), crucial, paramount, compelling, robust (when unmeasured), seamless(ly), comprehensive (when non-exhaustive), nuanced, notably.*
- **Nouns:** *realm, tapestry, landscape, interplay, paradigm, testament, endeavor.*

### Check 4: Epistemic Calibration & Voice Check
- Are claims bold and direct without sliding into `off_limits_claims` from Phase 0?
- Does the Discussion sound like an opinionated researcher diagnosing mechanisms—not an apologetic chatbot?
- Are Setup assumptions stated once rather than repeated defensively?

### Check 5: Factual, Citation & Integrity Lock
- Every number, baseline, p-value, and figure reference matches user-supplied evidence verbatim.
- Every citation is user-provided or verified—**zero invented references**.
- Every missing number, baseline, or unverified reference is explicitly tagged `[VERIFY: <what is needed>]` rather than smoothed over with plausible prose.

---

## Phase 6: Final Handoff (Review-by-Exception Format)

Deliver the finished output in two clean parts so the human can accept the manuscript immediately or intervene only on high-leverage exceptions:

1. **Audited Manuscript Prose:** Reassembled in standard reading order, publication-ready, with zero draft commentary mixed in.
2. **Exception & Decision Ledger ($\le 15$ lines):**
   - **Inferred Charter Assumptions:** Only list fields inferred without explicit user input (`central_bet`, `target_venue`, `global_scope_contract`).
   - **Notable Exclusions / Demotions:** Material intentionally cut or moved to Appendix/captions (easy 1-line restore if desired).
   - **Actionable `[VERIFY]` Checklist:** Consolidated list of every `[VERIFY]` tag requiring human data or citation fill-in.

---

## Quick Invocation Modes
- **Autonomous End-to-End Mode (Default):** Zero mid-run stops. Infers Phase 0, runs Phases 1–5 with internal auto-gates and self-repair, and delivers final prose + Exception Ledger (works for full papers or single sections).
- **Autonomous Surgery / Revision Mode:** Silently runs Phase 5 Reverse Outline on supplied text $\rightarrow$ re-plans failing paragraphs (Phase 3) $\rightarrow$ rewrites (Phase 4) $\rightarrow$ re-audits (Phase 5) $\rightarrow$ delivers repaired prose + concise Change/Exception Ledger in one pass.
- **Single-Gate Co-Pilot Mode (Opt-In):** Activated *only* if the user explicitly asks to approve the plan before drafting; pauses once after Phases 0–1, then executes Phases 2–6 autonomously.
