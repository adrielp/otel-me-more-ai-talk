---
layout: quote
---


"If you can't observe it, you don't understand it." 

        — Rudolph E. Kálmán, control theory, 1960

<!--

Rudolph E. Kálmán, creator of modern control theory said the following
statement:

> https://www.allaboutcircuits.com/news/rudolf-kalman-the-creator-of-kalman-filters-modern-control-theory/

Observability goes back over 60 years.
-->

---
layout: statement
---

<span v-mark.strike-through>Understanding the state of your systems by their outputs.</span>

<div v-after class="mt-4 text-3xl font-bold text-yellow-300">
telemetry + analysis = observability
</div>

<!--
The definition that he proposed basically of observability was this.

[click] But the industry, after a lot of learning's as started to redefine it:

observability is really telemetry plus analysis.

observability, by the definition, is a socio-technical practice.

You have technological aspects evolving alongside social; human aspects.
-->
---
layout: statement
---

<div class="mt-4 text-3xl font-bold ">
Observability IS a practice!
</div>

---
layout: center
---

<img src="/img/olly-across-sdlc.png" class="mx-auto max-h-[80%] max-w-[90%] object-contain" />

<!--
This can be applied across the hold SDLC. Really observability is a practice
that underpins, sets the foundation of all of software development.

Yes, this purposefully looks like DORA the explorer, because the DORA 4, the
DORA 5th and all the DORA capabilities are analysese of telemetry. Therefore,
DORA is really a pattern for observability in the context of the SDLC.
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
layout: statement
---

# "Testing in production is inevitable."

<div class="mt-8 text-2xl">
Therefore, we must build (and configure) systems that are <v-mark.underline class="text-yellow-300">understood before production.</v-mark.underline>
</div>

<!--
But at some point, you have to test in prod.

Because no matter what you do, no matter how much effort you put up front,
something in production will occur that wasn't tested for.

Raise your hand if you've ever seen something break after it having passed all
it's tests.

That's because testing tells you what you expect. Observability tells you what
behaviors occurred and you can use it to find the known-knowns, the
known-unknowns, and most importantly, the unknown-unknowns.
-->
