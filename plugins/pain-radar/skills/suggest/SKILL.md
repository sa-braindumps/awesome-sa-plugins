---
description: Search for existing tools that address your top pain points. Shows tool name, fit score, and what's still missing.
---

Search for tools that address accumulated pain points.

Steps:
1. Load pain points from memory (search for tag: pain_radar), take top 3 by frequency
2. For each pain point, web search: "[pain description] developer tool" and "[pain description] CLI tool" 
3. Evaluate top result: does it solve 80%+ of the problem?
4. Assign fit score: High (80%+) / Medium (50-79%) / Low (<50%)

Output format for each:
---
Pain: [clear one-line description]
Frequency: [N times across sessions]
Best tool: [tool name] — [fit score]
What it solves: [what the tool does well]
Gap: [what it still doesn't cover]
---

End with: "Run /pain-radar:gap to see which pains have no good tool yet — those are startup ideas."
