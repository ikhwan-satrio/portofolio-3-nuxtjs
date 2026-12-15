<script setup lang="ts">
import logo from '~/assets/images/profile.png';

type NavLink =
  | { to: string; label: string; index: string }
  | { id: string; label: string; index: string };

const NuxtLink = resolveComponent('NuxtLink');
const isOpen = ref(false);
const route = useRoute();
const menuRef = ref<HTMLElement | null>(null);
const { activeSection, scrollToSection } = useSectionNavigation();

const links: NavLink[] = [
  { id: 'home', label: 'Home', index: '01' },
  { id: 'about', label: 'About', index: '02' },
  { id: 'work', label: 'Work', index: '03' },
  { id: 'contact', label: 'Contact', index: '04' },
  { to: '/blogs', label: 'Journal', index: '05' },
];

function isActive(link: NavLink) {
  if ('to' in link) {
    return route.path === link.to || route.path.startsWith(`${link.to}/`);
  }
  return route.path === '/' && activeSection.value === link.id;
}

function handleNav(link: NavLink) {
  if ('id' in link) {
    scrollToSection(link.id);
    isOpen.value = false;
  }
}

function handleClickOutside(event: MouseEvent) {
  if (menuRef.value && !menuRef.value.contains(event.target as Node)) {
    isOpen.value = false;
  }
}

watch(
  () => route.fullPath,
  () => {
    isOpen.value = false;
  }
);

onMounted(() => {
  document.addEventListener('click', handleClickOutside);
});

onBeforeUnmount(() => {
  document.removeEventListener('click', handleClickOutside);
});
</script>

<template>
  <div
    ref="menuRef"
    class="fixed inset-x-0 top-0 z-50 w-full overflow-x-clip border-b border-border/70 bg-background/90 backdrop-blur-xl"
    @keydown.esc="isOpen = false"
  >
    <div
      class="mx-auto flex h-16 w-full max-w-[1440px] items-center justify-between gap-4 px-4 sm:px-8"
    >
      <NuxtLink to="/" class="group flex min-w-0 items-center gap-2.5 sm:gap-3">
        <img
          :src="logo"
          alt=""
          width="32"
          height="32"
          class="h-8 w-8 shrink-0 rounded-sm bg-white object-contain p-0.5 ring-1 ring-border/70 transition-transform duration-300 group-hover:-rotate-6"
        />
        <span class="flex min-w-0 flex-col leading-none">
          <span class="truncate font-display text-sm leading-none sm:text-lg">
            Ikhwan Satrio
          </span>
          <span
            class="mt-1 truncate font-mono text-[9px] uppercase tracking-[0.14em] text-muted-foreground sm:tracking-[0.2em]"
          >
            Fullstack &amp; robotics
          </span>
        </span>
      </NuxtLink>

      <nav
        class="hidden items-center gap-5 md:flex lg:gap-7"
        aria-label="Primary"
      >
        <component
          :is="'to' in link ? NuxtLink : 'button'"
          v-for="link in links"
          :key="link.label"
          :to="'to' in link ? link.to : undefined"
          :type="'to' in link ? undefined : 'button'"
          class="group relative flex items-baseline gap-1.5 py-1 font-mono text-[11px] uppercase tracking-[0.16em] transition-colors"
          :class="
            isActive(link)
              ? 'text-foreground'
              : 'text-muted-foreground hover:text-foreground'
          "
          :aria-current="isActive(link) ? 'page' : undefined"
          @click="handleNav(link)"
        >
          <span class="text-[9px] text-muted-foreground/50">
            {{ link.index }}
          </span>
          <span>{{ link.label }}</span>
          <span
            class="absolute -bottom-[21px] left-0 h-px w-full origin-left bg-brand transition-transform duration-300"
            :class="
              isActive(link)
                ? 'scale-x-100'
                : 'scale-x-0 group-hover:scale-x-100'
            "
          />
        </component>
      </nav>

      <div class="flex shrink-0 items-center gap-0.5 sm:gap-2">
        <LayoutThemeToggle />

        <a
          href="https://github.com/ikhwan-satrio"
          target="_blank"
          rel="noopener noreferrer"
          class="hidden items-center gap-1.5 border-l border-border pl-3 font-mono text-[11px] uppercase tracking-[0.16em] text-muted-foreground transition-colors hover:text-foreground sm:flex sm:pl-4"
        >
          GitHub <span aria-hidden="true">↗</span>
        </a>

        <button
          type="button"
          class="inline-flex h-9 w-9 items-center justify-center rounded-md text-muted-foreground transition-colors hover:text-foreground md:hidden"
          :aria-label="isOpen ? 'Close menu' : 'Open menu'"
          :aria-expanded="isOpen"
          aria-controls="mobile-nav"
          @click="isOpen = !isOpen"
        >
          <Icon :name="isOpen ? 'lucide:x' : 'lucide:menu'" size="20" />
        </button>
      </div>
    </div>

    <Transition
      enter-active-class="transition-all duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="isOpen"
        id="mobile-nav"
        class="border-t border-border bg-background shadow-lg md:hidden"
      >
        <nav
          class="mx-auto flex w-full max-w-[1440px] flex-col px-4 py-3 sm:px-8"
          aria-label="Mobile"
        >
          <component
            :is="'to' in link ? NuxtLink : 'button'"
            v-for="link in links"
            :key="link.label"
            :to="'to' in link ? link.to : undefined"
            :type="'to' in link ? undefined : 'button'"
            class="flex items-baseline justify-between border-b border-border/60 py-3.5 last:border-0"
            :aria-current="isActive(link) ? 'page' : undefined"
            @click="handleNav(link)"
          >
            <span
              class="font-display text-2xl transition-colors"
              :class="isActive(link) ? 'text-brand italic' : 'text-foreground'"
            >
              {{ link.label }}
            </span>
            <span class="font-mono text-[10px] text-muted-foreground">
              {{ link.index }}
            </span>
          </component>

          <a
            href="https://github.com/ikhwan-satrio"
            target="_blank"
            rel="noopener noreferrer"
            class="mt-1 flex items-center justify-between border-t border-border/60 py-3.5 font-mono text-[11px] uppercase tracking-[0.16em] text-muted-foreground hover:text-foreground"
          >
            <span>GitHub</span>
            <span aria-hidden="true">↗</span>
          </a>
        </nav>
      </div>
    </Transition>
  </div>
</template>
