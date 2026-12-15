<script setup lang="ts">
withDefaults(
  defineProps<{
    src: string;
    alt: string;
    width: number;
    height: number;
    imgClass?: string;
    eager?: boolean;
    quality?: number;
  }>(),
  {
    imgClass: '',
    eager: false,
    quality: 80,
  }
);

const loaded = ref(false);
let revealTimer: ReturnType<typeof setTimeout> | undefined;

function handleLoad() {
  clearTimeout(revealTimer);
  revealTimer = setTimeout(() => {
    requestAnimationFrame(() => {
      loaded.value = true;
    });
  }, 220);
}

onBeforeUnmount(() => {
  clearTimeout(revealTimer);
});
</script>

<template>
  <div
    class="relative overflow-hidden bg-muted"
    :style="{ aspectRatio: `${width} / ${height}` }"
  >
    <NuxtImg
      :src="src"
      :alt="alt"
      :width="width"
      :height="height"
      :quality="quality"
      :preload="eager"
      format="webp"
      :loading="eager ? 'eager' : 'lazy'"
      decoding="async"
      class="h-full w-full object-cover transition-[filter,transform] duration-700 ease-out"
      :class="[
        imgClass,
        loaded ? 'scale-100 blur-[0px]' : 'scale-105 blur-lg',
      ]"
      @load="handleLoad"
    />
  </div>
</template>
