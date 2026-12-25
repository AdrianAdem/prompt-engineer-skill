---
max_turns: 15
timeout_seconds: 600
allowed_tools: [Skill, Read, Glob, Grep]
runs: 3
---

Busy week here, the office move is on Thursday and half the team is out sick. Anyway, our product catalogue lives in Postgres and the shop frontend is Next.js, neither of which needs touching. What I do need: customers leave reviews, about two thousand a day, and I want each one sorted by an LLM into praise, defect, shipping or spam, and the result goes straight into a table nobody reads line by line. Oh, and the coffee machine is broken again.
