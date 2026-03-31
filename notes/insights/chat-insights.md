# Chat Insights

## HLD Learning Plan — Design Decisions & Key Principles
- Date: 2026-03-26
- Source: Copilot chat (multi-session, Mar 19-26)
- Context: Built and refined a 9-week HLD interview mastery plan, then implemented it as a full workspace.

### Key Takeaways

**Plan structure decisions**:
- Start from Phase 0 (web/networking fundamentals) even with some experience — ensures proper notes exist for everything and no gaps in basics
- 9 weeks total: Phase 0 (1 wk) → Phase 1 building blocks (2 wk) → Phase 2 patterns (2 wk) → Phase 3 complex systems (2 wk) → Phase 4 polish (2 wk) → maintenance
- Order matters: each phase builds on the previous — fundamentals → primitives → patterns → composition → polish

**Good / Better / Best rule**:
- Every mock feedback, every solution, every sub-question answer MUST present tiered answers (good/better/best) with reasoning
- This is a hard rule — it builds pattern recognition for tradeoffs and teaches multiple approaches per problem
- Applies to all LLM interactions, not just mocks

**Notes philosophy**:
- Notes are a daily spaced-repetition tool, NOT a pre-interview cram sheet
- Templates are scaffolds, not rigid contracts — DNS gets 15 lines, caching gets 60+
- Every line must earn its place; if a note isn't worth re-reading every few days, it's either too shallow or too bloated
- Daily revision (15-20 min) is the single most sacred non-negotiable habit

**Mock system**:
- Mocks every 2-3 days from Day 3 onward — learning and testing are never separated
- 5 mock types with difficulty progression: diagnostic → guided → full → component drill → pressure
- 8-dimension rubric scored after every mock; target avg ≥ 3.5, Communication ≥ 4
- Post-mock process chains to specific next actions (which prompt to use, what to study)

**Prompt design**:
- 6 prompts total (not 8 — reduced to avoid overwhelm), all `hld-` prefixed for easy search
- Prompts chain together: mock → review-mock → (learn-topic | compare-designs | drill)
- `hld-review-mock` is the key connector — it scores performance AND prescribes the next action

**Readiness gates** (objective checkpoints):
- Gate A (Week 3): explain Phase 0+1 topics without notes in 20 min
- Gate B (Week 5): medium system mock ≤45 min with clear tradeoffs
- Gate C (Week 7): survive curveball (10x traffic / regional failure)
- Gate D (Week 9): last-5-mock avg ≥3.8, Communication ≥4

**Anti-drift rules**:
- Never skip mock review notes
- Never add topic depth before fixing top weakness from previous mock
- Miss 2+ days → switch to Minimum Viable Version for one week, then resume
- Weekly retro on Sunday with 4 specific questions

### Why It Matters
- This is the reasoning layer behind the plan — if the plan ever feels unclear, these principles resolve ambiguity
- The Good/Better/Best rule and note philosophy are the two most important behavioral commitments
- Gates provide objective "am I ready?" answers instead of guesswork

### Next Actions
- Begin Day 1 of Phase 0 (setup is done — workspace is built)
- First real deliverable: concept note for IP/TCP/UDP using `hld-learn-topic`
- First mock: Day 3 diagnostic cold mock on URL shortener

### Reuse With Another LLM
- Paste these principles as context when asking any LLM to help with HLD prep — they define the quality bar and behavioral rules for the entire learning system
- Especially important: the Good/Better/Best rule and the mock review → next action chain

