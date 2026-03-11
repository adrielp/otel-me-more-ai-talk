---
theme: seriph
title: "OTel Me More: ODD in the AI Era"
author: Adriel Perkins
highlighter: shiki
transition: slide-left
aspectRatio: 16/9
canvasWidth: 980
fonts:
  sans: Inter
  mono: Fira Code
defaults:
  layout: default
layout: cover
---

# OTel Me More

## ODD in the AI Era

<div
  v-motion
  :initial="{ y: 30, opacity: 0 }"
  :enter="{ y: 0, opacity: 1, transition: { delay: 400, duration: 600 } }"
  class="mt-6 text-lg opacity-70"
>
Understanding systems <em>before</em> production — especially when AI is writing the code
</div>

**Adriel Perkins**

<!--
Love seeing all the observability talks over the last couple days.

We're entering an era where AI writes code, but nobody has figured
out how to verify that code behaves correctly in production. The answer isn't
more tests — it's observability baked in from the start. Pause here, let the
title land.

WARNING: This talk will have some hot takes, and bold statements. It also isn't
all encompassing. There's so much more here that I'm not going to talk about
with regards to observability.

-->

---
src: ./slides/cover.md
---
---
src: ./slides/what-is-odd.md
---
---
src: ./slides/inner-loop.md
---
---
src: ./slides/business-value.md
---
---
src: ./slides/conclusion.md
---
