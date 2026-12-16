<script setup lang="ts">
import { useNav } from '@slidev/client'

// The room seen from behind. step 1: hands go up in a wave. step 2: the hands wave hello.
// Who raises a hand is only for looks, it isn't based on registrations.
defineProps<{ step: number }>()
const { isPrintMode } = useNav()

const rows = [
  { y: 128, scale: 0.84, n: 13, seated: [2, 6, 10], colors: ['#b5cfe2', '#f9c3a0'] },
  { y: 200, scale: 1.04, n: 11, seated: [1, 5, 9], colors: ['#5f9ac4', '#f28c4e'] },
  { y: 288, scale: 1.34, n: 8, seated: [3, 6], colors: ['#005994', '#e8590c'] },
]
const people = rows.flatMap((r, ri) => Array.from({ length: r.n }, (_, i) => {
  const x = ((i + 0.5) / r.n) * 980 + Math.sin(i * 5 + ri * 2) * 6
  return {
    x,
    y: r.y + Math.sin(i * 3 + ri) * 5,
    scale: r.scale,
    flip: i < r.n / 2 ? 1 : -1, // arms point to the middle, so neighbours don't tangle
    tilt: Math.sin(i * 7 + ri) * 5,
    up: !r.seated.includes(i),
    colors: r.colors,
    delay: Math.round(x * 0.9 + ((i * 37 + ri * 53) % 5) * 45),
  }
}))
</script>

<template>
  <svg
    class="hands" :class="{ raised: step >= 1, hello: step >= 2, print: isPrintMode }"
    viewBox="0 0 980 360" role="img" aria-label="A room full of people seen from behind, most of them raising a hand"
  >
    <g
      v-for="(p, i) in people" :key="i" class="one" :class="{ up: p.up }"
      :transform="`translate(${p.x} ${p.y}) scale(${p.scale * p.flip} ${p.scale})`"
      :style="{ '--rest': p.colors[0], '--on': p.colors[1], '--d': `${p.delay}ms`, '--tilt': `${p.tilt}deg` }"
    >
      <g v-if="p.up" class="arm">
        <g class="sway">
          <path class="limb edge" d="M27 40 L33 -48" />
          <path class="limb" d="M27 40 L33 -48" />
          <path class="fingers" d="M27 -60 L23 -75 M31.5 -62 L30 -81 M36.5 -62 L37.5 -80 M41 -59 L45 -73 M27 -52 L17 -60" />
          <circle cx="34" cy="-56" r="10" />
        </g>
      </g>
      <path class="body" d="M-38 170 V48 Q-38 24 -14 22 H14 Q38 24 38 48 V170 Z" />
      <circle class="head" cx="0" cy="0" r="20" />
    </g>
  </svg>
</template>

<style>
.hands { position: absolute; left: 0; bottom: 0; width: 100%; height: auto; display: block; }
.hands .one { color: var(--rest); fill: currentColor; transition: color 0.3s; }
.hands .body, .hands .head { stroke: #fff; stroke-width: 2.5; }
.hands .limb { fill: none; stroke: currentColor; stroke-width: 15; stroke-linecap: round; }
.hands .limb.edge { stroke: #fff; stroke-width: 20; }
.hands .fingers { fill: none; stroke: currentColor; stroke-width: 5.5; stroke-linecap: round; }
.hands .arm { opacity: 0; transform: translateY(112px); transition: transform 0.5s cubic-bezier(0.3, 1.5, 0.5, 1), opacity 0.1s; }
.hands .sway { transform-origin: 27px 40px; transform: rotate(var(--tilt)); }
.hands.raised .one.up { color: var(--on); transition-delay: var(--d); }
.hands.raised .arm { opacity: 1; transform: none; transition-delay: var(--d); }
.hands.hello .sway { animation: hands-hello 0.45s ease-in-out var(--d) 8 alternate; }
.hands.print * { transition: none !important; animation: none !important; }
@keyframes hands-hello { from { transform: rotate(-9deg); } to { transform: rotate(13deg); } }
</style>
