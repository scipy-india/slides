<script setup lang="ts">
import { computed } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

// Children with `.st` fade in one after another when the slide opens.
const active = useIsSlideActive()
const { isPrintMode } = useNav()
const go = computed(() => active.value || isPrintMode.value)
</script>

<template>
  <div class="stagger" :class="{ go, print: isPrintMode }">
    <slot />
  </div>
</template>

<style>
.stagger .st {
  opacity: 0;
  transform: translateY(10px);
}
.stagger.go .st {
  animation: st-in 0.5s cubic-bezier(0.2, 0.7, 0.2, 1) forwards;
  animation-delay: calc(var(--i, 0) * 70ms + 150ms);
}
.stagger.print .st {
  animation: none;
  opacity: 1;
  transform: none;
}
@keyframes st-in {
  to { opacity: 1; transform: none; }
}
@media (prefers-reduced-motion: reduce) {
  .stagger .st { opacity: 1; transform: none; }
}
</style>
