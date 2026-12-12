<script setup lang="ts">
import { computed } from "vue";
import { RouterLink } from "vue-router";
import { usePostsData } from "vuepress-theme-plume/composables";

const props = defineProps<{ collection: string }>();
const posts = usePostsData();

const years = computed(() => {
  const groups = new Map<string, {
    path: string;
    title: string;
    date: string;
    shortDate: string;
    tag?: string;
    pinned: boolean;
    restricted: boolean;
  }[]>();

  for (const post of posts.value[props.collection] ?? []) {
    if (post.draft) continue;

    const match = /^(\d{4})[/-](\d{1,2})[/-](\d{1,2})/.exec(post.createTime);
    const year = match?.[1] ?? "未标注日期";
    const month = match?.[2].padStart(2, "0");
    const day = match?.[3].padStart(2, "0");
    const group = groups.get(year) ?? [];

    group.push({
      path: post.path,
      title: post.title,
      date: month && day ? [year, month, day].join("-") : "",
      shortDate: month && day ? month + "." + day : "",
      tag: post.tags?.[0],
      pinned: post.sticky === true || (typeof post.sticky === "number" && post.sticky >= 0),
      restricted: Boolean(post.encrypt),
    });
    groups.set(year, group);
  }

  return Array.from(groups, ([year, articles]) => ({
    year,
    articles: articles.sort((a, b) => Number(b.pinned) - Number(a.pinned)),
  }));
});
</script>

<template>
  <section id="home-articles" class="home-post-index" aria-labelledby="home-articles-title">
    <header class="home-post-index__header">
      <h2 id="home-articles-title" tabindex="-1">文章</h2>
      <nav class="home-post-index__nav" aria-label="文章索引">
        <RouterLink :to="collection + 'tags/'">
          标签 <span aria-hidden="true">↗</span>
        </RouterLink>
        <RouterLink :to="collection + 'archives/'">
          归档 <span aria-hidden="true">↗</span>
        </RouterLink>
      </nav>
    </header>

    <div v-for="group in years" :key="group.year" class="home-post-year">
      <h3>{{ group.year }}</h3>
      <ul>
        <li v-for="article in group.articles" :key="article.path">
          <RouterLink :to="article.path" class="home-post-row">
            <div class="home-post-row__content">
              <span class="home-post-row__title">{{ article.title }}</span>
              <span v-if="article.pinned || article.restricted || article.tag" class="home-post-row__details">
                <span v-if="article.pinned" class="home-post-row__pinned">置顶</span>
                <span v-if="article.restricted">受限</span>
                <span v-if="article.tag">{{ article.tag }}</span>
              </span>
            </div>
            <time v-if="article.date" :datetime="article.date">{{ article.shortDate }}</time>
            <span class="home-post-row__arrow" aria-hidden="true">→</span>
          </RouterLink>
        </li>
      </ul>
    </div>

    <RouterLink v-if="!years.length" :to="collection" class="home-post-index__empty">
      浏览博客 <span aria-hidden="true">→</span>
    </RouterLink>
  </section>
</template>

<style scoped>
.home-post-index {
  scroll-margin-block-start: var(--vp-nav-height);
  padding-block: clamp(34px, 5.5vw, 74px) clamp(52px, 7vw, 96px);
  border-block-start: 1px solid var(--home-rule);
}

.home-post-index__header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 4px 24px;
  margin-block-end: clamp(24px, 3.6vw, 48px);
}

.home-post-index__header h2 {
  margin: 0;
  color: var(--home-ink);
  font-size: clamp(34px, 4vw, 56px);
  font-weight: 680;
  letter-spacing: -0.045em;
  line-height: 1.2;
}

.home-post-index__nav {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 24px;
}

.home-post-index__nav a,
.home-post-index__empty {
  display: inline-flex;
  min-height: 44px;
  align-items: center;
  gap: 6px;
  color: var(--vp-c-text-2);
  font-size: 14px;
  transition: color 180ms ease;
}

.home-post-index__nav a:hover,
.home-post-index__empty:hover {
  color: var(--home-accent);
}

.home-post-year {
  display: grid;
  grid-template-columns: minmax(95px, 0.24fr) minmax(0, 1fr);
  align-items: start;
  gap: 0 clamp(18px, 5vw, 64px);
  margin-block-end: clamp(30px, 4vw, 52px);
}

.home-post-year:last-child {
  margin-block-end: 0;
}

.home-post-year h3 {
  position: sticky;
  top: calc(var(--vp-nav-height) + 24px);
  margin: 11px 0 0;
  color: var(--vp-c-text-2);
  font-family: var(--vp-font-family-mono);
  font-size: clamp(21px, 2.2vw, 31px);
  font-weight: 400;
  letter-spacing: -0.035em;
  line-height: 1.3;
}

.home-post-year ul {
  min-width: 0;
  margin: 0;
  padding: 0;
  border-block-start: 1px solid var(--home-rule);
  list-style: none;
}

.home-post-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto 20px;
  align-items: baseline;
  gap: 2px clamp(12px, 2vw, 26px);
  min-height: 62px;
  padding-block: 16px;
  border-block-end: 1px solid var(--home-rule);
  color: var(--home-ink);
}

.home-post-row__title {
  display: block;
  font-size: clamp(16px, 1.7vw, 21px);
  font-weight: 600;
  line-height: 1.45;
  overflow-wrap: anywhere;
  transition: color 180ms ease;
}

.home-post-row__details {
  display: flex;
  flex-wrap: wrap;
  gap: 5px 12px;
  margin-block-start: 5px;
  color: var(--vp-c-text-2);
  font-size: 12px;
  line-height: 1.5;
}

.home-post-row__pinned {
  color: var(--home-accent);
}

.home-post-row time {
  grid-column: 2;
  color: var(--vp-c-text-2);
  font-family: var(--vp-font-family-mono);
  font-size: 13px;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.home-post-row__arrow {
  grid-column: 3;
  justify-self: end;
  margin-inline-end: 3px;
  color: var(--vp-c-text-2);
  transition: transform 200ms cubic-bezier(0.22, 1, 0.36, 1), color 180ms ease;
}

.home-post-row:hover .home-post-row__title,
.home-post-row:hover .home-post-row__arrow {
  color: var(--home-accent);
}

.home-post-row:hover .home-post-row__arrow {
  transform: translateX(3px);
}

a:focus-visible {
  outline: 2px solid var(--home-accent);
  outline-offset: 3px;
}

@media (max-width: 760px) {
  .home-post-year {
    grid-template-columns: minmax(0, 1fr);
  }

  .home-post-year h3 {
    position: static;
    margin: 0 0 10px;
  }

  .home-post-row {
    grid-template-columns: minmax(0, 1fr) auto 14px;
    gap: 2px 10px;
    padding-block: 14px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .home-post-row:hover .home-post-row__arrow {
    transform: none;
  }
}
</style>
