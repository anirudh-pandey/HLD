# HLD Interview Mastery — Master Plan

> **Single source of truth.** Find your day → do what it says → save notes to repo. Zero friction.

## How to Use This Plan

1. Find your current day number in **Section H**
2. Do exactly what it says
3. Save all outputs (notes, mock reviews) to the repo
4. Tomorrow, move to the next day

**Miss 1 day?** Skip it, pick up the next day.
**Miss 3+ days?** Switch to Minimum Viable (Section J) for a week, then resume.
**Finished early?** Fix your top weakness from the last mock, or do a recall drill.

---

## A. Preparation Philosophy

1. **Learn → Practice → Fail → Fix loop**: Every concept must be tested within 48 hours via a mock or drill. Passive consumption is the enemy.
2. **Depth before breadth**: Master 6-8 core building blocks deeply first — everything else composes from them.
3. **Communication IS the deliverable**: Your architecture is only as good as how you explain it.
4. **Spaced repetition through mocks**: Each mock revisits prior concepts in new contexts.
5. **Hello Interview = backbone, LLM = sparring partner**: HI provides curated content. LLM provides infinite practice and deep dives.
6. **Notes as daily spaced-repetition tool**: Concise recall aids — key facts, tradeoffs, gotchas — designed for daily revision. Information-dense but never redundant. Every note must feel worth re-reading every few days.
7. **Good / Better / Best solutions**: Every mock, drill, or LLM exploration MUST present tiered answers — good (acceptable), better (strong), best (optimal) — with clear reasoning for each tier. **Hard rule.**

---

## B. Starting Point

You have some experience and knowledge but want to start from Phase 0 to build proper notes and solid foundations for every topic, including basics.

---

## C. End Goal: "Ready for Google/Uber-level HLD"

1. Clarify requirements (FR + NFR) in under 3 minutes
2. Confident back-of-envelope estimation (DAU → QPS → storage → bandwidth)
3. Propose a clean architecture in under 5 minutes
4. Design APIs and data models with real understanding
5. Make and defend tradeoff decisions with reasoning, not memorized rules
6. Identify bottlenecks proactively before being asked
7. Go deep on 2-3 components when probed
8. Communicate with structured, signposted thinking
9. Handle curveballs (new requirements, 10x scale, region failures) smoothly
10. Complete a full design in 35-40 minutes

---

## D. Phase Overview

| Phase | Days | Weeks | Focus | Mocks |
|---|---|---|---|---|
| 0 | 1–7 | 1 | Web & Networking Fundamentals | 1 diagnostic + 1 drill |
| 1 | 8–21 | 2–3 | Building Blocks | 4 (guided + full + drills) |
| 2 | 22–35 | 4–5 | Core Patterns & Medium Systems | 5 (full + drills) |
| 3 | 36–49 | 6–7 | Complex Systems & Deep Dives | 5 (full + drills) |
| 4 | 50–63 | 8–9 | Advanced Topics & Polish | 7 (full + pressure) |
| 5 | 64+ | 10+ | Maintenance | 3–4/week |

**Total in 9 weeks**: ~22 mocks + ~5 component drills

### Readiness Gates

| Gate | Day | Criteria |
|---|---|---|
| A | 21 | Explain Phase 0+1 topics without notes in 20 min |
| B | 35 | Medium system mock ≤45 min with clear tradeoffs |
| C | 49 | Survive curveball (10x traffic / regional failure) |
| D | 63 | Last-5-mock avg ≥3.8, Communication ≥4, no dimension below 3 |

---

## E. Mock Interview System

### Core Rule
Every feedback, solution, and sub-question answer MUST present Good / Better / Best tiers with reasoning.

### Mock Types
1. **Diagnostic** (Week 1): Cold attempt, baseline. 45 min.
2. **Guided** (Weeks 1-3): Studied concepts, not the problem. Gentle hints. 45 min.
3. **Full** (Weeks 3+): Realistic simulation. No hints unless stuck. 45 min.
4. **Component Drill** (throughout): One subsystem deep dive. 15-20 min.
5. **Pressure** (Weeks 8+): Strict 40-min timer. Curveballs. Interruptions.

### Rubric (score 1-5 after every mock)

| Dimension | 1 (Weak) | 3 (Adequate) | 5 (Strong) |
|---|---|---|---|
| Requirement Clarification | Skipped or vague | Asked basics, missed edge cases | Thorough FRs + NFRs, smart scope |
| Scale Estimation | No numbers | Rough estimates, some errors | Confident back-of-envelope |
| Architecture | Missing key components | Core present, some gaps | Clean, complete, well-reasoned |
| Data Model & Storage | Wrong or missing | Reasonable, basic justification | Well-designed, strong reasoning |
| Scalability | Not addressed | Mentioned generically | Specific strategies with tradeoffs |
| Reliability & Tradeoffs | Not addressed | Mentioned generically | Proactive failure mode ID, clear tradeoffs |
| Depth on Probe | Couldn't go deeper | Partial depth, hand-waving | Confident deep dive with specifics |
| Communication | Unstructured, rambling | Organized but monotone | Structured, signposted, engaging |

**Target**: Average ≥ 3.5. No dimension below 3. Communication ≥ 4.

### Post-Mock Process
1. Write mock review note immediately (10 min)
2. Score on rubric
3. Identify top 3 gaps
4. Convert gaps → specific study tasks for next 48 hrs
5. Track recurring weaknesses in weakness tracker
6. Re-attempt same problem within 1 week

---

## F. Notes & Revision System

### Philosophy
Templates are **scaffolds, not rigid contracts**. Caching gets 60 lines, DNS gets 15. Adapt depth to topic. Only hard rule: every note must be worth re-reading during daily spaced revision.

### Note Categories
1. **Concept Notes** (`notes/concepts/`) — one per fundamental topic
2. **Case Study Notes** (`notes/case-studies/`) — one per system design problem
3. **Mock Review Notes** (`notes/mocks/`) — one per mock interview
4. **Tradeoff Tables** (`notes/tradeoffs/`) — comparison tables
5. **Reference Notes** (`notes/reference/`) — key numbers, patterns, quick review

### Revision Strategy
1. **Daily (15-20 min)**: Rotate through concept notes in 3-day cycles. If internalized → move to weekly rotation. If unclear → improve note immediately.
2. **Pre-mock (5 min)**: Skim relevant case studies + tradeoff tables.
3. **Weekly (30 min)**: Review all mock notes from the week. Update weakness tracker.
4. **Pre-interview (1-2 hrs)**: Quick Review one-pager + Top 15 Systems + patterns cheat sheet + one light mock.

---

## G. LLM Prompts (6 total, all `hld-` prefixed)

| # | Prompt | When to Use |
|---|---|---|
| 1 | `hld-learn-topic` | Starting a new concept. Deep with Good/Better/Best. |
| 2 | `hld-make-notes` | After learning. Converts to revision-ready note. |
| 3 | `hld-interview` | Every 2-3 days. Full mock interview (enhanced). |
| 4 | `hld-review-mock` | After a mock. Scores, finds gaps, chains to next action. |
| 5 | `hld-compare-designs` | Stuck between approaches. Tradeoff table + G/B/B. |
| 6 | `hld-test-recall` | Daily revision. Tests real understanding. |

All prompt files live in `.github/prompts/`.

---

## H. Complete Day-by-Day Schedule (63 Days)

Every day tells you exactly what to do. No thinking required — just execute.

**Legend**: 📖 Learn | 🎯 Mock | 🔧 Drill | 🔄 Revise | 🩹 Gap-Fix | 💤 Buffer

---

### Phase 0: Web & Networking Fundamentals (Days 1–7)

#### Day 1 (2 hrs) — 📖 Learn
- **Learn**: OSI vs TCP/IP model, IP/TCP/UDP — what each layer does, why it matters for system design. `hld-learn-topic`.
- **Notes**: Write concept note → `notes/concepts/networking-models.md`
- **Reflect**: What did I already know? What surprised me?

#### Day 2 (2 hrs) — 📖 Learn
- **Learn**: DNS (resolution flow, record types, TTL) + HTTP/HTTPS (methods, status codes, TLS handshake). `hld-learn-topic` for each.
- **Notes**: `notes/concepts/dns.md` + `notes/concepts/http-https.md`
- **Revision (15 min)**: Re-read Day 1 note.

#### Day 3 (2.5 hrs) — 🎯 Mock + 📖 Learn
- **MOCK**: Diagnostic cold mock — URL Shortener. Zero prep. Pure baseline. `hld-interview`.
- **Review**: `hld-review-mock`. Write review → `notes/mocks/`. Score rubric → `planning/tracker/mock-scoreboard.md`. This is your Day 0 baseline.
- **Learn**: "What happens when you type a URL" — end-to-end walkthrough. `hld-learn-topic`.

#### Day 4 (2 hrs) — 📖 Learn
- **Learn**: Client-server model (stateless vs stateful) + Proxies (forward/reverse) + Basic networking (ports, sockets, firewalls). `hld-learn-topic`.
- **Notes**: Concept notes for client-server, proxies, networking (networking note can be lean).
- **Revision (15 min)**: Rotate Days 1–3 notes.

#### Day 5 (2 hrs) — 📖 Learn
- **Learn**: Databases 101 (tables, PKs, FKs, basic SQL) + How a web app works (browser → DNS → LB → server → DB → response). `hld-learn-topic`.
- **Notes**: `notes/concepts/databases-101.md` + `notes/concepts/web-app-flow.md`
- **Revision (15 min)**: Rotate earlier notes.

#### Day 6 (1.5 hrs) — 🔧 Drill + 🔄 Revise
- **DRILL (20 min)**: "Explain what happens when a user clicks a shortened URL, from DNS resolution to response." Score your clarity.
- **Note cleanup (30 min)**: Trim redundancy, fill gaps across all Phase 0 notes.
- **Checkpoint**: Can I trace a web request end-to-end without looking at notes?

#### Day 7 (1 hr) — 💤 Buffer
- **Revision (30 min)**: Full pass of ALL Phase 0 notes. First spaced-repetition cycle.
- **Key Numbers (30 min)**: Start `notes/reference/key-numbers.md` — latency, throughput, storage reference numbers.
- If ahead: preview HI fundamentals for scalability.

---

### Phase 1: Building Blocks (Days 8–21)

#### Day 8 (2 hrs) — 📖 Learn
- **Learn**: Scalability (vertical vs horizontal, stateless services) + Load Balancing (L4 vs L7, algorithms, consistent hashing, health checks). HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/scalability.md` + `notes/concepts/load-balancing.md`
- **Revision (15 min)**: Rotate Phase 0 notes.

#### Day 9 (2 hrs) — 📖 Learn
- **Learn**: Caching — cache-aside, write-through, write-back, invalidation, TTL, eviction (LRU/LFU), CDN caching. Rich topic — go deep. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/caching.md` (one of your longest notes) + tradeoff table → `notes/tradeoffs/caching-strategies.md`

#### Day 10 (2.5 hrs) — 🎯 Mock + 📖 Learn
- **MOCK**: Guided mock — Pastebin / URL Shortener. Apply caching + fundamentals. `hld-interview`.
- **Review**: `hld-review-mock`. Compare with Day 3 baseline — what improved?
- **Learn**: SQL databases — indexing (B-tree, composite), normalization, query optimization. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/sql-databases.md`

#### Day 11 (2 hrs) — 📖 Learn
- **Learn**: NoSQL — key-value, document, column-family, graph. When to use each. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/nosql-databases.md` + `notes/tradeoffs/sql-vs-nosql.md`
- **Compare**: `hld-compare-designs` — "SQL vs NoSQL for a social media profile store."

#### Day 12 (2 hrs) — 📖 Learn
- **Learn**: Database Scaling — replication (leader-follower, leader-leader), sharding strategies, partitioning. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/database-scaling.md`
- **Revision (15 min)**: Phase 1 notes pass + second cycle for Phase 0 notes.

#### Day 13 (2 hrs) — 📖 Learn + 🔧 Drill
- **Learn**: CAP theorem, consistency models (strong, eventual, causal), PACELC. HI + `hld-learn-topic`.
- **DRILL (20 min)**: "Design the replication strategy for a global user database."
- **Notes**: `notes/concepts/cap-consistency.md`

#### Day 14 (1.5 hrs) — 🔄 Revise
- **Revision (30 min)**: Full pass — ALL notes (Phase 0 + Phase 1 so far).
- **Recall test**: `hld-test-recall` on 2 weakest Phase 1 topics.
- **Checkpoint**: Can I explain scalability, LB, caching, SQL, NoSQL, DB scaling, CAP without notes?

#### Day 15 (2 hrs) — 📖 Learn
- **Learn**: API Design — REST, gRPC, GraphQL. When each fits. Pagination, versioning, idempotency. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/api-design.md` + `notes/tradeoffs/api-styles.md`
- **Revision (15 min)**: Rotate Phase 0+1 notes.

#### Day 16 (1.5 hrs) — 🔄 Revise + Consolidate
- **Consolidation**: Review all 8 Phase 1 concept notes end-to-end. Flag any gaps.
- **Recall test**: `hld-test-recall` — rapid fire on 3 topics.
- **Finalize**: Tradeoff tables — caching strategies, SQL vs NoSQL, API styles.

#### Day 17 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Rate Limiter. `hld-interview`.
- **Review**: `hld-review-mock`. Score rubric. Identify top 3 gaps.
- **Plan**: Tag top 2 weaknesses for Day 18 gap-fix.
- **Revision (15 min)**: Rotate notes.

#### Day 18 (2 hrs) — 🩹 Gap-Fix
- **Fix**: Address top 2 gaps from Day 17 mock. `hld-learn-topic` to deepen weak areas.
- **Update notes**: Improve relevant concept notes with new details.
- **Revision (15 min)**: Fresh pass on early Phase 1 notes.

#### Day 19 (2 hrs) — 📖 Deepen
- **Deepen**: Extra study on your weakest building block from Phase 1.
- **Compare**: `hld-compare-designs` on two approaches you struggled with in mocks.
- **Revision (15 min)**: Rotate all notes.

#### Day 20 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — URL Shortener REDO. Measure improvement vs Day 3 and Day 10. `hld-interview`.
- **Review**: Compare scores across all 3 URL shortener attempts. Note the progression.
- **Track**: Persistent gaps go into `planning/tracker/weakness-tracker.md`.

#### Day 21 (1.5 hrs) — 💤 Gate A + Buffer
- **GATE A**: Explain Phase 0 + Phase 1 topics without notes in 20 min. Use `hld-test-recall` or record yourself.
- **Retro**: Review all mock scores. Update weakness tracker. Check Phase 1 deliverables.
- If Gate A fails: spend 2–3 extra days on weak areas before starting Phase 2.

---

### Phase 2: Core Patterns & Medium Systems (Days 22–35)

#### Day 22 (2 hrs) — 📖 Learn
- **Learn**: Messaging — message queues, pub/sub, event-driven architecture, Kafka vs RabbitMQ. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/messaging.md` + `notes/tradeoffs/kafka-vs-rabbitmq.md`
- **Revision (15 min)**: Rotate Phase 1 notes.

#### Day 23 (2 hrs) — 📖 Learn
- **Learn**: Consistency patterns — saga, 2PC, idempotency, exactly-once vs at-least-once. `hld-learn-topic`.
- **Notes**: `notes/concepts/consistency-patterns.md`
- **Revision (15 min)**: Rotate.

#### Day 24 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Notification System. `hld-interview`.
- **Review**: `hld-review-mock`. How well did you apply messaging + consistency knowledge?
- **Case study**: `notes/case-studies/notification-system.md`
- **Plan**: Tag top 2 gaps for Day 25.

#### Day 25 (2 hrs) — 🩹 Gap-Fix + 📖 Learn
- **Fix (60 min)**: Address top gap from Day 24 mock.
- **Learn**: Rate limiting patterns — token bucket, sliding window, distributed rate limiting. `hld-learn-topic`.
- **Notes**: `notes/concepts/rate-limiting-patterns.md`

#### Day 26 (2 hrs) — 📖 Learn
- **Learn**: Notification systems deep dive (push/pull, fan-out, delivery guarantees) + CDN design (origin, edge, cache hierarchy, invalidation). `hld-learn-topic` for each.
- **Notes**: `notes/concepts/notification-design.md` + `notes/concepts/cdn-design.md`
- **Revision (15 min)**: Rotate.

#### Day 27 (2 hrs) — 🔧 Drill + 📖 Learn
- **DRILL (20 min)**: "Design the fan-out service for a social media feed." Push vs pull.
- **Learn**: Search fundamentals — inverted index, tokenization, ranking, Elasticsearch basics. `hld-learn-topic`.
- **Notes**: `notes/concepts/search-fundamentals.md`
- **Revision (15 min)**: Rotate.

#### Day 28 (1.5 hrs) — 💤 Buffer + 🔄 Revise
- **Revision**: Full pass of Phase 2 notes + rotate Phase 0–1 notes.
- **Tradeoffs**: Update tables with Phase 2 insights.
- If ahead: preview HI walkthrough for chat system.

#### Day 29 (2 hrs) — 📖 Learn
- **Learn**: Reliability & fault tolerance — circuit breaker, retry with backoff, bulkhead, failover. `hld-learn-topic`.
- **Learn**: Observability — metrics, logging, tracing, alerting (30 min overview). `hld-learn-topic`.
- **Notes**: `notes/concepts/reliability.md` + `notes/concepts/observability.md`

#### Day 30 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Chat / Messaging System (WhatsApp-like). `hld-interview`.
- **Review**: `hld-review-mock`. How well did you handle real-time + message ordering + delivery guarantees?
- **Case study**: `notes/case-studies/chat-system.md`

#### Day 31 (2 hrs) — 🩹 Gap-Fix
- **Fix**: Top 2 gaps from Day 30 mock. `hld-learn-topic` on weak areas.
- **Update notes**: Improve relevant concept notes.
- **Revision (15 min)**: Rotate Phase 2 notes.

#### Day 32 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — News Feed / Timeline (Twitter-like). `hld-interview`.
- **Review**: `hld-review-mock`. Focus on fan-out strategy, caching, and ranking.
- **Case study**: `notes/case-studies/news-feed.md`

#### Day 33 (2 hrs) — 🩹 Gap-Fix + Consolidate
- **Fix**: Top gaps from Day 32 mock.
- **Compare**: `hld-compare-designs` — push vs pull fan-out for social feeds.
- **Tradeoffs**: Update all tradeoff tables with Phase 2 learnings.

#### Day 34 (2.5 hrs) — 🎯 Mock
- **MOCK**: Review mock — Redo your weakest mock from Phase 1 or 2. `hld-interview`.
- **Review**: Compare with original attempt. What improved? What's still weak?
- **Track**: Update weakness tracker.

#### Day 35 (1.5 hrs) — 💤 Gate B + Buffer
- **GATE B**: Complete a medium-complexity system mock in ≤45 min with clear tradeoffs.
- **Retro**: Review all Phase 2 mock scores. Calculate rolling average.
- If Gate B fails: extend Phase 2 by 3–4 days with extra mocks before moving on.

---

### Phase 3: Complex Systems & Deep Dives (Days 36–49)

#### Day 36 (2 hrs) — 📖 Learn
- **Learn**: Storage systems — blob/object storage, file systems, replication strategies. `hld-learn-topic`.
- **Learn**: Stream vs batch processing — Lambda/Kappa architecture, windowing, watermarks. `hld-learn-topic`.
- **Notes**: `notes/concepts/storage-systems.md` + `notes/concepts/stream-batch-processing.md`

#### Day 37 (2 hrs) — 📖 Learn
- **Learn**: Real-time systems — WebSockets, SSE, long polling, presence. `hld-learn-topic`.
- **Learn**: Distributed cache design — consistent hashing, cache clusters, hot key handling. `hld-learn-topic`.
- **Notes**: `notes/concepts/real-time-systems.md` + `notes/concepts/distributed-cache.md`
- **Revision (15 min)**: Rotate.

#### Day 38 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Ride-sharing system (Uber/Lyft). `hld-interview`.
- **Review**: `hld-review-mock`. Focus on real-time location, matching algorithm, geo-indexing.
- **Case study**: `notes/case-studies/ride-sharing.md`

#### Day 39 (2 hrs) — 🩹 Gap-Fix + 📖 Learn
- **Fix**: Top 2 gaps from Day 38 mock.
- **Learn**: Multi-region design — geo-routing, conflict resolution, CRDTs. `hld-learn-topic`.
- **Notes**: `notes/concepts/multi-region.md`

#### Day 40 (2 hrs) — 📖 Learn
- **Learn**: Service decomposition — microservices vs monolith, API gateway, service mesh, BFF. `hld-learn-topic`.
- **Learn**: Security in HLD — AuthN/AuthZ, OAuth2, encryption at rest/in transit (30 min overview). `hld-learn-topic`.
- **Notes**: `notes/concepts/service-decomposition.md` + `notes/concepts/security-hld.md`
- **Revision (15 min)**: Rotate Phase 3 + older notes.

#### Day 41 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Video Streaming (YouTube-like). `hld-interview`.
- **Review**: `hld-review-mock`. Focus on upload pipeline, transcoding, CDN, adaptive streaming.
- **Case study**: `notes/case-studies/video-streaming.md`

#### Day 42 (1.5 hrs) — 💤 Buffer + 🔄 Revise
- **Revision**: Full pass of Phase 3 notes + rotate older phases.
- **Recall test**: `hld-test-recall` on 3 most challenging Phase 3 topics.
- **Tradeoffs**: Update tables.

#### Day 43 (2 hrs) — 📖 Learn + 🔧 Drill
- **Learn**: Cost vs performance — right-sizing, cost-aware architecture decisions. `hld-learn-topic`.
- **DRILL (20 min)**: "Design a consistent hashing ring for a distributed cache." Go deep on the data structure.
- **Notes**: `notes/concepts/cost-performance.md`. Update distributed cache note with drill insights.

#### Day 44 (2 hrs) — 🔄 Revise + Deepen
- **Deepen**: Pick weakest Phase 3 topic. Extra study via `hld-learn-topic`.
- **Compare**: `hld-compare-designs` — e.g., WebSocket vs SSE vs long polling.
- **Revision (15 min)**: Rotate.

#### Day 45 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — File Storage / Google Drive. `hld-interview`.
- **Review**: `hld-review-mock`. Focus on chunking, sync protocol, conflict resolution.
- **Case study**: `notes/case-studies/file-storage.md`

#### Day 46 (2 hrs) — 🩹 Gap-Fix
- **Fix**: Top 2 gaps from Day 45 mock.
- **Update notes**: Improve any Phase 3 notes that felt shaky during mock.
- **Revision (15 min)**: Rotate.

#### Day 47 (1.5 hrs) — 🔄 Revise + Consolidate
- **Consolidation**: Review all Phase 3 notes end-to-end. Flag remaining gaps.
- **Recall test**: `hld-test-recall` — rapid fire across Phase 3 topics.
- **Track**: Update weakness tracker with persistent issues.

#### Day 48 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Ticket Booking (Ticketmaster-like). `hld-interview`.
- **Review**: `hld-review-mock`. Focus on concurrency, double-booking prevention, distributed locks.
- **Case study**: `notes/case-studies/ticket-booking.md`

#### Day 49 (1.5 hrs) — 💤 Gate C + Buffer
- **GATE C**: Take a previous design and handle a curveball (10x traffic OR regional failure) without collapsing.
- **Retro**: Review all mock scores. Any rubric dimension consistently < 3?
- If Gate C fails: extend Phase 3 by 3–4 days.

---

### Phase 4: Advanced Topics & Interview Polish (Days 50–63)

#### Day 50 (2 hrs) — 📖 Learn
- **Learn**: Search / Autocomplete — trie, prefix search, ranking, typeahead UX. HI + `hld-learn-topic`.
- **Notes**: `notes/concepts/search-autocomplete.md`
- **Revision (15 min)**: Rotate Phase 3 notes.

#### Day 51 (2 hrs) — 📖 Learn
- **Learn**: Payment systems — idempotency, double-spend prevention, ledger design, reconciliation. `hld-learn-topic`.
- **Notes**: `notes/concepts/payment-systems.md`
- **Revision (15 min)**: Rotate.

#### Day 52 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Search / Autocomplete system. `hld-interview`.
- **Review**: `hld-review-mock`. How well did you handle ranking + real-time suggestions + index design?
- **Case study**: `notes/case-studies/search-autocomplete.md`

#### Day 53 (2 hrs) — 🩹 Gap-Fix + 📖 Learn
- **Fix**: Top gaps from Day 52 mock.
- **Learn**: Metrics & Logging — time-series databases, log aggregation, dashboards. `hld-learn-topic`.
- **Notes**: `notes/concepts/metrics-logging.md`

#### Day 54 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Web Crawler. `hld-interview`.
- **Review**: `hld-review-mock`. Focus on URL frontier, dedup, politeness, distributed crawling.
- **Case study**: `notes/case-studies/web-crawler.md`

#### Day 55 (2 hrs) — 📖 Learn + 🔄 Revise
- **Learn**: API gateway design — routing, auth, rate limiting, circuit breaking. `hld-learn-topic`.
- **Learn**: Common anti-patterns and failure modes in HLD interviews (30 min). `hld-learn-topic`.
- **Notes**: `notes/concepts/api-gateway.md` + `notes/reference/anti-patterns.md`
- **Revision**: Full pass of Phase 4 notes.

#### Day 56 (1.5 hrs) — 💤 Buffer + Review Pack
- **Quick Review Pack**: Start building `notes/reference/top-15-systems.md` — one paragraph per system with key decisions.
- **Revision**: Rotate all phases.
- **Recall test**: `hld-test-recall` across all phases.

#### Day 57 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Ad Click Aggregation / Real-time Metrics pipeline. `hld-interview`.
- **Review**: `hld-review-mock`. Focus on counting at scale, stream processing, dedup, exactly-once.
- **Case study**: `notes/case-studies/click-aggregation.md`

#### Day 58 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Payment System. `hld-interview`.
- **Review**: `hld-review-mock`. Focus on idempotency, ledger, consistency, failure handling.
- **Case study**: `notes/case-studies/payment-system.md`

#### Day 59 (2 hrs) — 🩹 Gap-Fix + Polish
- **Fix**: Address gaps from Day 57–58 mocks.
- **Finalize**: Quick Review Pack — patterns cheat sheet + tradeoff summary.
- **Revision (15 min)**: Rotate.

#### Day 60 (2.5 hrs) — 🎯 Mock
- **MOCK**: Full mock — Random system (LLM picks from any category). `hld-interview`.
- **Review**: `hld-review-mock`. Score all rubric dimensions. Track communication specifically.
- Note any remaining weak spots.

#### Day 61 (2.5 hrs) — 🎯 Pressure Mock
- **MOCK**: Pressure mock — Random system. **Strict 40-min timer. Tough interviewer. Curveballs. Interruptions.** `hld-interview`.
- **Review**: How did you handle time pressure? Communication under stress? Decision speed?
- **Track**: Update weakness tracker.

#### Day 62 (2.5 hrs) — 🎯 Final Mock
- **MOCK**: Final review mock — Your weakest system category. `hld-interview`.
- **Review**: Compare with earliest attempt of similar system. Note the full improvement arc.

#### Day 63 (2 hrs) — 💤 Gate D + Wrap
- **GATE D**: Last-5-mock average ≥ 3.8. Communication ≥ 4. No rubric dimension below 3.
- **Finalize**: All notes polished. Quick Review Pack complete. Top 15 systems one-pager done.
- **Transition**: Move to Phase 5 maintenance schedule.
- If Gate D fails: identify 2–3 areas to drill, continue mock cadence until criteria met.

---

### Phase 5: Maintenance (Day 64+)

- Mock every 2 days (alternate full mocks + component drills)
- 20-min daily note revision
- One HI problem/week (new or revisited)
- `hld-test-recall` 2x/week
- Deep dive on any new topic from target company's known interview patterns

---

## I. Common Failure Modes

| Failure | Cause | Prevention |
|---|---|---|
| Read everything, can't design | Passive consumption | Mocks every 2-3 days mandatory |
| Know components, can't connect | Studied in isolation | Mocks force composition |
| Can design, can't communicate | Never practiced verbally | Communication scored on rubric |
| Memorized, freeze on new problems | Learned solutions not patterns | Notes focus on tradeoffs |
| Run out of time | No time management practice | Pressure mocks enforce timers |
| Can't go deep when probed | Shallow coverage | Component drills train depth |
| Burned out by week 4 | Unsustainable pace | Buffer days, ~14 hrs/week |
| Same mistakes repeating | No error tracking | Weakness tracker + weekly review |

---

## J. Plan Variants

### Minimum Viable (Busy Weeks)
Protect 3 non-negotiables:
1. **Daily note revision** (15-20 min — sacred, never skip)
2. **One mock** (45 + 20 min review = 65 min, at least once/week)
3. **One HI lesson + note** (45 + 20 = 65 min)

Total: ~3.5 hrs/week. Slow but no regression.

### High Intensity
3-4 hrs/day → compress to 6 weeks. 2 mocks per 3 days. 2 HI lessons/day. Peer mocks 1-2x/week.

### Top 10 Highest-Leverage Topics
1. **Database choice & scaling** — every HLD problem
2. **Caching** — most common bottleneck solution
3. **Load balancing & horizontal scaling** — fundamental to scalability
4. **Message queues & async** — decouples complex systems
5. **Consistency models & CAP** — hardest tradeoff discussions
6. **API design** — every interview
7. **Data modeling** — separates strong from weak
8. **Fan-out / Pub-sub** — feed, notification, chat, events
9. **Rate limiting** — standalone + sub-component
10. **Back-of-envelope estimation** — first 5 minutes, sets the tone

---

## K. Daily Session Recipe

Every day follows this structure (90–150 min total):

1. **Warm-up (10 min)**: Spaced-revision — re-read 2–3 notes from earlier phases
2. **Core work (40–90 min)**: Whatever the day's schedule says (learn / mock / gap-fix)
3. **Capture (15–30 min)**: Write or update notes in the repo
4. **Close (5 min)**: Commit to repo. Glance at tomorrow's day entry.

### Anti-Drift Rules
- Never skip mock review notes
- Never add topic depth before addressing top weakness from previous mock
- Miss 2+ days → Minimum Viable (Section J) for one week, then resume
- Keep note updates incremental; don't rewrite unless unclear

### Review Checkpoints (every 7 days)
1. Which rubric dimensions stayed < 3.5?
2. Which weakness appeared ≥ 2 times?
3. Which topic produced highest improvement?
4. What one change will I make next week?

---

## Workspace Structure

```
HLD/
├── planning/
│   ├── hld-master-plan.md          ← this file
│   ├── checklists/
│   │   ├── weekly-checklist.md
│   │   └── mock-review-checklist.md
│   └── tracker/
│       ├── weakness-tracker.md
│       └── mock-scoreboard.md
├── notes/
│   ├── concepts/                   ← one file per topic
│   ├── case-studies/               ← one file per system design
│   ├── mocks/                      ← one file per mock review
│   ├── tradeoffs/                  ← comparison tables
│   └── reference/                  ← key numbers, patterns, quick review
├── .github/prompts/
│   ├── hld-interview.prompt.md     ← mock interview prompt
│   ├── hld-learn-topic.prompt.md
│   ├── hld-make-notes.prompt.md
│   ├── hld-review-mock.prompt.md
│   ├── hld-compare-designs.prompt.md
│   ├── hld-test-recall.prompt.md
│   └── save-chat-to-notes.prompt.md
└── .github/
```
