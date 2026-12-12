<script setup lang="ts">
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'

const { $frontmatter } = useSlideContext()
const show = computed(() => $frontmatter?.logo !== false)
</script>

<template>
  <img
    v-if="show"
    src="/logos/scipy-india-lockup.png"
    alt="SciPy India 2026"
    class="deck-lockup"
  />
</template>

<style scoped>
.deck-lockup {
  position: absolute;
  left: 34px;
  bottom: 20px;
  height: 30px;
  width: auto;
  pointer-events: none;
}
</style>
