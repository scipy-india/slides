<template>
  <svg class="orbit" viewBox="0 0 400 400" aria-hidden="true">
    <circle cx="200" cy="200" r="186" fill="none" stroke="#cbd5e1" stroke-width="2" stroke-dasharray="2 9" stroke-linecap="round" />
    <g class="spin">
      <circle cx="200" cy="14" r="7" fill="#005994" />
      <circle cx="386" cy="200" r="5" fill="#0066cc" opacity="0.7" />
      <circle cx="68" cy="332" r="4" fill="#005994" opacity="0.5" />
    </g>
  </svg>
</template>

<style scoped>
.orbit { position: absolute; inset: 0; width: 100%; height: 100%; }
.spin { transform-origin: 200px 200px; animation: spin 60s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
</style>
