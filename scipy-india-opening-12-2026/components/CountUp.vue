<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'
import { useIsSlideActive, useNav } from '@slidev/client'

const props = defineProps<{ to: number; duration?: number; delay?: number }>()
const active = useIsSlideActive()
const { isPrintMode } = useNav()
const value = ref(props.to)
let raf = 0

function run() {
  if (isPrintMode.value) { value.value = props.to; return }
  cancelAnimationFrame(raf)
  value.value = 0
  const dur = props.duration ?? 1100
  const start = performance.now() + (props.delay ?? 0)
  const tick = (now: number) => {
    const t = Math.min(1, Math.max(0, (now - start) / dur))
    value.value = Math.round(props.to * (1 - Math.pow(1 - t, 3)))
    if (t < 1) raf = requestAnimationFrame(tick)
  }
  raf = requestAnimationFrame(tick)
}

onMounted(() => { if (active.value) run() })
watch(active, (on) => { if (on) run() })
</script>

<template>
  <span class="tabular-nums">{{ value }}</span>
</template>
