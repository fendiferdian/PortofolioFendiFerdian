<script setup>
defineProps({
  items: { type: Array, required: true },
  compact: { type: Boolean, default: false },
})
</script>

<template>
  <ul class="flex flex-wrap gap-2" aria-label="Teknologi">
    <li
      v-for="item in items"
      :key="item"
      class="rounded-md border border-line bg-panel font-mono text-muted"
      :class="compact ? 'px-2 py-1 text-xs' : 'px-3 py-1.5 text-sm'"
    >{{ item }}</li>
  </ul>
</template>
