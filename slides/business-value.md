---
layout: two-cols
---

# Business Outcomes

Organizations with mature observability practices:

<v-clicks>

| Outcome | Improvement |
|---------|-------------|
| Mean Time to Resolution | ↓ **54%** |
| Customer-impacting incidents | ↓ **64%** |
| Deployment frequency | ↑ Significant |
| "Unknown unknown" debug time | ↓ Drastically |
| Security breach detection time | ↓ Faster |

</v-clicks>

::right::

<div class="mt-4 pl-4 border-l-2 border-green-400 text-sm">

> ODD aligns IT operations with FinOps — connect telemetry to infrastructure spend.

Track `gen_ai.usage.cost` per session. Know exactly what each agent interaction costs in real-time.

<div v-click class="mt-4 opacity-80">
Observability matures your AI faster because failures become data, not mysteries.
</div>

</div>

<!--
These numbers are from Splunk's observability research. MTTR down 54% and
incidents down 64% are not marketing fluff — they're measurable outcomes from
moving from reactive monitoring to proactive observability. The FinOps angle
resonates with leadership.
-->

---
layout: default
---

# GenAI Semantic Conventions

OTel standardizes the vocabulary for AI telemetry:

```yaml {1-4|6-9|11-14|all}
# gen_ai.task.* — Goals and subtasks
gen_ai.task.id: "order-fulfillment-001"
gen_ai.task.objective: "Process and ship customer order"
gen_ai.task.status: "in_progress"

# gen_ai.agent.* — Identity
gen_ai.agent.name: "fulfillment-agent-v2"
gen_ai.agent.version: "2.3.1"
gen_ai.agent.framework: "claude-code"

# gen_ai.usage.* — Cost & consumption
gen_ai.usage.input_tokens: 4200
gen_ai.usage.output_tokens: 312
gen_ai.usage.cost: 0.0084
```

<!--
These conventions are actively being standardized in the OpenTelemetry semantic conventions repo. By adopting them now, your AI telemetry will be compatible with every vendor that adopts OTel — Datadog, Grafana, Honeycomb, and beyond. Write once, query anywhere.
-->

---
layout: statement
---

<div class="text-5xl font-bold">
  The Future: <v-mark.box class="text-green-400">Closed-Loop</v-mark.box> Remediation
</div>

<div class="mt-6 text-xl">
An agent that detects its own degradation via telemetry<br/>and triggers its own recovery — automatically.
</div>

<div v-click class="mt-8 text-base opacity-70">
AI coding assistants will increasingly use observability data<br/>to verify the correctness of the code they generate.<br/>A self-reinforcing cycle of quality and speed.
</div>

<!--
The "closed loop" gets boxed for emphasis. This is 2026 and beyond: agents that observe themselves, detect drift, and self-correct. Claude Code and Cursor are already beginning to use observability signals to validate generated code. ODD is the foundation that makes this possible.
-->
