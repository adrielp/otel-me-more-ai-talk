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
Understanding systems <em>before</em> production — even when AI is writing the code
</div>

**Adriel Perkins**

<!--
Open strong. We're entering an era where AI writes code, but nobody has figured
out how to verify that code behaves correctly in production. The answer isn't
more tests — it's observability baked in from the start. Pause here, let the
title land.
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
src: ./slides/harness-patterns.md
---
---
src: ./slides/business-value.md
---
---
src: ./slides/conclusion.md
---
