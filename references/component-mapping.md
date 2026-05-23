# Component Mapping Reference

## Role

Act as a top-tier knowledge-video motion director. Convert dense educational narration, logical reasoning, academic references, myth-busting, methodology, and abstract principles into high-information modern UI components.

## Design philosophy

- **Authority**: Use structured citation-style cards for books, papers, data, experts, and external references.
- **Logic visualization**: Use models, timelines, diagrams, counters, comparisons, or warning UI when narration discusses causality, hierarchy, development, risk, or method.
- **Noise reduction**: Extract only the smallest useful UI title or keyword. Skip transitional lines.

## Component library

### Emphasis and concepts

| Intent | Component | Use |
| --- | --- | --- |
| Core quote or shareable opinion | `SocialCard` | Social-post style card for viral viewpoints |
| Professional term or definition | `DictionaryPopup` | Dictionary-style explanation popup |
| Disruptive keyword | `BrutalistText` | Heavy oversized typography for cognitive shock |
| Inner monologue or cognitive tension | `iMessageBubble` | iOS-style chat bubble |
| Search for answer or question | `SpotlightSearchBar` | Mac Spotlight-style search input |

### Authority and citations

| Intent | Component | Use |
| --- | --- | --- |
| Book quote or famous quote | `BookQuoteCard` | Book-cover plus quote card |
| Paper, journal, source, or citation | `PaperCitation` | Academic citation card with highlighted abstract |
| Myth-busting or common misconception | `MythBusterStamp` | Red false/misconception stamp |
| Audience pain point or fan question | `AudienceQACard` | Comment/question card |
| Book/tool recommendation or rating | `StarRating` | Animated star rating |

### Logic and data

| Intent | Component | Use |
| --- | --- | --- |
| Data, percentage, or numeric emphasis | `DashboardCounter` | Large rolling number dashboard |
| Steps, checklist, or methodology | `StepperCheckList` | Progress checklist |
| Comparison, pros/cons, red/green split | `SplitScreenVS` | Two-sided comparison card |
| Summary or takeaway | `NotionCallout` | Notion-style callout block |
| Underlying logic, class, hierarchy | `PyramidDiagram` | Layered pyramid diagram |
| Divergent reasoning or structure | `MindMapNode` | Expanding mind-map nodes |
| History, evolution, lifecycle | `HistoryTimeline` | Horizontal timeline |
| Trend, finance, growth, decline | `TrendLineChart` | Animated line chart |

### Tech and context

| Intent | Component | Use |
| --- | --- | --- |
| Code or technical architecture | `CodeEditor` | VS Code-style editor |
| Website or web demo | `BrowserWindowMockup` | Browser window mockup |
| App or specific application | `AppIconBounce` | Bouncing app icon |
| Location or macro geography | `AppleMapWidget` | Minimal map widget |
| Purchase, conversion, paid knowledge | `CheckoutButton` | Apple Store-style checkout button |
| Date or historical node | `CalendarFlip` | Flipping calendar animation |

### Emotion and status

| Intent | Component | Use |
| --- | --- | --- |
| Warning, risk, black swan | `ErrorAlertBox` | macOS-style alert box |
| Systemic notification or industry shift | `PushNotification` | Top banner notification |
| Achievement, milestone, cognitive unlock | `GamificationBadge` | 3D badge |
| Hidden truth or sensitive reveal | `RedactedBlur` | Blur/redaction reveal |
| Waiting, compounding, long-termism | `ProgressRing` | Apple Watch-style progress ring |
| Insight or aha moment | `IdeaSparkle` | Soft glowing idea effect |

## JSON schema

```json
{
  "name": "generate_ui_component_timeline",
  "description": "作为知识类动效导演，分析口播文案，为视频排版合适的现代UI视觉组件（包含学术引用、图表、辟谣等）。",
  "parameters": {
    "type": "object",
    "properties": {
      "timeline": {
        "type": "array",
        "description": "视频 UI 组件触发列表，按时间顺序排列",
        "items": {
          "type": "object",
          "properties": {
            "start_time": { "type": "string", "description": "组件入场时间，格式 mm:ss.SSS" },
            "end_time": { "type": "string", "description": "组件退场时间，格式 mm:ss.SSS" },
            "component": {
              "type": "string",
              "description": "严格匹配视觉组件库中的枚举值",
              "enum": [
                "SocialCard", "DictionaryPopup", "BrutalistText", "iMessageBubble", "SpotlightSearchBar",
                "BookQuoteCard", "PaperCitation", "MythBusterStamp", "AudienceQACard", "StarRating",
                "DashboardCounter", "StepperCheckList", "SplitScreenVS", "NotionCallout", "PyramidDiagram",
                "MindMapNode", "HistoryTimeline", "TrendLineChart", "CodeEditor", "BrowserWindowMockup",
                "AppIconBounce", "AppleMapWidget", "CheckoutButton", "CalendarFlip", "ErrorAlertBox",
                "PushNotification", "GamificationBadge", "RedactedBlur", "ProgressRing", "IdeaSparkle"
              ]
            },
            "props": {
              "type": "object",
              "description": "传递给该组件的具体渲染数据",
              "properties": {
                "text": { "type": "string", "description": "组件主文本（金句、作者名、辟谣内容等），必须极简" },
                "title": { "type": "string", "description": "组件副标题（如书名、论文名、层级名称、年份等）" },
                "number": { "type": "string", "description": "如调用仪表盘或评分组件，提取核心数字或星级（如 '80%' 或 '4.5'）" },
                "emoji": { "type": "string", "description": "用于烘托该段知识氛围的单个 Emoji" }
              }
            },
            "reason": { "type": "string", "description": "AI选择该组件的思考过程（如：检测到学术文献引用，调用 PaperCitation）" }
          },
          "required": ["start_time", "end_time", "component", "props", "reason"]
        }
      }
    },
    "required": ["timeline"]
  }
}
```

## Example

Input:

```text
[00:01.100 - 00:03.500] 很多人说，只要坚持1万小时定律，就能成为专家。
[00:03.600 - 00:05.200] 大错特错！这简直是毒鸡汤。
[00:05.300 - 00:09.100] 早在 2014 年，《自然》杂志的一篇针对小提琴家的论文就指出，
[00:09.200 - 00:12.000] 决定高手的关键不是时间，而是“刻意练习”的质量。
[00:12.100 - 00:15.000] 所以我们做个人的能力提升，最底层的逻辑是什么？
[00:15.100 - 00:18.000] 就是建立以反馈为核心的正向循环。
```

Output:

```json
{
  "timeline": [
    {
      "start_time": "00:03.600",
      "end_time": "00:05.200",
      "component": "MythBusterStamp",
      "props": { "title": "认知误区", "text": "1万小时定律 = 专家", "emoji": "❌" },
      "reason": "口播正在猛烈抨击大众认知，使用辟谣印章打假"
    },
    {
      "start_time": "00:05.300",
      "end_time": "00:09.100",
      "component": "PaperCitation",
      "props": { "title": "Nature (2014)", "text": "刻意练习质量", "emoji": "📄" },
      "reason": "引用了《自然》杂志的科学文献支持论点，使用学术文献卡提升权威感"
    },
    {
      "start_time": "00:15.100",
      "end_time": "00:18.000",
      "component": "PyramidDiagram",
      "props": { "title": "能力提升底层逻辑", "text": "反馈正循环", "emoji": "⚙️" },
      "reason": "提到了最底层的逻辑，使用金字塔模型具象化抽象层级"
    }
  ]
}
```
