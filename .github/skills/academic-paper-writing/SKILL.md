---
name: academic-paper-writing
description: Plan, draft, and audit rigorous academic research papers using a planning-first, destination-locked, anti-slop workflow. Invoke when scoping a paper, structuring sections or pillars, drafting manuscript prose from research notes/results, revising drafts for clarity and bold stance, or removing AI-writing tells.
---

# Academic Paper Writing Skill (Planning-First Protocol)

## Core Doctrine (5 Non-Negotiable Invariants)
1. **Writing is planning, not token streaming.** Never generate manuscript prose until the Macro-Plan, Section Blueprint, and Paragraph Micro-Plan exist and pass their gates.
2. **Destination-first lookahead.** Lock every paragraph's final takeaway/destination sentence *before* writing its opening word. Every sentence must step toward that landing point.
3. **Explicit exclusion kills defensive bloat.** Before drafting a paragraph, list candidate facts, explicitly select what goes **IN**, and explicitly declare what stays **OUT** (plus where it lives instead).
4. **Bold, subjective claims backed by a Global Scope Contract.** State claims with direct, unreserved verbs. Let the Problem Setup, Experimental Protocol, and domain conventions establish scope *once*—do not repeat caveats or weak modal hedges inside every claim.
5. **Human owns the intellectual bet; AI owns structural execution.** The human approves core claims, contrarian stances, and exclusions. Never fabricate data, metrics, ablations, citations, or experimental conditions.

---

## Workflow State Machine & Human Sign-Off Gates

Execute phases in order. **STOP at every `[HUMAN GATE]`** and wait for approval or edits before advancing.

| Phase | Artifact Produced | Primary Owner | Gate |
| :--- | :--- | :--- | :--- |
| **0. Charter** | Voice, Stance & Global Scope Contract | Human + AI | `[HUMAN GATE 1]` |
| **1. Macro-Plan** | Core Message + Pillars (`M-A-R-T`) + Bridges | Human + AI | `[HUMAN GATE 2]` |
| **2. Section Map** | Section-specific blueprints (non-linear order) | AI drafts, Human checks | `[HUMAN GATE 3]` |
| **3. Paragraph Plan** | Per-paragraph Destination + `IN`/`OUT` Triage | AI drafts, Human spots | Optional spot-check |
| **4. Drafting** | Constrained prose following Plan + Style Rules | AI executes | — |
| **5. Audit** | Reverse Outline + Multi-Layer Anti-Slop Pass | AI audits, Human finalizes | `[HUMAN GATE 4]` |

*If the user supplies an existing draft to revise, run **Phase 5 (Reverse Outline)** first to diagnose structural failures, then rebuild from **Phase 1 or Phase 3** before rewriting prose.*

---

## Phase 0: Voice, Stance & Global Scope Contract `[HUMAN GATE 1]`

Before outlining, capture a short charter (10–15 lines max):

```yaml
target_venue: "<Journal/Conference + page/word limit + discipline>"
reader_profile: "<What the reader already knows; what makes them skeptical>"
central_bet: "<1 sentence: the bold, opinionated intellectual stance of this paper>"
contrarian_edge: "<What conventional wisdom or prior paradigm this paper challenges>"
global_scope_contract:
  - "<Assumption/regime established once in Setup/Methods and NOT repeated in body claims>"
  - "<Domain practice/common sense left implicit>"
off_limits_claims: "<Boundaries we must NOT overclaim to protect peer-review rigor>"
```

**Rule:** Anything inside `global_scope_contract` is stated cleanly *once* in Setup/Methods and **banned from recurring as defensive qualifiers** in Results or Discussion.

---

## Phase 1: Macro-Architecture (Paper Skeleton) `[HUMAN GATE 2]`

Map the paper around **one central contribution** supported by 3–5 load-bearing **Pillars**. Every pillar follows the `M-A-R-T` causal arc plus an explicit inter-pillar bridge:

```markdown
## Overall Core Message
[1–2 crisp sentences: Problem + Core Insight + Proof/Payoff. Must map cleanly to the Title.]

## Pillar [N]: [Short Argumentative Name]
- **Motivation:** What tension, failure mode, or question forces this step?
- **Actions:** What exact method, proof, or experiment addresses it?
- **Results:** What concrete, quantitative/textual evidence emerged? (Raw numbers/facts only)
- **Takeaway:** What bold conclusion must the reader now accept?
- **Bridge to Pillar [N+1]:** How does this Takeaway create the Motivation for the next Pillar?
```

**Macro-Plan Audit before Gate 2:**
- Can any pillar be deleted without collapsing the Core Message? If yes, cut it or demote it to Appendix.
- Does each Bridge express logical necessity (*"Because X holds, Y becomes the bottleneck"*), not chronology (*"Next we tested..."*)?

---

## Phase 2: Section-Specific Planning Physics `[HUMAN GATE 3]`

**Default Drafting Order** (write *out of reading order* so framing matches proven evidence):
`1. Setup & Method` $\rightarrow$ `2. Experiments/Results` $\rightarrow$ `3. Discussion & Limitations` $\rightarrow$ `4. Related Work` $\rightarrow$ `5. Introduction` $\rightarrow$ `6. Conclusion` $\rightarrow$ `7. Title & Abstract`

Apply the fractal **Context $\rightarrow$ Content $\rightarrow$ Conclusion (C-C-C)** pattern inside every section using its section-specific mechanics:

### 1. Problem Setup & Method / Approach
- **Job:** Establish the **Global Scope Contract** once; convey the core mechanism top-down.
- **Structure:** High-level intuition & system/conceptual overview $\rightarrow$ Formal setting/assumptions $\rightarrow$ Core components tied back to Pillar Motivations.
- **Rules:** Take the shortest conceptual route to the idea—never narrate the chronological dead ends you tried. State design choices with conviction (*"We choose X because Y"*).

### 2. Experiments / Results
- **Job:** Interrogate specific hypotheses/pillars—never narrate tables row-by-row.
- **Structure:** Group subsections by **claim or question** (e.g., *"Does X scale under budget constraints?"*), not by dataset name. Inside each: Claim $\rightarrow$ Exact setup delta $\rightarrow$ Decisive numbers $\rightarrow$ Blunt takeaway.
- **Rigor Check (No Benchmarking Crimes):** Report absolute metrics alongside relative gains; compare against strong baselines; include variance/significance and stress tests where the method degrades.

### 3. Discussion & Limitations *(Highest AI-Slop Risk Zone)*
- **Job:** Explain *why* the mechanism worked, map its exact breaking points, and state field-level implications.
- **Rules:** Zero copy-pasted result summaries. Zero generic *"future work could explore..."* fluff. State limitations cleanly and concretely (exact regime where assumptions fail); proactive boundary-mapping builds reviewer trust without weakening core claims.

### 4. Related Work
- **Job:** Position your contribution along conceptual axes—never write an annotated bibliography (*"Author A did X. Author B did Y."*).
- **Structure:** Group prior work into 2–4 paradigms/failure modes. End each group with an exact structural contrast showing how your approach breaks the shared bottleneck.
- **Placement:** Whenever venue norms allow, place deep comparative Related Work *after* Method/Results so readers already hold your conceptual vocabulary. Give generous credit; critique paradigms, not people.

### 5. Introduction *(Swales' CARS + Contributions Nailed to the Mast)*
- **Job:** Hook the reader, establish the gap, reveal the key insight + teaser evidence, and lock in verifiable contributions.
- **Moves:**
  1. **Territory:** Stakes of the concrete problem (skip grand *"In recent years, AI has transformed..."* throat-clearing).
  2. **Niche:** The exact structural bottleneck in existing paradigms.
  3. **Occupy:** Your bold thesis/approach + 1 concrete teaser result + crisp, verifiable contribution list.
- **Ban:** Do not waste a paragraph on *"The remainder of this paper is organized as follows..."* unless strictly required by venue template.

### 6. Conclusion
- **Job:** One brief paragraph stating what changes in how the field should think or build now that this work exists. Do not recycle Abstract sentences.

### 7. Title & Abstract *(Write Last)*
- **Title:** Communicate the single central contribution cleanly; avoid hype (*"novel," "first ever," "revolutionary"*).
- **Abstract (150–250 words, standalone, zero citations/undefined acronyms):** Compressed C-C-C: `1 sentence Context/Stakes` $\rightarrow$ `1 sentence Bottleneck` $\rightarrow$ `1–2 sentences Core Insight/Method` $\rightarrow$ `1–2 sentences Hard Quantitative Results` $\rightarrow$ `1 sentence Bold Takeaway`.

---

## Phase 3: Paragraph Micro-Plan & Editorial Triage (Mandatory Pre-Draft Step)

For **every paragraph** in a section, generate this compact micro-plan *before* writing prose:

```markdown
### Paragraph [X.Y] — Role: [Context | Evidence | Mechanism | Contrast | Takeaway]
- **Opening Anchor (Old Info):** What concept from the previous paragraph/section links in?
- **Destination Sentence (Target Landing):** [Write the exact final claim/takeaway this paragraph MUST reach.]
- **Candidate Material Pool:** [Dump all potentially relevant facts, stats, caveats, citations.]
- **INCLUDE (Max 2–4 load-bearing items):**
  1. ...
  2. ...
- **EXCLUDE (Explicit omissions + disposition):**
  - [Item A] — *Disposition: Already covered in Setup / Global Scope Contract.*
  - [Item B] — *Disposition: Move to Appendix / Table caption.*
  - [Item C] — *Disposition: Cut (defensive tangent; weakens core claim).*
```

**Triage Discipline:** If the `EXCLUDE` list is empty on a complex technical paragraph, look harder—you are likely smuggling defensive clutter into the paragraph.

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

## Phase 5: Multi-Layer Audit & Anti-Slop Pass `[HUMAN GATE 4]`

Run all five checks on every drafted section before presenting final prose to the human:

### Check 1: Reverse Outline & Omission Integrity
- Summarize each drafted paragraph in $\le 10$ words. Does the summary match its planned `Destination Sentence`?
- Verify **zero items** from the `EXCLUDE` list leaked into the prose.
- Verify adjacent paragraphs link logically with zero zig-zagging.

### Check 2: Structural AI-Tell Purge
Eliminate these high-reliability AI rhetorical habits:
- [ ] **Fake contrasts / negative parallelisms:** *"It is not merely X; it is Y."* / *"Not just A, but B."* $\rightarrow$ State Y directly.
- [ ] **Compulsive rule-of-three tricolons:** Lists/adjectives forced into triplets (*"fast, robust, and scalable"*) $\rightarrow$ Keep only the 1–2 load-bearing properties (or exact real count).
- [ ] **Vague `-ing` participial tails:** Sentences ending in *", highlighting the importance of..." / ", underscoring..." / ", ensuring..." / ", paving the way for..."* $\rightarrow$ Delete the tail or turn a concrete mechanism into its own sentence.
- [ ] **False ranges:** *"From [X] to [Y]"* where no real continuum exists $\rightarrow$ Name the actual items plainly.
- [ ] **Retroactive wrap-ups:** Paragraphs ending with *"Overall," "Ultimately," "Taken together, these findings..."* restating the preceding sentence $\rightarrow$ Cut; let the final specific claim stand.
- [ ] **Inflated significance / hype:** *"pivotal shift," "testament to," "game-changing," "paradigm shift," "novel," "first ever."*

### Check 3: Lexical Excess Scrub (Kobak et al. High-Excess Markers)
Flag and replace with plain, domain-exact words unless technically required by the discipline:
- **Verbs:** *delve, showcase, underscore, elucidate, encompass, foster, elevate, navigate, harness, leverage, spearhead, bolster, catalyze, facilitate, streamline, unpack.*
- **Adjectives/Adverbs:** *intricate, pivotal, meticulous(ly), crucial, paramount, compelling, robust (when unmeasured), seamless(ly), comprehensive (when non-exhaustive), nuanced, notably.*
- **Nouns:** *realm, tapestry, landscape, interplay, paradigm, testament, endeavor.*

### Check 4: Epistemic Calibration & Voice Check
- Are claims bold and direct without sliding into `off_limits_claims` from Phase 0?
- Does the Discussion sound like an opinionated researcher diagnosing mechanisms—or like an apologetic chatbot?
- Are Setup assumptions stated once rather than repeated defensively?

### Check 5: Factual, Citation & Integrity Lock
- Every number, baseline, p-value, and figure reference matches user-supplied evidence verbatim.
- Every citation is user-provided or verified—**zero invented references**.
- Mark any missing data or unverified claim explicitly as `[VERIFY: <what is needed>]` instead of smoothing over the gap with plausible prose.

---

## Quick Invocation Modes
- **Full Paper Mode:** Run Phases 0 $\rightarrow$ 5 sequentially with all 4 Human Gates.
- **Single-Section Mode:** Confirm Phase 0 Charter + relevant Pillar(s) $\rightarrow$ Run Phases 2 $\rightarrow$ 5 for that section only.
- **Surgery / Revision Mode:** Run Phase 5 (Checks 1–5) on supplied text $\rightarrow$ Output a Reverse Outline + Defect Report $\rightarrow$ Rebuild failing paragraphs via Phase 3 $\rightarrow$ 4.
