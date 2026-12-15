<script setup lang="ts">
import type { NuxtError } from '#app';

defineProps<{ error: NuxtError }>();

const route = useRoute();
const handleError = () => clearError({ redirect: '/' });
</script>

<template>
  <div
    class="z-40 flex gap-2 flex-col items-center justify-center min-h-svh text-center px-4 bg-background"
  >
    <div v-if="error?.status === 404">
      <h1 class="text-7xl block font-display font-extrabold text-brand mb-2">
        404
      </h1>
      <p class="text-2xl font-semibold text-brand mb-2">
        Dude, there's no page {{ route.path }}
      </p>
    </div>

    <div v-else>
      <h1 class="text-7xl font-display font-extrabold text-destructive mb-2">
        {{ error?.status }}
      </h1>
      <p class="text-2xl font-semibold text-foreground mb-2">Oh no...</p>
      <p class="text-muted-foreground mb-6">{{ error?.message }}</p>
    </div>

    <div class="flex gap-2 flex-wrap">
      <button
        class="group inline-flex items-center gap-3 border border-foreground bg-foreground px-5 sm:px-6 py-3 font-mono text-[11px] uppercase tracking-[0.2em] text-background transition-colors hover:bg-transparent hover:text-foreground"
        @click="handleError"
      >
        Go back bro...
      </button>

      <a
        href="mailto:ikwansatria3974@gmail.com"
        class="group inline-flex items-center gap-3 border border-destructive bg-destructive px-5 sm:px-6 py-3 font-mono text-[11px] uppercase tracking-[0.2em] text-background transition-colors hover:bg-transparent hover:text-destructive"
      >
        If it get worse call me
      </a>
    </div>
  </div>
</template>
