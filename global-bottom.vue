<!-- global-bottom.vue — persistent slide-number footer -->
<template>
  <footer
    v-if="!['cover', 'intro', 'section', 'end'].includes($nav.currentLayout)"
    class="absolute bottom-4 right-6 text-xs opacity-40 font-mono"
  >
    {{ $nav.currentPage }} / {{ $nav.total }}
  </footer>
</template>
