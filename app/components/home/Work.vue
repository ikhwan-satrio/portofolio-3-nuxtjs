<script setup lang="ts">
import { ref, computed } from 'vue';

const { scrollToSection } = useSectionNavigation();

const categoryList = [
  { id: 'all', name: 'All' },
  { id: 'web', name: 'Web' },
  { id: 'mobile', name: 'Mobile' },
  { id: 'ui', name: 'UI/UX' },
  { id: 'opensource', name: 'Open source' },
];

const categoryLabels: Record<string, string> = {
  web: 'Web',
  mobile: 'Mobile',
  ui: 'UI/UX',
  opensource: 'Open source',
};

type Project = {
  title: string;
  role: string;
  roleDescription: string;
  description: string;
  category: string;
  technologies: string[];
  githubUrl?: string;
  demoUrl?: string;
  status: 'completed' | 'in-progress';
  pinned?: boolean;
};

const projects: Project[] = [
  {
    title: 'Penna',
    role: 'Desktop App Developer',
    roleDescription:
      'I owned the desktop app from the Nuxt interface to the Tauri layer: markdown editing, local file handling, and a focused writing flow.',
    description:
      'Markdown note-taking app built with Tauri and Nuxt, with local files and a calm writing surface.',
    category: 'opensource',
    technologies: ['Tauri v2', 'Nuxt 4', 'TypeScript', 'Tailwind CSS'],
    githubUrl: 'https://github.com/ikhwan-satrio/penna',
    status: 'completed',
    pinned: true,
  },
  {
    title: 'TeddyPicker',
    role: 'Cross-Platform Desktop Dev',
    roleDescription:
      'I built the Svelte and Tauri desktop client, including file operations, theme support, and the extension hooks used by plugins.',
    description:
      'Fast, cross-platform desktop file manager with an extension system for themes and functional plugins.',
    category: 'opensource',
    technologies: ['Svelte 5', 'Tauri v2', 'Rust', 'Tailwind CSS'],
    githubUrl: 'https://github.com/ikhwan-satrio/teddypicker',
    status: 'completed',
    pinned: true,
  },
  {
    title: 'MyUangGwe',
    role: 'Full-Stack Developer',
    roleDescription:
      'I owned the product end to end: the Nuxt interface, GraphQL API, Drizzle schema, Turso persistence, authentication, and deployment.',
    description:
      'Free, no-ad, multi-currency personal and collaborative finance tracker with multi-wallet, budgets, recurring transactions, and financial goals.',
    category: 'web',
    technologies: ['Nuxt 4', 'TypeScript', 'Drizzle ORM', 'Turso', 'GraphQL'],
    githubUrl: 'https://github.com/ikhwan-satrio/myuanggwe-nuxt',
    demoUrl: 'https://myuanggwe.vercel.app',
    status: 'completed',
    pinned: true,
  },
  {
    title: 'Gibterm',
    role: 'Desktop & Systems Dev',
    roleDescription:
      'I built the desktop terminal shell: Tauri commands, multi-tab PTY sessions, file explorer, and git actions.',
    description:
      'Desktop terminal emulator with multi-tab PTY support, built-in file explorer, and git operations.',
    category: 'opensource',
    technologies: ['Svelte 5', 'Tauri v2', 'Rust', 'xterm.js'],
    githubUrl: 'https://github.com/ikhwan-satrio/gibterm',
    status: 'completed',
  },
  {
    title: 'MyUangGwe Mobile',
    role: 'Mobile Developer',
    roleDescription:
      'I built the Expo and React Native companion, connecting the mobile screens to the MyUangGwe API for Android and iOS.',
    description:
      'Mobile companion app for the MyUangGwe finance tracker, built with Expo for Android and iOS.',
    category: 'mobile',
    technologies: ['Expo', 'React Native', 'TypeScript', 'Tailwind CSS'],
    githubUrl: 'https://github.com/ikhwan-satrio/myuanggwe-mobile',
    status: 'in-progress',
  },
  {
    title: 'Lenovo Vantage for Linux',
    role: 'Linux Utility Developer',
    roleDescription:
      'I built the Tauri and Svelte utility, Linux system integrations, and the settings interface.',
    description:
      'Lenovo Vantage for Linux, covering hardware controls and a native-feeling settings UI.',
    category: 'opensource',
    technologies: ['Svelte', 'Tauri', 'Rust', 'Tailwind CSS'],
    githubUrl: 'https://github.com/ikhwan-satrio/linux_vantage',
    status: 'completed',
  },
  {
    title: 'Telegram TikTok Bot',
    role: 'Backend & Bot Developer',
    roleDescription:
      'I built the Deno webhook service, TikTok download pipeline, and Telegram response flow.',
    description:
      'Telegram bot that downloads TikTok videos without a watermark.',
    category: 'opensource',
    technologies: ['TypeScript', 'Deno', 'WebHook'],
    githubUrl: 'https://github.com/ikhwan-satrio/deno_telegrambot',
    status: 'completed',
  },
];

const selectedCategory = ref('all');

const pad = (value: number) => String(value).padStart(2, '0');

const orderedProjects = computed(() =>
  [...projects].sort(
    (a, b) => Number(Boolean(b.pinned)) - Number(Boolean(a.pinned))
  )
);

const openSourceCount = projects.filter(
  project => project.category === 'opensource'
).length;
const ongoingCount = projects.filter(
  project => project.status !== 'completed'
).length;

const categories = computed(() =>
  categoryList
    .map(category => ({
      ...category,
      count:
        category.id === 'all'
          ? projects.length
          : projects.filter(project => project.category === category.id).length,
    }))
    .filter(category => category.id === 'all' || category.count > 0)
);

const filteredProjects = computed(() =>
  selectedCategory.value === 'all'
    ? orderedProjects.value
    : orderedProjects.value.filter(
        project => project.category === selectedCategory.value
      )
);
</script>

<template>
  <section
    id="work"
    class="flex w-full scroll-mt-16 flex-col overflow-x-clip border-b border-border"
  >
    <section class="relative overflow-hidden border-b border-border pt-16">
      <div
        class="relative mx-auto flex w-full max-w-[1440px] flex-col justify-center px-4 py-16 sm:px-8 sm:py-28"
      >
        <div
          class="mt-8 flex flex-col justify-between gap-10 lg:flex-row lg:items-end"
        >
          <h2
            class="w-full break-words font-display text-[clamp(2.75rem,10vw,10rem)] leading-[0.82] tracking-[-0.04em] lg:w-2/3"
          >
            Selected<br />
            <span class="text-brand">work</span>
          </h2>

          <div class="flex w-full shrink-0 flex-col gap-6 lg:w-1/3">
            <p
              class="max-w-sm break-words text-xs leading-relaxed text-muted-foreground sm:text-sm"
            >
              Projects I've built across web, desktop, mobile, and open source,
              using modern, dependable tools.
            </p>

            <dl
              class="grid grid-cols-3 gap-4 border-t border-border pt-4 font-mono text-[9px] uppercase tracking-[0.18em] text-muted-foreground"
            >
              <div>
                <dt>Projects</dt>
                <dd
                  class="mt-1 font-display text-xl text-foreground sm:text-2xl"
                >
                  {{ pad(projects.length) }}
                </dd>
              </div>
              <div>
                <dt>Open source</dt>
                <dd
                  class="mt-1 font-display text-xl text-foreground sm:text-2xl"
                >
                  {{ pad(openSourceCount) }}
                </dd>
              </div>
              <div>
                <dt>Ongoing</dt>
                <dd
                  class="mt-1 font-display text-xl text-foreground sm:text-2xl"
                >
                  {{ pad(ongoingCount) }}
                </dd>
              </div>
            </dl>
          </div>
        </div>
      </div>
    </section>

    <section class="mx-auto w-full max-w-[1440px] px-4 sm:px-8">
      <div
        class="sticky top-16 z-30 -mx-4 border-b border-border bg-background px-4 sm:-mx-8 sm:px-8"
      >
        <div
          class="flex items-center gap-6 overflow-x-auto py-4 [scrollbar-width:none] [&::-webkit-scrollbar]:hidden"
        >
          <span
            class="shrink-0 font-mono text-[9px] uppercase tracking-[0.2em] text-muted-foreground"
          >
            Filter
          </span>
          <button
            v-for="category in categories"
            :key="category.id"
            type="button"
            class="group relative shrink-0 py-1 font-mono text-[10px] uppercase tracking-[0.16em] transition-colors"
            :class="
              selectedCategory === category.id
                ? 'text-foreground'
                : 'text-muted-foreground hover:text-foreground'
            "
            @click="selectedCategory = category.id"
          >
            {{ category.name }}
            <sup class="ml-0.5 text-[8px] text-muted-foreground">
              {{ pad(category.count) }}
            </sup>
            <span
              class="absolute -bottom-[17px] left-0 h-px w-full origin-left bg-brand transition-transform duration-300"
              :class="
                selectedCategory === category.id
                  ? 'scale-x-100'
                  : 'scale-x-0 group-hover:scale-x-100'
              "
            />
          </button>
        </div>
      </div>

      <div class="flex flex-col border-b border-border">
        <article
          v-for="project in filteredProjects"
          :key="project.title"
          class="group border-b border-border py-8 last:border-0 sm:py-10"
        >
          <div
            class="grid gap-6 md:grid-cols-[minmax(0,1fr)_minmax(220px,300px)] md:gap-10"
          >
            <div class="min-w-0">
              <div
                class="flex flex-wrap items-center gap-x-3 gap-y-2 font-mono text-[9px] uppercase tracking-[0.18em] text-muted-foreground"
              >
                <span>{{ categoryLabels[project.category] }}</span>
                <span v-if="project.pinned" class="text-brand">Pinned</span>
                <span
                  class="inline-flex items-center gap-1.5"
                  :class="
                    project.status === 'completed'
                      ? 'text-muted-foreground'
                      : 'text-brand'
                  "
                >
                  <span
                    class="h-1 w-1 shrink-0 rounded-full"
                    :class="
                      project.status === 'completed'
                        ? 'bg-muted-foreground'
                        : 'bg-brand'
                    "
                  />
                  {{ project.status }}
                </span>
              </div>

              <h3
                class="mt-3 break-words font-display text-3xl leading-[0.95] transition-colors group-hover:text-brand sm:text-4xl"
              >
                <a
                  v-if="project.demoUrl"
                  :href="project.demoUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  {{ project.title }}
                </a>
                <a
                  v-else-if="project.githubUrl"
                  :href="project.githubUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                >
                  {{ project.title }}
                </a>
                <span v-else>{{ project.title }}</span>
              </h3>

              <p
                class="mt-3 max-w-2xl break-words text-xs leading-relaxed text-muted-foreground sm:text-sm"
              >
                {{ project.description }}
              </p>

              <div
                class="mt-5 flex flex-wrap items-center gap-x-5 gap-y-2 font-mono text-[10px] uppercase tracking-[0.16em]"
              >
                <a
                  v-if="project.demoUrl"
                  :href="project.demoUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-brand transition-opacity hover:opacity-70"
                >
                  Live
                </a>
                <a
                  v-if="project.githubUrl"
                  :href="project.githubUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-muted-foreground transition-colors hover:text-foreground"
                >
                  Code
                </a>
              </div>
            </div>

            <div
              class="min-w-0 border-t border-border pt-5 md:border-l md:border-t-0 md:pl-6 md:pt-0"
            >
              <p
                class="font-mono text-[9px] uppercase tracking-[0.18em] text-brand"
              >
                Role
              </p>
              <p class="mt-2 font-display text-lg leading-tight">
                {{ project.role }}
              </p>
              <p class="mt-2 text-sm leading-relaxed text-muted-foreground">
                {{ project.roleDescription }}
              </p>

              <p
                class="mt-5 font-mono text-[9px] uppercase tracking-[0.18em] text-muted-foreground"
              >
                Stack
              </p>
              <ul
                class="mt-2 flex flex-wrap gap-x-3 gap-y-1 font-mono text-[10px] uppercase tracking-[0.12em] text-muted-foreground"
              >
                <li v-for="tech in project.technologies" :key="tech">
                  {{ tech }}
                </li>
              </ul>
            </div>
          </div>
        </article>

        <div
          v-if="filteredProjects.length === 0"
          class="py-24 text-center font-mono text-[11px] uppercase tracking-[0.2em] text-muted-foreground"
        >
          Nothing here yet.
        </div>
      </div>
    </section>

    <section class="border-t border-border">
      <button
        type="button"
        class="group mx-auto flex w-full max-w-[1440px] flex-col gap-8 px-4 py-16 text-left sm:px-8 sm:py-28"
        @click="scrollToSection('contact')"
      >
        <div
          class="flex min-w-0 flex-col gap-6 lg:flex-row lg:items-end lg:justify-between"
        >
          <h2
            class="break-words font-display text-[clamp(2.25rem,7vw,7rem)] leading-[0.85] tracking-[-0.03em]"
          >
            Have something<br />
            <span>in mind?</span>
          </h2>
          <span
            class="inline-flex shrink-0 items-center justify-center border border-border px-6 py-3 font-mono text-[11px] uppercase tracking-[0.2em] transition-colors group-hover:border-foreground group-hover:bg-foreground group-hover:text-background"
          >
            Let's talk
          </span>
        </div>
      </button>
    </section>
  </section>
</template>
