<script setup lang="ts">
import { computed } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

// One person icon per attendee, coloured by group. Icons pop in group by group.
const props = defineProps<{ groups: { label: string; count: number; color: string }[]; cols?: number }>()
const active = useIsSlideActive()
const { isPrintMode } = useNav()
const go = computed(() => active.value || isPrintMode.value)
const people = computed(() => props.groups.flatMap((g, gi) => Array.from({ length: g.count }, () => ({ color: g.color, gi }))))
</script>

<template>
  <div class="waffle" :class="{ go, print: isPrintMode }" :style="{ gridTemplateColumns: `repeat(${cols ?? 18}, 1fr)` }">
    <span
      v-for="(p, i) in people"
      :key="i"
      class="i-material-symbols-person-rounded"
      :style="{ color: p.color, animationDelay: `${p.gi * 260 + (i % 18) * 12 + 150}ms` }"
    />
  </div>
</template>

<style>
.waffle { display: grid; gap: 0.1rem 0; font-size: 1.55rem; line-height: 1; }
.waffle span { opacity: 0; transform: scale(0.3); }
.waffle.go span { animation: waffle-in 0.35s cubic-bezier(0.3, 1.6, 0.5, 1) forwards; }
.waffle.print span { animation: none; opacity: 1; transform: none; }
@keyframes waffle-in { to { opacity: 1; transform: none; } }
@media (prefers-reduced-motion: reduce) { .waffle span { opacity: 1; transform: none; } }
</style>
