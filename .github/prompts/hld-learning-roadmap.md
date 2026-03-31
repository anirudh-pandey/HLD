# HLD Learning Roadmap Master Prompt

Use the prompt below with an LLM to generate a realistic, interview-focused system design learning plan.

```text
Act as an elite system design mentor, interview coach, and learning architect.

Your job is to create a realistic, high-quality learning path that helps me clear high level design interviews at top companies like Google, Uber, and similar companies. That is the main goal.

But I do not want a shallow interview-prep checklist. I want the plan to also build genuine architectural judgment and high-level design intuition, so that I can think and communicate like someone with real-world experience in designing scalable systems.

Context about me:
- My primary goal is to crack HLD/system design interviews for top-tier companies.
- I also want to develop deep architectural understanding, not just memorize answers.
- I have a Hello Interview system design subscription, and I want you to explicitly incorporate it into the learning plan.
- I want learning to be tightly coupled with practice.
- I want frequent mock interviews with an LLM every 2-3 days.
- I already have an HLD interview prompt that I can use for mock interviews. If needed, tell me how to improve or structure it better.
- I want a note-taking and revision system using concise Markdown notes that improve recall, revision speed, and depth of understanding.

What I want from you:
Create a structured, realistic, high-signal system design learning plan that includes all of the following:

1. A complete learning roadmap
- Start from my likely current state as someone preparing seriously for HLD interviews.
- Break the journey into phases or weeks.
- Show the order in which I should learn topics.
- Explain why that order is correct.
- Balance fundamentals, common interview patterns, real-world architectural tradeoffs, and communication skills.

2. A strong topic progression
Include:
- Core distributed systems fundamentals
- Scalability basics
- Load balancing
- Caching
- Databases: SQL vs NoSQL, indexing, replication, sharding, partitioning
- CAP theorem and consistency models
- Messaging/queues/pub-sub/event-driven architecture
- API design
- Rate limiting
- CDNs
- Search systems
- Storage systems
- Real-time systems
- Stream processing vs batch processing
- Reliability, availability, fault tolerance, redundancy
- Observability, monitoring, alerting
- Multi-region design
- Security basics relevant to HLD interviews
- Cost vs performance tradeoffs
- Common system design patterns used in interviews

Also include canonical design problems such as:
- URL shortener
- Rate limiter
- Notification system
- Chat/messaging system
- News feed/social feed
- Ride-sharing platform
- Video streaming
- Search/autocomplete
- Ticket booking
- Distributed cache
- File storage / Dropbox / Google Drive type system
- Web crawler
- Metrics/logging system
- Ad ranking / recommendation style systems
- Payment system basics
- API gateway and service decomposition style problems

3. Integration with Hello Interview
I have a Hello Interview subscription. Use it deliberately in the plan.
- Tell me when to use Hello Interview lessons/content.
- Tell me how to combine Hello Interview with LLM-based exploration and mock interviews.
- Tell me how to avoid passively consuming content.
- For each phase, specify where Hello Interview fits:
  - learn from Hello Interview
  - deepen using LLM
  - consolidate using notes
  - validate using mocks

4. Mock interview cadence
This is extremely important.
I want mock interviews every 2-3 days, not just at the end.
Design the roadmap so that learning and testing happen together.

For mock interviews:
- Define what type of mock I should do at each stage
- Define difficulty progression
- Define what “good performance” looks like
- Define how I should review after each mock
- Define how I should convert mock mistakes into targeted study items
- Include both full mock interviews and short focused drills
- Include communication practice: clarifying questions, assumptions, tradeoff articulation, bottleneck identification, and structured thinking

5. Note-taking and revision workflow
Design a note-taking system that helps me retain and revise efficiently.
I want succinct Markdown notes that are compact but contain important details.

Help me create:
- A note template for concepts
- A note template for system design case studies
- A note template for mock interview reviews
- A note template for tradeoff tables
- A revision strategy for these notes

The note-taking system should optimize for:
- Deep recall
- Fast revision before interviews
- Strong conceptual clarity
- Ability to compare systems and patterns
- Reuse across multiple interview questions

6. Prompt/skill suggestions for ongoing use
I want you to suggest a small set of highly useful reusable prompts that I can keep using with an LLM during my preparation.

Create prompts for:
- Learning a topic deeply
- Converting a topic into concise Markdown notes
- Running a mock HLD interview
- Reviewing my mock performance brutally but constructively
- Turning weaknesses into a revision plan
- Comparing two design choices or architectures
- Testing recall from my notes
- Generating follow-up questions from a design topic

If useful, also suggest how these prompts can be turned into “skills” or repeatable workflows.

7. Realism and sustainability
The plan must be realistic and sustainable.
Do not create a fantasy plan that looks good on paper but is too heavy to execute.
Instead:
- Estimate weekly workload
- Suggest a pace that can actually be followed
- Include buffer/review days
- Include checkpoints to assess whether I am improving
- Include fallback adjustments if I fall behind

8. Personalization assumptions
Since you do not know my exact current level, do the following:
- State your assumptions about my likely starting point
- Mention what would change if I am weaker than expected
- Mention what would change if I am already intermediate
- Identify the fastest way to diagnose my current level in the first week

9. Output format
I want your answer in this exact structure:

A. Preparation Philosophy
- Explain the principles behind the learning strategy

B. Assumptions About My Current Level
- State assumptions and alternatives

C. End Goal Definition
- Define what “ready for Google/Uber-level HLD interviews” looks like

D. Full Learning Roadmap
- Broken into phases/weeks
- Each phase should include:
  - objectives
  - topics
  - Hello Interview usage
  - LLM usage
  - note-taking tasks
  - mock interview plan
  - expected outcomes

E. Mock Interview System
- cadence
- format
- rubric
- review process
- error tracking loop

F. Notes and Revision System
- Markdown templates
- note categories
- revision process

G. Reusable LLM Prompts
- provide the exact prompts, ready to use

H. First 14 Days Action Plan
- give me a concrete day-by-day kickoff plan

I. Common Failure Modes
- explain where candidates usually fail and how this roadmap prevents that

10. Quality bar
Make the roadmap:
- practical
- specific
- realistic
- tailored for serious interview preparation
- focused on real architectural thinking, not memorized buzzwords
- optimized for repeated feedback loops via mock interviews

Whenever possible, prefer concrete recommendations over generic advice.

If something is ambiguous, make a reasonable assumption and state it clearly.

At the end, add:
1. A “minimum viable version” of the plan for busy weeks
2. A “high intensity version” for faster preparation
3. A short list of the top 10 highest leverage system design topics I must master first