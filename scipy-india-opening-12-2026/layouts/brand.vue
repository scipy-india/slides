<template>
  <div class="slidev-layout brand-slide">
    <div class="brand-inner">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.brand-inner {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0 2.6rem;
}
</style>
