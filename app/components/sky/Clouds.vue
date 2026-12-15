<script setup lang="ts">
type Cloud = {
  id: string;
  position: [number, number, number];
  scale: number;
};

const colorMode = useColorMode();

const isDark = computed(() => colorMode.value === 'dark');
const cloudColor = computed(() => (isDark.value ? '#5a4d73' : '#e1eaf0'));
const keyLight = computed(() => (isDark.value ? '#cdb7ef' : '#ffffff'));

const root = ref<HTMLElement | null>(null);
const isActive = ref(true);
const prefersReducedMotion = ref(false);

let motionQuery: MediaQueryList | null = null;
let visibilityObserver: IntersectionObserver | null = null;

const syncReducedMotion = (event?: MediaQueryListEvent) => {
  prefersReducedMotion.value = event ? event.matches : !!motionQuery?.matches;
};

const renderMode = computed<'always' | 'on-demand'>(() =>
  isActive.value && !prefersReducedMotion.value ? 'always' : 'on-demand'
);

const animateClouds = computed(
  () => isActive.value && !prefersReducedMotion.value
);

onMounted(() => {
  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
  syncReducedMotion();
  motionQuery.addEventListener('change', syncReducedMotion);

  if (!root.value) return;

  visibilityObserver = new IntersectionObserver(
    ([entry]) => {
      isActive.value = entry?.isIntersecting ?? false;
    },
    { rootMargin: '120px' }
  );
  visibilityObserver.observe(root.value);
});

onBeforeUnmount(() => {
  motionQuery?.removeEventListener('change', syncReducedMotion);
  visibilityObserver?.disconnect();
});

const clouds: Cloud[] = [
  {
    id: 'west',
    position: [-2.75, 2.2, -1.6],
    scale: 0.8,
  },
  {
    id: 'east',
    position: [2.9, 1.7, -1.1],
    scale: 0.9,
  },
  {
    id: 'low',
    position: [-1.4, -2.35, -0.2],
    scale: 0.5,
  },
  {
    id: 'far',
    position: [4.1, -1.3, -2.8],
    scale: 0.65,
  },
];
</script>

<template>
  <div
    ref="root"
    class="pointer-events-none absolute inset-0 z-0 overflow-hidden opacity-65 dark:opacity-50 [mask-image:linear-gradient(to_bottom,black_0%,black_58%,transparent_94%)]"
    aria-hidden="true"
  >
    <TresCanvas
      class="h-full w-full"
      :alpha="true"
      :clear-alpha="0"
      :antialias="false"
      :dpr="[1, 1.5]"
      :render-mode="renderMode"
    >
      <TresPerspectiveCamera :position="[0, 0, 9]" :fov="42" />
      <TresAmbientLight :intensity="isDark ? 1.1 : 1.7" />
      <TresDirectionalLight
        :position="[4, 5, 6]"
        :color="keyLight"
        :intensity="isDark ? 1.5 : 2.2"
      />
      <SkyCloudCluster
        v-for="cloud in clouds"
        :key="cloud.id"
        :position="cloud.position"
        :scale="cloud.scale"
        :color="cloudColor"
        :animate="animateClouds"
      />
    </TresCanvas>
  </div>
</template>
