---
layout: section
---

# The Inner Dev Loop

<!--
Section break. The next 8 minutes cover how to bring ODD into daily engineering
practice locally.
-->

---
layout: center
---

# The ODD Inner Loop Architecture

```mermaid {theme: 'dark', scale: 0.55}
graph LR
  A["Write Code"] --> B["Instrument<br/>(OTel spans)"]
  B --> C["Run Locally"]
  C --> D["OTel Collector"]
  D --> E["Aspire"]
  E --> F["Observe"]
  F --> A
```

<div class="mt-6 text-center text-sm opacity-60">
Every code change produces a trace. Every trace answers a question. No guessing.
</div>

<!--
Goal is ultra fast feedback.

This is the core workflow diagram. The loop is tight — write, instrument,
observe, repeat. Key point: this happens locally before any CI/CD pipeline runs.
You see the trace before you push. The feedback loop is measured in seconds, not
hours.

Faster feedback. Yes, local development should be a first class experience.
-->

---
layout: default
---

# Local OTel Stack

Run the full observability stack in your DevContainer:

- **OTel Collector** — receive, process, export to Aspire
- **Aspire** - analyze telemetry emitted by your service

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4137
```

<img src="/img/trace.png" class="mt-4 w-full rounded shadow" />

<!--
In your starter kit, you should start with the harness embedded in.

This approach mimics more closely what you'd see in the platform. And you can
run your service locally, or run it through the local kubernetes stack.


The observability stack follows the developer, not the ops team. 
This eliminates "works on my machine" — because now we can see exactly what
happened on your machine.

Next time you say, well it worked on my machine, you'll actually mean it and
should be able to quickly identify why it didn't work correctly in prod, and
adjust.
-->

---
layout: statement
---

# Agentic Observability

Even more important in the AI world...


<div v-click>
Because LLM's are black boxes.
</div>

<!--
Christine Yen, CEO of Honeycomb gave a great talk about this last year at
Kubecon: https://www.youtube.com/watch?v=R0255efML-I&list=PLj6h78yzYM2MP0QhYFK8HOb8UqgbIkLMc&index=6
> Into the black box, observability in the age of LLMs.

This is what agentic observability looks like in practice. The trace reveals
prompt tokens, reasoning steps, tool selection logic, and invocation results —
all linked by a single trace ID. If the agent spirals into a tool loop, you see
it immediately in Tempo.

Because LLM's are black boxes, but your agents don't have to be.

So we should apply this same ODD pattern when building agents and MCPs.
-->

---
layout: quote
---

# Agents & MCP Definition

<div class="pr-4">

**Agent** - a piece of software wrapping an API call to an LLM with a loop: it
reasons, selects a tool, executes, observes the result, and repeats until the
task is done.

</div>

<div class="mt-4">

**MCP** (Model Context Protocol) - an standard interface that exposes things an
LLM would use.

</div>


<!--
Quick level-set before we dive into instrumenting AI. 

An agent is just an LLM in a loop — reason, act, observe. MCP standardizes how
agents discover and invoke tools, so you get a consistent surface area to
instrument.
-->

---
layout: default
---

# Agentic Observability

A single trace capturing an AI agent's full reasoning path:

```python {1|3|5-8|10-12|all}
# Root span: the entire agent turn
with tracer.start_as_current_span("create_agent") as root:

    # Tool selection span
    with tracer.start_as_current_span("retrievel") as ts:
        ts.set_attribute("gen_ai.prompt.tokens", 4200)
        ts.set_attribute("gen_ai.reasoning.steps", 3)
        tool = select_tool(context)

    # Tool invocation span
    with tracer.start_as_current_span(f"execute_tool {tool.name}") as ti:
        ti.set_attribute("gen_ai.tool.name", tool.name)
        result = tool.execute(args)
```

<!--
This is what agentic observability looks like in practice. The trace reveals
prompt tokens, reasoning steps, tool selection logic, and invocation results —
all linked by a single trace ID. If the agent spirals into a tool loop, you see
it immediately in Aspire.

You can see which tools it selects, when, and why. You can understand what the
agent is doing and how it's getting it's result. And, if you're using your agent
as an analyzer, then you can see how it's coming to its conclusions.

And the MCP is the same right, because it's just an API server. So you can
correlate the flow the agent takes in talking to the MCP, or even other agents.

If you're building agents without doing this, stop, and change.
-->

---
layout: image
image: /img/sdc-agent-trace.png
backgroundSize: contain
---


<!--
Show what an agent trace actually looks like in practice. from the sensible
defaults autonomous agent

in this case it's telling you what it's doing and why

plus there's an error event on that analysis.

Now that's an autonomous agent. but these agentic tools like claude code,
opencode, already have the thin wrapper of software needed to create an agent.
So the interface for creating new agents in their tool is by providing a system
prompt of sorts, which is just the markdown.

Wouldn't it be cool if we could see what our CLI utilities are doing in this
same workflow?
-->

---
layout: image
image: /img/claude-log.png
backgroundSize: contain
---


<!--

Well we kind of can. It could be better, but these tools are actively working on
this because they too realize the criticality of providing this functionality.
They were already doing it internally, but providing it as part of the customer
experience is essential too.
-->

---
layout: quote
---


"If you can't observe it, you don't understand it." 

<v-switch>
  <template #0>&mdash; Rudolph E. Kálmán, control theory, 1960</template>
  <template #1><span class="line-through decoration-red-500 decoration-2 opacity-50">&mdash; Rudolph E. Kálmán, control theory, 1960</span></template>
</v-switch>

<div v-after class="mt-4">
&mdash; Probably, someone, somewhere, at sometime
</div>

<!--
I'm looking forward to them getting better.

Because admittidely, if they had been better, I would've been able to figure out
why this quote was added and where it came from. 

See I generated the initial slides from some research. The LLM put this quote in
here. But for the life of me, I couldn't figure out if it was a real quote. And
that's why observability is so important.
-->

---
layout: image
image: https://imgs.xkcd.com/comics/standards.png
backgroundSize: contain
---


<!--
Now one of the problems we face today, and will continue to get exasperated, is
that of understanding the data due to it's inconsistency in information.

And that's where standards come in.

We need to consistently understand telemetry regardless of what language it came
from, or whether it's coming from an agent, an mcp, or a microservice.

Just like we should be able to understand all http calls and status codes,
universally, we should be able to do the same for AI Agent tool calls, for
example.
-->

---
layout: image-right
image: /img/semconv.png
backgroundSize: contain
---

# Semantic Conventions: A common language

<logos-opentelemetry class="text-5xl mb-4" />

**OpenTelemetry** — vendor-agnostic observability

<v-clicks>

- SDKs and APIs across Java, Python, Go, TypeScript
- Collector as universal pipeline
- Semantic conventions = shared vocabulary

</v-clicks>

<div v-click>
<v-mark.highlight class="text-yellow-200">Prevents vendor lock-in</v-mark.highlight> and tool fragmentation
</div>

<!--
OTel is the lingua franca. Without a standard, every team instruments
differently and nobody can share dashboards or alerts. The CI/CD SIG work means
Jenkins and GitHub Actions pipelines emit the same semantic events as your
application code — full lifecycle observability.
-->

---
layout: two-cols
---

# Semantic Conventions: HTTP Spans

HTTP is HTTP — regardless of language or framework:

```yaml
# Python · Go · Java · Node — same attributes
span: "GET"
  http.request.method:      GET
  http.response.status_code: 200
  url.full: https://api.example.com/users
  server.address:           api.example.com
  server.port:              443
  network.protocol.version: 1.1
```

::right::

<div class="pl-4 mt-8">

**One schema. Every stack.**

<v-clicks>

- Django makes a call? → same span shape
- Spring Boot calls an API? → same span shape
- Express.js fetches data? → same span shape

</v-clicks>

<div v-click class="mt-4 text-sm opacity-70">
Your dashboards, alerts, and queries work<br/>across every language in your org.
</div>

</div>

<!--
This is why semantic conventions matter. An HTTP call is an HTTP call regardless
of whether it came from Python, Go, Java, or TypeScript. The spec defines exactly
which attributes to set — http.request.method, http.response.status_code,
url.full, server.address — so every team's telemetry looks the same.

You write one dashboard, one alert. It works for every service.
-->

---
layout: image
image: /img/ai-observing-ai.png
---

<!--
There's a lot of amazing things about using a standard.

Like verifying telemetry based off a schema.

But what stands out here is that we can apply that schema to AI, and enable AI
to better infer information about what's going on for faster detection.

The screenshot here shows AI observing the AI instrumentation, all locally.
-->
