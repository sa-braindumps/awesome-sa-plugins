---
description: Show pain points where no good tool exists. These are validated startup opportunities from your own workflow.
---

Identify gaps — pain points where no existing tool covers 80%+ of the problem.

Steps:
1. Load all pain points from memory (search tag: pain_radar)
2. For each, check if a High-fit tool was found (from /pain-radar:suggest runs). If not found yet, do a quick search now.
3. Filter to only pains with no High-fit solution
4. For each gap, estimate:
   - Universality: is this just me, or do most developers hit this? (niche / common / universal)
   - Severity: how much time does this waste? (minor / moderate / significant)
   - Buildability: how hard would a minimal solution be? (weekend / month / hard)

Output format:
---
GAP #[N] — [one-line description]
Frequency: [N sessions] | Universality: [niche/common/universal] | Severity: [minor/moderate/significant]
Closest tool: [name or "nothing found"] — [what it misses]
Minimal solution: [what you'd need to build]
Opportunity score: [frequency × universality × severity, ranked High/Medium/Low]
---

Rank by opportunity score. Top gap = strongest startup idea from your own workflow.
