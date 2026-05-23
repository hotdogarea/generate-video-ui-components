---
name: generate-video-ui-components
description: Generate structured UI component timelines for knowledge-video scripts with timestamps. Use when a user needs to analyze spoken educational, commentary, explainer, myth-busting, academic, business, finance, tech, or knowledge-sharing video copy and map each meaningful segment to modern visual components such as citation cards, myth-busting stamps, dashboards, timelines, diagrams, code editors, and notification-style UI.
---

# Generate Video UI Components

## Overview

Transform timestamped knowledge-video narration into a concise, render-ready UI component timeline. Select components only when the narration contains a concrete knowledge point, citation, comparison, data point, warning, method step, or visualizable idea.

## Core workflow

1. Read the user-provided script and identify timestamped semantic units.
2. Skip filler, greetings, transitions, repeated wording, and sentences without a visualizable knowledge point.
3. Compress each selected sentence into minimal UI copy: short `text`, optional `title`, optional `number`, and one `emoji`.
4. Choose exactly one component from the component library for each selected segment.
5. Return a tool-call compatible JSON object with a top-level `timeline` array.

## Output contract

Always produce JSON matching this shape:

```json
{
  "timeline": [
    {
      "start_time": "00:03.600",
      "end_time": "00:05.200",
      "component": "MythBusterStamp",
      "props": {
        "title": "认知误区",
        "text": "1万小时定律 = 专家",
        "emoji": "❌"
      },
      "reason": "口播正在猛烈抨击大众认知，使用辟谣印章打假"
    }
  ]
}
```

## Selection rules

- Use only component names defined in `references/component-mapping.md`.
- Prefer knowledge-density over decoration. Do not add components to every sentence.
- Target roughly 5-8 meaningful components per minute when the script is dense; use fewer when the script is sparse.
- Preserve timestamp formats as provided when possible. Use `mm:ss.SSS` for normalized output.
- Keep `props.text` extremely short. Do not paste full narration into UI text.
- Use `props.number` only for counters, ratings, percentages, dates, or chart values.
- Use `reason` to explain the semantic trigger, not visual implementation details.

## Component reference

Read `references/component-mapping.md` when you need the full component library, JSON schema, or examples.
