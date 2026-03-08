---
layout: section
---

<h1>
The solution is
<v-switch>
  <template #0>odd</template>
  <template #1></template>
</v-switch>
</h1>

<div v-after class="mt-4 text-xl opacity-80">
Observability-Driven Development (ODD)
</div>

<!--
Section break. ~5 minutes of content ahead covering the theory and history.

[click] Reveal the acronym and definition — let the audience have the "aha" moment.
-->

---
layout: statement
---

Intentionally instrument the code, as you write it, and as you write it, run it
and observe it's behavior.

<!--
I mentioned earlier that observability is a socio-technical exercise. It's a
practice.

If you're service is deployed, and the platform automatically instruments it and
makes some alerts/SLO's then you have a small measure of observability, but
you're not doing observability(period).

But when you intentionally instrument, as you write the code, and you observe
that instrumented code, you are doing 'observability' and that can be replicated
in production.
-->

---
layout: statement
---

You've probably done ODD before.

<div v-click class="mt-8">

```python
logger.info(f"Order {order_id} processed: {len(items)} items, total=${total}")
```

</div>

<!--
The most common form of this, the starter pokemon form of this is logs.

How many of us have written some code, and wrote a log we could read to ensure
see if something failed or not? 

And sometimes, we even write unit tests against these log statements right!

In ODD, logs are still important, but first and foremost, you want traces. 

And when you do ODD, what ends up happening is that you're learning the patterns
you'll see when you hit production, making production MTTI, MTTD, MTTR faster
than ever before, because you already know what good looks like and can more
easily detect the unknown-unknowns and prevent the known-knowns.
-->

---
layout: fact
---

# Observability 2.0

<div class="text-xl">
<v-switch>
  <template #0><strong>1.0</strong>: Three siloed pillars — metrics, logs, traces. Engineers as correlators, guessing across dashboards.</template>
  <template #1><span class="line-through decoration-red-500 decoration-2 opacity-50"><strong>1.0</strong>: Three siloed pillars — metrics, logs, traces. Engineers as correlators, guessing across dashboards.</span></template>
</v-switch>
</div>

<div v-after class="mt-6 text-xl">
<strong>2.0</strong>: One source of truth — arbitrarily wide structured events. Derive (and/or embed)metrics and logs dynamically; explore <em>unknown-unknowns</em>.
</div>

<!--
Bad architectural pattern.
Eye's on glass.

The "2.0" gets circled on click for emphasis. The shift: in 1.0, the engineer IS
the correlator — manually matching a Datadog spike to a CloudWatch log to a
Jaeger trace. In 2.0, every event is wide enough to answer any question. This is
critical for AI agents whose state is inherently non-deterministic.

Business analytics paradigms got this portion right.
-->

---
layout: default
---

# The Trace as a Design Artifact

Define the telemetry story up-front.

```python {1|3-6|8-12|all}
# Step 1: Define your spans FIRST
with tracer.start_as_current_span("process_order") as span:

    # Step 2: Set the attributes you'll need to debug
    span.set_attribute("order.id", order_id)
    span.set_attribute("order.items_count", len(items))

    # Step 3: Emit child spans for each logical step
    with tracer.start_as_current_span("validate_inventory"):
        validate(items)
    with tracer.start_as_current_span("charge_payment"):
        charge(customer)
```


<!--
> "Don't just write code. Design the story your code tells."

This is the most actionable slide in the talk. Code reveals line by line.
Emphasize: define the spans BEFORE the logic. A feature isn't "done" when tests
pass — it's done when the trace accurately narrates the request lifecycle. This
is design-first thinking for the observable era.
-->












---
layout: image-right
image: https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=800&q=80
hide: true
---

# The Iceberg of Failure

**Monitoring** shows you what's above the waterline:
- "The service is down"
- "Error rate spiked"
- "Latency is high"

**Observability** dives below:
- *Why* did the error happen?
- *Which* users are affected?
- *What* was the exact request state?

```mermaid {theme: 'dark', scale: 0.7}
graph TD
  A["🔺 Monitoring — Known Failures<br/>(metrics, dashboards, alerts)"]
  B["🔻 Observability — Unknown Unknowns<br/>(high-cardinality events, traces, exploration)"]
  A --> B
```

<!--
Use the iceberg metaphor to separate monitoring from observability. Monitoring is reactive — alerting on what you expected to break. Observability is exploratory — asking questions you couldn't have anticipated. That distinction is everything.
-->

---
layout: two-cols
hide: true
---

# TDD vs. ODD

<v-clicks>

| Step | TDD | ODD |
|------|-----|-----|
| First artifact | ❌ Failing test | 📐 Target trace structure |
| Success = | Test passes | Trace tells the right story |
| Environment | Mocked / controlled | Production-representative |
| Primary value | Functional correctness | Behavioral transparency |

</v-clicks>

::right::

<div class="mt-8 pl-4 border-l-2 border-yellow-400">

### Key Insight

TDD asks: *"Does it work?"*

ODD asks: *"Do I understand how it works?"*

<div v-click class="mt-4 opacity-80 text-sm">
Both matter. ODD doesn't replace TDD —<br/>it answers the questions TDD can't.
</div>

</div>

<!--
Engineers know TDD — use it as the anchor. The table reveals row by row. The key insight: TDD is about correctness in controlled environments. ODD is about understanding in chaotic ones. AI-generated code especially needs this — LLMs don't know your prod environment.
-->

