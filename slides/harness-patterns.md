---
layout: center
---

# The Feedback Loop

```mermaid {theme: 'dark', scale: 0.75}
sequenceDiagram
  participant A as Agent
  participant H as Harness
  participant T as Telemetry
  participant E as Engineer

  A->>H: Tool call
  H->>T: Emit span
  T->>E: Alert: tool spiral detected
  E->>H: Add deterministic guardrail
  H->>A: Constrained behavior
  A->>T: Healthier telemetry
```

<!--
Agent failures are observability signals — not bugs to be ashamed of. When an
agent spirals, the trace shows exactly the reasoning path that led there. The
engineer adds a guardrail. The harness enforces it. The loop closes. This is how
AI systems get more reliable over time.
-->
