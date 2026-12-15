<script setup lang="ts">
const { scrollToSection } = useSectionNavigation();

const showClouds = ref(false);
let cancelReveal: (() => void) | undefined;

onMounted(() => {
  const reveal = () => {
    showClouds.value = true;
  };

  if (typeof window.requestIdleCallback === 'function') {
    const id = window.requestIdleCallback(reveal, { timeout: 2200 });
    cancelReveal = () => window.cancelIdleCallback(id);
  } else {
    const id = window.setTimeout(reveal, 900);
    cancelReveal = () => clearTimeout(id);
  }
});

onBeforeUnmount(() => {
  cancelReveal?.();
});

const marquee = [
  'Fullstack',
  'Robotics',
  'TypeScript',
  'Nuxt',
  'Python',
  'NeoVim',
  'Open source',
  'Embedded',
];
</script>

<template>
  <section
    id="home"
    class="sky-wash relative flex min-h-svh w-full scroll-mt-16 flex-col overflow-x-clip pt-16"
  >
    <LazySkyClouds v-if="showClouds" />

    <div
      class="pointer-events-none absolute right-6 top-1/2 hidden -translate-y-1/2 lg:block"
    >
      <span
        class="vertical-rl font-mono text-[10px] uppercase tracking-[0.5em] text-muted-foreground"
      >
        Fullstack / Robotics / 2026
      </span>
    </div>

    <!-- Gunakan px-4 agar ada jarak aman di kiri-kanan tanpa memicu overflow -->
    <div
      class="relative z-10 mx-auto flex w-full max-w-[1440px] flex-1 flex-col justify-center px-4 py-12 sm:px-8 lg:py-24"
    >
      <div class="grid grid-cols-12 items-end gap-y-10 w-full">
        <div class="col-span-12 lg:col-span-9 min-w-0">
          <div class="flex items-center gap-4">
            <span class="h-px w-10 bg-brand shrink-0" />
            <span
              class="font-mono text-[10px] uppercase tracking-[0.3em] text-muted-foreground truncate"
            >
              Portfolio / 2026
            </span>
          </div>

          <!-- Perbaikan ukuran font di layar sangat kecil menggunakan ukuran statis aman + clamp -->
          <h1
            class="mt-6 font-display text-[clamp(2.75rem,11vw,13rem)] leading-[0.82] tracking-[-0.04em] break-words"
          >
            <span class="block">Ikhwan</span>
            <span class="block">Satrio<span class="text-brand">.</span></span>
          </h1>

          <div
            class="mt-8 flex flex-col gap-6 sm:flex-row sm:items-end sm:justify-between"
          >
            <p
              class="max-w-md font-display text-lg sm:text-2xl lg:text-3xl italic leading-tight text-muted-foreground"
            >
              Fullstack developer and robotics engineer crafting quiet,
              deliberate systems, from interfaces to machines.
            </p>

            <div class="flex flex-wrap items-center gap-3">
              <button
                type="button"
                class="group inline-flex items-center gap-3 border border-foreground bg-foreground px-5 sm:px-6 py-3 font-mono text-[11px] uppercase tracking-[0.2em] text-background transition-colors hover:bg-transparent hover:text-foreground"
                @click="scrollToSection('work')"
              >
                Selected work
                <span class="transition-transform group-hover:translate-x-1">
                  →
                </span>
              </button>
              <button
                type="button"
                class="inline-flex items-center border border-border px-5 py-3 font-mono text-[11px] uppercase tracking-[0.2em] text-foreground transition-colors hover:border-foreground sm:px-6"
                @click="scrollToSection('contact')"
              >
                Say hello
              </button>

              <a
                href="/documents/cv ikhwan satrio.pdf"
                class="group inline-flex items-center gap-3 border border-border px-5 sm:px-6 py-3 font-mono text-[11px] uppercase tracking-[0.2em] text-foreground transition-colors hover:border-foreground"
              >
                See my cv
              </a>
            </div>
          </div>
        </div>

        <div class="col-span-12 lg:col-span-3 lg:pl-8">
          <div class="ml-auto w-36 sm:w-48 lg:w-full lg:max-w-[220px]">
            <div class="relative">
              <div
                class="absolute -left-2 sm:-left-3 -top-2 sm:-top-3 h-full w-full border border-brand"
              />
              <ProgressiveImage
                src="/images/portrait.jpg"
                alt="Portrait of Ikhwan Satrio"
                :width="220"
                :height="275"
                eager
                img-class="grayscale hover:grayscale-0"
              />
            </div>
            <p
              class="mt-3 font-mono text-[9px] uppercase tracking-[0.24em] text-muted-foreground truncate"
            >
              Ikhwan Satrio / Indonesia
            </p>
          </div>
        </div>
      </div>
    </div>

    <div class="relative border-y border-border bg-background/60">
      <div
        class="mx-auto flex w-full max-w-[1440px] flex-wrap items-center gap-x-3 gap-y-2 px-4 py-3 font-mono text-[10px] uppercase tracking-[0.24em] text-muted-foreground sm:px-8"
      >
        <template v-for="(item, i) in marquee" :key="item">
          <span>{{ item }}</span>
          <span
            v-if="i < marquee.length - 1"
            class="text-brand"
            aria-hidden="true"
          >
            /
          </span>
        </template>
      </div>
    </div>

    <div
      class="relative mx-auto flex w-full max-w-[1440px] flex-col gap-3 px-4 py-5 font-mono text-[10px] uppercase tracking-[0.2em] text-muted-foreground sm:flex-row sm:items-center sm:justify-between sm:px-8"
    >
      <span class="flex items-center gap-2">
        <span class="h-1.5 w-1.5 rounded-full bg-brand" />
        Open for work
      </span>
      <span>Based in Indonesia / GMT+7</span>
      <span class="hidden sm:inline">Scroll ↓</span>
    </div>
  </section>
</template>
