---
description: Analyze recent Claude Code session transcripts to surface pain points and workflow friction. Run this to see what's been slowing you down.
---

Analyze recent Claude Code session transcripts to find pain points and friction.

Steps:
1. Find transcript files: `find ~/.claude/projects -name "*.jsonl" -newer ~/.pain-radar/sessions.jsonl 2>/dev/null || find ~/.claude/projects -name "*.jsonl" -mtime -7` — read the 5 most recently modified ones
2. Scan for pain signals:
   - Same command or error appearing 3+ times
   - Phrases: "I wish", "why can't", "annoying", "ugh", "again", "still not", "doesn't work"
   - Tasks abandoned mid-way (user says "never mind", "forget it", "skip this")
   - Manual steps Claude was asked to repeat across sessions
   - Long back-and-forth (10+ turns) for something that should be simple
3. Group signals by theme (deployment, testing, file ops, API calls, etc.)
4. Show top 5 pain points ranked by frequency with a representative quote from the transcript

Then store each pain point in memory with:
- tag: pain_radar
- fields: description, frequency, domain, example_quote

End with: "Run /pain-radar:suggest to find tools, or /pain-radar:gap to see startup opportunities."
