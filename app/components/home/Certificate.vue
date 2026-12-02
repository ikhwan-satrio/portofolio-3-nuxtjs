<script setup lang="ts">
import certificateImage from '~/assets/images/certificate/efset-certificate.jpg';

const certificates = [
  {
    title: 'EF SET English Certificate',
    issuer: 'EF SET',
    score: '40/100 · A2 Elementary',
    date: '01 Dec 2026',
    year: '2026',
    description:
      'Reading 35 (A2) and Listening 44 (B1), measured against the CEFR framework.',
    url: 'https://cert.efset.org/hbTE75',
    image: certificateImage,
  },
];
</script>

<template>
  <section id="certificates" class="scroll-mt-16 border-b border-border">
    <div class="mx-auto w-full max-w-[1440px] px-4 py-20 sm:px-8 sm:py-28">
      <div class="flex flex-col gap-12 lg:flex-row lg:gap-16">
        <div class="w-full shrink-0 lg:w-1/4">
          <div class="lg:sticky lg:top-24">
            <span
              class="font-mono text-[10px] uppercase tracking-[0.24em] text-brand"
            >
              Credentials
            </span>
            <h2 class="mt-3 font-display text-3xl leading-none">
              Certificates<br />
              <span class="italic">& proof</span>
            </h2>
            <p
              class="mt-4 max-w-xs text-xs leading-relaxed text-muted-foreground sm:text-sm"
            >
              A small record of the things I've studied, tested, and completed.
            </p>
          </div>
        </div>

        <div class="w-full min-w-0 lg:flex-1">
          <article
            v-for="certificate in certificates"
            :key="certificate.title"
            class="border-t border-border py-8 first:border-t-0 first:pt-0 sm:py-10"
          >
            <div class="grid gap-6 sm:grid-cols-[130px_1fr] sm:gap-10">
              <div>
                <p class="font-display text-4xl leading-none sm:text-5xl">
                  {{ certificate.year }}
                </p>
                <p
                  class="mt-2 font-mono text-[10px] uppercase tracking-[0.18em] text-muted-foreground"
                >
                  {{ certificate.date }}
                </p>
              </div>

              <div class="min-w-0">
                <div
                  class="flex flex-col gap-3 sm:flex-row sm:items-start sm:justify-between"
                >
                  <div class="min-w-0">
                    <h3 class="font-display text-2xl leading-none sm:text-3xl">
                      {{ certificate.title }}
                    </h3>
                    <p
                      class="mt-2 font-mono text-[10px] uppercase tracking-[0.16em] text-muted-foreground"
                    >
                      {{ certificate.issuer }}
                    </p>
                  </div>
                  <span
                    class="inline-flex w-fit shrink-0 items-center border border-border px-3 py-1 font-mono text-[10px] uppercase tracking-[0.16em] text-muted-foreground"
                  >
                    {{ certificate.score }}
                  </span>
                </div>

                <p
                  class="mt-4 max-w-xl text-xs leading-relaxed text-muted-foreground sm:text-sm"
                >
                  {{ certificate.description }}
                </p>

                <div
                  class="mt-6 flex flex-col gap-6 sm:flex-row sm:items-start"
                >
                  <a
                    :href="certificate.url"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex w-fit items-center gap-2 border border-border px-4 py-2 font-mono text-[10px] uppercase tracking-[0.18em] transition-colors hover:border-foreground hover:bg-foreground hover:text-background"
                  >
                    View certificate ↗
                  </a>
                  <a
                    :href="certificate.url"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="block w-full max-w-[200px] overflow-hidden border border-border sm:ml-auto"
                  >
                    <img
                      :src="certificate.image"
                      :alt="`${certificate.title} certificate`"
                      width="1240"
                      height="1754"
                      loading="lazy"
                      class="h-auto w-full"
                    />
                  </a>
                </div>
              </div>
            </div>
          </article>
        </div>
      </div>
    </div>
  </section>
</template>
