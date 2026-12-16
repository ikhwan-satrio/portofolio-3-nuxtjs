<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from 'vue';

type Cloud = {
  id: string;
  position: [number, number, number];
  scale: number;
};

type CloudGeneratorOptions = {
  xRange?: [number, number];
  yRange?: [number, number];
  zRange?: [number, number];
  scaleRange?: [number, number];
  minDistance?: number;
};

function randomInt(min: number, max: number): number {
  const low = Math.ceil(Math.min(min, max));
  const high = Math.floor(Math.max(min, max));
  return Math.floor(Math.random() * (high - low + 1)) + low;
}

function randomFloat(min: number, max: number): number {
  return Math.random() * (max - min) + min;
}

function randomVector3Int(
  xRange: [number, number] = [-7, 7],
  yRange: [number, number] = [-3, 3],
  zRange: [number, number] = [-5, 1]
): [number, number, number] {
  return [
    randomInt(xRange[0], xRange[1]),
    randomInt(yRange[0], yRange[1]),
    randomInt(zRange[0], zRange[1]),
  ];
}

function distance3D(
  a: [number, number, number],
  b: [number, number, number]
): number {
  return Math.hypot(a[0] - b[0], a[1] - b[1], a[2] - b[2]);
}

function createClouds(
  count = 16,
  options: CloudGeneratorOptions = {}
): Cloud[] {
  const {
    xRange = [-7, 7],
    yRange = [-3, 3],
    zRange = [-5, 1],
    scaleRange = [0.45, 1.05],
    minDistance = 2.2,
  } = options;

  const result: Cloud[] = [];
  const maxAttempts = count * 20;
  let attempts = 0;

  while (result.length < count && attempts < maxAttempts) {
    attempts++;
    const candidate = randomVector3Int(xRange, yRange, zRange);
    const isTooClose = result.some(
      existing => distance3D(existing.position, candidate) < minDistance
    );

    if (!isTooClose) {
      result.push({
        id: `cloud-${result.length + 1}`,
        position: candidate,
        scale: Number(randomFloat(scaleRange[0], scaleRange[1]).toFixed(2)),
      });
    }
  }

  return result;
}

const colorMode = useColorMode();

const isDark = computed(() => colorMode.value === 'dark');
const cloudColor = computed(() => (isDark.value ? '#5a4d73' : '#e1eaf0'));
const keyLight = computed(() => (isDark.value ? '#cdb7ef' : '#ffffff'));

const root = ref<HTMLElement | null>(null);
const isActive = ref(true);
const isNarrow = ref(false);
const prefersReducedMotion = ref(false);

let motionQuery: MediaQueryList | null = null;
let layoutQuery: MediaQueryList | null = null;
let visibilityObserver: IntersectionObserver | null = null;

const syncReducedMotion = (event?: MediaQueryListEvent) => {
  prefersReducedMotion.value = event ? event.matches : !!motionQuery?.matches;
};

const syncLayout = (event?: MediaQueryListEvent) => {
  isNarrow.value = event ? event.matches : !!layoutQuery?.matches;
};

const renderMode = computed<'always' | 'on-demand'>(() =>
  isActive.value && !prefersReducedMotion.value ? 'always' : 'on-demand'
);

const animateClouds = computed(
  () => isActive.value && !prefersReducedMotion.value
);

const clouds = ref<Cloud[]>(
  createClouds(16, {
    xRange: [-7, 7],
    yRange: [-3, 3],
    zRange: [-5, 1],
    scaleRange: [0.45, 1.05],
    minDistance: 2.2,
  })
);

const mobileClouds: Cloud[] = [
  { id: 'mobile-west', position: [-1.25, 2.95, -1.8], scale: 0.55 },
  { id: 'mobile-east', position: [1.35, 2.45, -1.1], scale: 0.64 },
  { id: 'mobile-low', position: [-0.45, -2.2, -0.3], scale: 0.42 },
  { id: 'mobile-far', position: [1.55, -1.2, -2.6], scale: 0.5 },
];

const sceneClouds = computed(() =>
  isNarrow.value ? mobileClouds : clouds.value
);

function regenerateClouds(count = 16, options: CloudGeneratorOptions = {}) {
  clouds.value = createClouds(count, options);
}

onMounted(() => {
  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
  syncReducedMotion();
  motionQuery.addEventListener('change', syncReducedMotion);

  layoutQuery = window.matchMedia('(max-width: 767px)');
  syncLayout();
  layoutQuery.addEventListener('change', syncLayout);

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
  layoutQuery?.removeEventListener('change', syncLayout);
  visibilityObserver?.disconnect();
});

defineExpose({
  clouds,
  regenerateClouds,
});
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
      <TresPerspectiveCamera
        :position="[0, 0, isNarrow ? 11.5 : 9]"
        :fov="isNarrow ? 44 : 42"
      />
      <TresAmbientLight :intensity="isDark ? 1.1 : 1.7" />
      <TresDirectionalLight
        :position="[4, 5, 6]"
        :color="keyLight"
        :intensity="isDark ? 1.5 : 2.2"
      />
      <SkyCloudCluster
        v-for="cloud in sceneClouds"
        :key="cloud.id"
        :position="cloud.position"
        :scale="cloud.scale"
        :color="cloudColor"
        :animate="animateClouds"
      />
    </TresCanvas>
  </div>
</template>
