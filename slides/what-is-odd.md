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

Intentionally instrument the code, as you write (or configure) it, then run it
and observe it's behavior.

<!--
I mentioned earlier that observability is a socio-technical exercise. It's a
practice.

If you're service is deployed, and the platform automatically instruments it and
makes some alerts/SLO's then you have a small measure of observability, but
you're not doing observability(period).

I'm not discouraging auto instrumentation when you have nothing. It's certainly
a great starting point for when you have nothing, and it's easy to accomplish.
But you cannot stay there. You have to move forward, you have to do
observability as a practice.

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
