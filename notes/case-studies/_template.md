# [System Name] — Design Notes

## Problem Summary
[1-2 sentences: what are we designing?]

## Key Requirements
**Functional**: [bullet list]
**Non-Functional**: [scale, latency, availability, consistency]

## Scale Estimates
- DAU: X → QPS: Y (read), Z (write)
- Storage: X TB/year
- Bandwidth: X GB/s

## High-Level Architecture
[List core components and their responsibilities, 1 line each]

## Key Design Decisions (Good / Better / Best where applicable)
1. **[Decision]**: Chose [X] over [Y] because [reason]
   - Good: [approach] — works but [limitation]
   - Better: [approach] — handles [more cases] but [tradeoff]
   - Best: [approach] — [why it wins for this context]

## Data Model
[Key tables/collections, important fields, indexing strategy]

## Scalability Approach
- [How reads scale]
- [How writes scale]
- [Sharding/partitioning key and why]

## Failure Modes & Mitigation
- [What breaks] → [How to handle]

## What I'd Do Differently Next Time
[Reflection after review]
