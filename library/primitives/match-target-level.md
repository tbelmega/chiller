---
name: match-target-level
kind: technique
summary: Check each story's scope against the target bar; never trim a story that exceeds it.
conflicts: []
---
Use this when the frame defines levels and the render has a target level.

- Verify that each story's scope, complexity, and impact clear the target level's bar and are not merely the level below. The difficulty of the decisions in a story signals level: choosing variable names signals junior; choosing a database or an architecture signals senior.
- A story that genuinely exceeds the target level is an asset, not a problem. Frame it at the higher level and let it strengthen the case. Do not trim a genuinely higher-level story down to the target.
- A story that falls below the bar is a gap. Report it; do not inflate the story to close it.
