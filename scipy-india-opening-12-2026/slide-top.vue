<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()
const show = computed(() => $frontmatter?.logo !== false)
</script>

<template>
  <div v-if="show" class="deck-lockup">
    <img src="/logos/scipy-india-mark.png" alt="" />
    <span>SciPy India 2026</span>
  </div>
</template>

<style scoped>
.deck-lockup {
  position: absolute;
  top: 16px;
  left: 34px;
  display: flex;
  align-items: center;
  gap: 8px;
  pointer-events: none;
}
.deck-lockup img {
  width: 24px;
  height: 24px;
}
.deck-lockup span {
  font-family: 'Lato', ui-sans-serif, system-ui, sans-serif;
  font-size: 0.9rem;
  color: #0f172a;
}
</style>
