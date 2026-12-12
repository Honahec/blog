<script setup lang="ts">
import { RouterLink } from "vue-router";
import FlightSketch from "./FlightSketch.vue";
import HomePostIndex from "./HomePostIndex.vue";
import RandomTagline from "./RandomTagline.vue";

type HeroAction = {
  text: string;
  link: string;
  theme?: string;
};

defineProps<{
  hero: {
    name: string;
    text?: string;
    tagline?: string;
    actions?: HeroAction[];
  };
  collection: string;
}>();

const isExternal = (link: string) => /^(https?:)?\/\//.test(link);

function jumpToArticles(event: MouseEvent) {
  if (event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;

  const section = document.getElementById("home-articles");
  if (!section) return;

  event.preventDefault();
  const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
  section.querySelector("h2")?.focus({ preventScroll: true });
  section.scrollIntoView({ behavior: reduceMotion ? "instant" : "smooth" });
}
</script>

<template>
  <div class="blog-home">
    <section class="home-hero home-width" aria-labelledby="home-title">
      <div class="home-hero__intro">
        <p v-if="hero.text" class="home-hero__name">{{ hero.text }}</p>
        <h1 id="home-title">{{ hero.name }}</h1>
        <div class="home-hero__tagline">
          <RandomTagline :fallback="hero.tagline" />
        </div>

        <div v-if="hero.actions?.length" class="home-hero__actions">
          <template v-for="action in hero.actions" :key="action.link">
            <a
              v-if="action.link === '#home-articles'"
              class="home-hero__action"
              :class="{ 'home-hero__action--primary': action.theme === 'brand' }"
              :href="action.link"
              @click="jumpToArticles"
            >
              {{ action.text }} <span aria-hidden="true">↓</span>
            </a>
            <a
              v-else-if="isExternal(action.link)"
              class="home-hero__action"
              :class="{ 'home-hero__action--primary': action.theme === 'brand' }"
              :href="action.link"
              target="_blank"
              rel="noopener noreferrer"
            >
              {{ action.text }} <span aria-hidden="true">↗</span>
            </a>
            <RouterLink
              v-else
              class="home-hero__action"
              :class="{ 'home-hero__action--primary': action.theme === 'brand' }"
              :to="action.link"
            >
              {{ action.text }} <span aria-hidden="true">→</span>
            </RouterLink>
          </template>
        </div>
      </div>

      <FlightSketch />
    </section>

    <HomePostIndex :collection="collection" class="home-width" />
  </div>
</template>

<style scoped>
.blog-home {
  --home-gutter: clamp(24px, 6.5vw, 90px);
  --home-ink: #1e1e22;
  --home-paper: var(--vp-c-bg);
  --home-rule: var(--vp-c-divider);
  --home-accent: var(--vp-c-brand-1);

  background: var(--home-paper);
  color: var(--vp-c-text-1);
}

:global([data-theme="dark"] .blog-home) {
  --home-ink: #f1f1f4;
}

.home-width {
  width: min(1168px, calc(100% - 2 * var(--home-gutter)));
  margin-inline: auto;
}

.home-hero {
  display: grid;
  grid-template-columns: minmax(0, 0.82fr) minmax(0, 1.18fr);
  align-items: center;
  gap: clamp(24px, 4vw, 64px);
  min-height: calc(100svh - var(--vp-nav-height));
  padding-block: clamp(42px, 5vw, 72px);
}

.home-hero__intro {
  min-width: 0;
}

.home-hero__name {
  margin: 0 0 14px;
  color: var(--vp-c-text-2);
  font-size: 15px;
  font-weight: 500;
}

.home-hero h1 {
  margin: 0;
  color: var(--home-ink);
  font-size: clamp(43px, 5.3vw, 76px);
  font-weight: 700;
  letter-spacing: -0.055em;
  line-height: 1.08;
  overflow-wrap: anywhere;
}

.home-hero__tagline {
  min-block-size: 3.3em;
  margin: 22px 0 0;
  color: var(--vp-c-text-2);
  font-size: clamp(15px, 1.45vw, 18px);
  line-height: 1.65;
  overflow-wrap: anywhere;
}

.home-hero__tagline :deep(.tagline-wrapper) {
  padding-right: 0;
}

.home-hero__tagline :deep(.tagline) {
  color: inherit;
}

.home-hero__actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 13px;
  margin-top: 33px;
}

.home-hero__action {
  display: inline-flex;
  min-height: 46px;
  align-items: center;
  gap: 12px;
  padding-inline: 16px;
  border: 1px solid transparent;
  border-radius: 6px;
  color: var(--home-ink);
  font-size: 14px;
  font-weight: 550;
  transition: color 180ms ease, background-color 180ms ease;
}

.home-hero__action--primary {
  border-color: var(--home-ink);
  background: var(--home-ink);
  color: var(--home-paper);
}

.home-hero__action span {
  font-size: 17px;
}

.home-hero__action:hover {
  color: var(--home-accent);
}

.home-hero__action--primary:hover {
  background: transparent;
  color: var(--home-ink);
}

.home-hero__action:focus-visible {
  outline: 2px solid var(--home-accent);
  outline-offset: 4px;
}

@media (max-width: 760px) {
  .home-hero {
    grid-template-columns: minmax(0, 1fr);
    align-content: center;
    gap: 24px;
    padding-block: 44px 30px;
  }

  .home-hero h1 {
    font-size: clamp(39px, 10.8vw, 58px);
  }

  .home-hero__tagline {
    margin-top: 18px;
  }

  .home-hero__actions {
    margin-top: 22px;
  }
}

@media (prefers-reduced-motion: no-preference) {
  .home-hero__intro > * {
    animation: home-intro-in 640ms cubic-bezier(0.22, 1, 0.36, 1) both;
  }

  .home-hero h1 {
    animation-delay: 45ms;
  }

  .home-hero__tagline {
    animation-delay: 95ms;
  }

  .home-hero__actions {
    animation-delay: 145ms;
  }
}

@keyframes home-intro-in {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
}
</style>
