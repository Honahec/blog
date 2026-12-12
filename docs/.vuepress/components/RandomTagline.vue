<script setup>
import { onBeforeUnmount, onMounted, ref } from "vue";

const props = defineProps({
  fallback: { type: String, default: "" },
});

const tagline = ref(props.fallback || "一言加载中......");
const author = ref("");
let request;

onMounted(async () => {
  request = new AbortController();
  try {
    const response = await fetch("https://memokeep.cc/api/koto/sentence/get/", {
      signal: request.signal,
    });
    if (!response.ok) return;

    const data = await response.json();
    if (typeof data?.content !== "string" || !data.content.trim()) return;

    tagline.value = data.content.trim();
    const attribution = data.author || data.source;
    author.value = typeof attribution === "string" ? attribution.trim() : "";
  } catch {
    // Keep the fallback text if the request is interrupted or unavailable.
  }
});

onBeforeUnmount(() => request?.abort());
</script>

<template>
  <div class="tagline-container">
    <div class="tagline-wrapper">
      <div class="tagline">
        {{ tagline }}
        <template v-if="author"> ——{{ author }}</template>
      </div>
    </div>
  </div>
</template>

<style scoped>
.tagline-container {
  /* margin-top: 10px; */
  /* min-height: 110px; */
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
}

.tagline-wrapper {
  /* min-height: 60px; */
  display: flex;
  align-items: center;
  padding-right: 1rem;
}

.tagline {
  width: 100%;
  max-width: 600px;
  /* font-size: clamp(16px, 4vw, 22px); */
  /* font-weight: 500; */
  color: gray;
  /* line-height: 1.5; */
}
</style>
