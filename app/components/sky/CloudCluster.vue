<script setup lang="ts">
type Vector3 = [number, number, number];

const props = withDefaults(
  defineProps<{
    position: Vector3;
    color: string;
    scale?: number;
    animate?: boolean;
  }>(),
  {
    scale: 1,
    animate: true,
  }
);

const group = shallowRef<{
  position: { x: number; y: number; z: number };
} | null>(null);

const phase = props.position[0] * 1.9 + props.position[1] * 1.1;
const speed = 0.075 + props.scale * 0.035;
const driftX = 0.16 + props.scale * 0.12;
const driftY = 0.04 + props.scale * 0.04;

const reset = () => {
  if (!group.value) return;
  group.value.position.x = props.position[0];
  group.value.position.y = props.position[1];
  group.value.position.z = props.position[2];
};

watch(
  () => props.animate,
  animate => {
    if (!animate) reset();
  }
);

const { onBeforeRender } = useLoop();

onBeforeRender(({ elapsed }) => {
  if (!props.animate || !group.value) return;

  const t = elapsed * speed + phase;
  group.value.position.x = props.position[0] + Math.sin(t) * driftX;
  group.value.position.y = props.position[1] + Math.cos(t * 0.78) * driftY;
  group.value.position.z = props.position[2] + Math.sin(t * 0.6) * 0.04;
});

const blobs: { position: Vector3; scale: Vector3 }[] = [
  { position: [0, 0, 0], scale: [1, 0.72, 0.74] },
  { position: [0.92, -0.02, 0.08], scale: [0.68, 0.54, 0.58] },
  { position: [-0.88, -0.05, -0.06], scale: [0.62, 0.5, 0.54] },
  { position: [0.44, 0.36, 0.04], scale: [0.54, 0.48, 0.5] },
  { position: [-0.38, 0.3, -0.04], scale: [0.5, 0.44, 0.46] },
  { position: [1.42, -0.12, -0.18], scale: [0.4, 0.32, 0.36] },
  { position: [-1.36, -0.14, -0.2], scale: [0.38, 0.3, 0.34] },
];
</script>

<template>
  <TresGroup ref="group" :position="props.position" :scale="props.scale">
    <TresMesh
      v-for="(blob, index) in blobs"
      :key="index"
      :position="blob.position"
      :scale="blob.scale"
    >
      <TresSphereGeometry :args="[1, 10, 7]" />
      <TresMeshStandardMaterial
        :color="props.color"
        :roughness="0.95"
        :metalness="0"
        :flat-shading="true"
      />
    </TresMesh>
  </TresGroup>
</template>
