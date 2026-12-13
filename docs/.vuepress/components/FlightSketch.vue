<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from "vue";
import { useDarkMode } from "vuepress-theme-plume/composables";

type Point = [number, number];
type PlanePose = { x: number; y: number; angle: number };

const TAKEOFF_DURATION = 0.88;
const RETURN_START = TAKEOFF_DURATION + 0.42;
const RETURN_DURATION = 1.15;
const FLIGHT_DURATION = RETURN_START + RETURN_DURATION;
const canvas = ref<HTMLCanvasElement | null>(null);
const isDark = useDarkMode();

const nose: Point = [114, 0];
const wing: Point = [-101, -53];
const fold: Point = [-43, -1];
const tail: Point = [-52, 40];
const lowerWing: Point = [-91, 69];
const tracers = [
  { line: -0.31, start: 0.13, speed: 0.064 },
  { line: -0.06, start: 0.46, speed: 0.09 },
  { line: 0.21, start: 0.65, speed: 0.075 },
  { line: 0.41, start: 0.78, speed: 0.058 },
];

let context: CanvasRenderingContext2D | null = null;
let ink = "#303036";
let paper = "#fff";
let accent = "#568cab";
let wind: CanvasGradient | null = null;
let width = 0;
let height = 0;
let motion: MediaQueryList;
let resize: ResizeObserver;
let observer: IntersectionObserver;
let inView = false;
let frame = 0;
let lastPaint = 0;
let time = 0;
let launchAt = -Infinity;
let launchQueued = false;
let targetX = 0.57;
let targetY = 0.48;
let pointerX = targetX;
let pointerY = targetY;
let targetInfluence = 0;
let influence = 0;

function readPalette() {
  if (!context || !canvas.value || width === 0) return;

  const style = getComputedStyle(canvas.value);
  ink = style.getPropertyValue("--vp-c-text-1").trim();
  paper = style.getPropertyValue("--vp-c-bg").trim();
  accent = style.getPropertyValue("--vp-c-brand-1").trim();
  wind = context.createLinearGradient(width * 0.04, 0, width * 0.96, 0);
  wind.addColorStop(0, "transparent");
  wind.addColorStop(0.16, ink);
  wind.addColorStop(0.85, ink);
  wind.addColorStop(1, "transparent");
  paint();
}

function fitCanvas() {
  if (!canvas.value || !context) return;

  const bounds = canvas.value.getBoundingClientRect();
  if (!bounds.width || !bounds.height) return;

  width = bounds.width;
  height = bounds.height;
  const density = Math.min(window.devicePixelRatio || 1, 2);
  canvas.value.width = Math.round(width * density);
  canvas.value.height = Math.round(height * density);
  context.setTransform(density, 0, 0, density, 0, 0);
  readPalette();
}

function flightPoint(u: number, line: number, wave: number): Point {
  const x = 0.04 + u * 0.92;
  const bend = Math.sin(u * Math.PI * 2 - 0.85) * 0.1;
  const spread = 0.54 - 0.20 * Math.sin(u * Math.PI) + u * 0.08;
  const drift = Math.sin(time * 0.7 + u * 5 + line * 3) * 0.019;
  const y = 0.77 - u * 0.49 + 0.125 * u ** 3 + bend + line * spread + drift;
  const dx = x - pointerX;
  const dy = y - pointerY;
  const ripple = Math.exp(-(dx * dx + dy * dy) * 34) * influence;
  const wake = Math.sin(u * 13 - time * 6 + line * 4) * wave * 0.039;

  return [
    (x - dy * ripple * 0.24) * width,
    (y + dx * ripple * 0.49 + wake) * height,
  ];
}

function drawStream(
  ctx: CanvasRenderingContext2D,
  line: number,
  wave: number,
  from: number,
  to: number,
  steps: number,
) {
  ctx.beginPath();
  ctx.moveTo(...flightPoint(from, line, wave));

  for (let step = 1; step <= steps; step += 1) {
    ctx.lineTo(...flightPoint(from + (to - from) * step / steps, line, wave));
  }

  ctx.stroke();
}

function curvePose(t: number, start: Point, first: Point, second: Point, end: Point): PlanePose {
  const inverse = 1 - t;
  const startWeight = inverse ** 3;
  const firstWeight = 3 * inverse ** 2 * t;
  const secondWeight = 3 * inverse * t ** 2;
  const endWeight = t ** 3;
  const dx = inverse ** 2 * (first[0] - start[0])
    + 2 * inverse * t * (second[0] - first[0])
    + t ** 2 * (end[0] - second[0]);
  const dy = inverse ** 2 * (first[1] - start[1])
    + 2 * inverse * t * (second[1] - first[1])
    + t ** 2 * (end[1] - second[1]);

  return {
    x: startWeight * start[0] + firstWeight * first[0] + secondWeight * second[0] + endWeight * end[0],
    y: startWeight * start[1] + firstWeight * first[1] + secondWeight * second[1] + endWeight * end[1],
    angle: Math.atan2(dy, dx),
  };
}

function planePose(elapsed: number, scale: number): PlanePose | null {
  const bob = Math.sin(time * 1.15) * height * 0.012;
  const x = width * (0.6 + (pointerX - 0.57) * influence * 0.09);
  const y = height * (0.49 + (pointerY - 0.48) * influence * 0.09) + bob;
  const angle = -0.54 + (pointerX - 0.57) * influence * 0.23;
  if (elapsed >= FLIGHT_DURATION) return { x, y, angle };

  // Leave enough room beyond each edge for the entire silhouette.
  const clearance = 125 * scale;
  const slope = Math.tan(angle);

  if (elapsed < TAKEOFF_DURATION) {
    const lead = width * 0.16;
    return curvePose(
      (elapsed / TAKEOFF_DURATION) ** 1.65,
      [x, y],
      [x + lead, y + slope * lead],
      [width * 0.95, height * 0.15],
      [width + clearance, height * 0.02],
    );
  }

  if (elapsed < RETURN_START) return null;

  const remaining = (FLIGHT_DURATION - elapsed) / RETURN_DURATION;
  const lead = width * 0.19;
  return curvePose(
    1 - remaining ** 2.3,
    [-clearance, height * 0.84],
    [width * 0.14, height * 0.87],
    [x - lead, y - slope * lead],
    [x, y],
  );
}

function drawPlane(ctx: CanvasRenderingContext2D, elapsed: number) {
  const size = Math.min(width, height) / 470;
  const pose = planePose(elapsed, size);
  if (!pose) return;

  ctx.save();
  ctx.translate(pose.x, pose.y);
  ctx.rotate(pose.angle);
  ctx.scale(size, size);
  ctx.lineJoin = "round";

  ctx.beginPath();
  ctx.moveTo(...wing);
  ctx.lineTo(...nose);
  ctx.lineTo(...lowerWing);
  ctx.lineTo(...fold);
  ctx.closePath();
  ctx.fillStyle = paper;
  ctx.fill();

  ctx.beginPath();
  ctx.moveTo(...fold);
  ctx.lineTo(...nose);
  ctx.lineTo(...lowerWing);
  ctx.closePath();
  ctx.fillStyle = ink;
  ctx.globalAlpha = 0.07;
  ctx.fill();
  ctx.globalAlpha = 1;

  ctx.beginPath();
  ctx.moveTo(...wing);
  ctx.lineTo(...nose);
  ctx.lineTo(...lowerWing);
  ctx.lineTo(...fold);
  ctx.closePath();
  ctx.strokeStyle = ink;
  ctx.lineWidth = 1.45;
  ctx.stroke();

  ctx.beginPath();
  ctx.moveTo(...fold);
  ctx.lineTo(...nose);
  ctx.lineTo(...tail);
  ctx.strokeStyle = accent;
  ctx.globalAlpha = 0.88;
  ctx.lineWidth = 1.28;
  ctx.stroke();
  ctx.restore();
}

function paint() {
  if (!context || !wind) return;

  const ctx = context;
  const elapsed = time - launchAt;
  const progress = Math.min(1, elapsed / FLIGHT_DURATION);
  const gust = Math.sin(progress * Math.PI) ** 2;
  const lineCount = width < 440 ? 29 : 39;

  ctx.clearRect(0, 0, width, height);
  ctx.save();
  ctx.strokeStyle = wind;
  ctx.lineCap = "round";

  for (let row = 0; row < lineCount; row += 1) {
    const line = row / (lineCount - 1) - 0.5;
    ctx.globalAlpha = row % 6 === 0 ? 0.42 : 0.22 + Math.cos(line * Math.PI) * 0.1;
    ctx.lineWidth = row % 6 === 0 ? 1 : 0.7;
    drawStream(ctx, line, gust, 0, 1, 68);
  }

  ctx.strokeStyle = accent;
  ctx.fillStyle = accent;
  ctx.lineWidth = 1.45;

  for (const tracer of tracers) {
    const end = (tracer.start + time * tracer.speed) % 1;
    const start = Math.max(0, end - 0.04 - gust * 0.055);
    ctx.globalAlpha = Math.sin(end * Math.PI) * 0.9;
    drawStream(ctx, tracer.line, gust, start, end, 8);
    const [x, y] = flightPoint(end, tracer.line, gust);
    ctx.beginPath();
    ctx.arc(x, y, 1.9, 0, Math.PI * 2);
    ctx.fill();
  }

  ctx.restore();
  drawPlane(ctx, elapsed);
}

function animate(now: number) {
  const elapsed = lastPaint ? now - lastPaint : 32;

  if (elapsed >= 29) {
    const seconds = Math.min(elapsed, 64) / 1000;
    const ease = 1 - Math.exp(-seconds * 9);
    time += seconds;
    if (launchQueued && time - launchAt >= FLIGHT_DURATION) {
      launchAt += FLIGHT_DURATION;
      launchQueued = false;
    }
    lastPaint = now;
    pointerX += (targetX - pointerX) * ease;
    pointerY += (targetY - pointerY) * ease;
    influence += (targetInfluence - influence) * ease;
    paint();
  }

  frame = requestAnimationFrame(animate);
}

function syncAnimation() {
  const shouldRun = inView && !document.hidden && !motion.matches;

  if (shouldRun && !frame) {
    lastPaint = 0;
    frame = requestAnimationFrame(animate);
  } else if (!shouldRun && frame) {
    cancelAnimationFrame(frame);
    frame = 0;
  }

  if (motion.matches) {
    influence = 0;
    launchAt = -Infinity;
    launchQueued = false;
    paint();
  }
}

function trackPointer(event: PointerEvent) {
  if (!context || motion.matches || !canvas.value || event.pointerType === "touch") return;

  const bounds = canvas.value.getBoundingClientRect();
  targetX = (event.clientX - bounds.left) / bounds.width;
  targetY = (event.clientY - bounds.top) / bounds.height;
  targetInfluence = 1;
}

function releasePointer() {
  targetInfluence = 0;
}

function launchPlane(event: MouseEvent | KeyboardEvent) {
  if (!context || (event instanceof KeyboardEvent && event.repeat)) return;

  if (motion.matches) {
    time += 2;
    paint();
    return;
  }

  if (time - launchAt < FLIGHT_DURATION) {
    launchQueued = true;
  } else {
    launchAt = time;
  }
}

watch(isDark, readPalette, { flush: "post" });

onMounted(() => {
  if (!canvas.value) return;

  context = canvas.value.getContext("2d");
  if (!context) return;

  motion = window.matchMedia("(prefers-reduced-motion: reduce)");
  motion.addEventListener("change", syncAnimation);
  document.addEventListener("visibilitychange", syncAnimation);

  resize = new ResizeObserver(fitCanvas);
  resize.observe(canvas.value);
  observer = new IntersectionObserver(([entry]) => {
    inView = entry.isIntersecting;
    syncAnimation();
  });
  observer.observe(canvas.value);
  fitCanvas();
});

onBeforeUnmount(() => {
  cancelAnimationFrame(frame);
  motion?.removeEventListener("change", syncAnimation);
  document.removeEventListener("visibilitychange", syncAnimation);
  resize?.disconnect();
  observer?.disconnect();
});
</script>

<template>
  <div
    class="flight-sketch"
    role="button"
    tabindex="0"
    aria-label="让纸飞机飞行"
    @click="launchPlane"
    @keydown.enter.prevent="launchPlane"
    @keydown.space.prevent="launchPlane"
  >
    <div class="flight-sketch__field">
      <canvas
        ref="canvas"
        aria-hidden="true"
        @pointermove.passive="trackPointer"
        @pointerleave="releasePointer"
        @pointercancel="releasePointer"
      ></canvas>
    </div>
  </div>
</template>

<style scoped>
.flight-sketch {
  min-width: 0;
  cursor: default;
}

.flight-sketch:focus-visible {
  outline: 2px solid var(--vp-c-brand-1);
  outline-offset: 4px;
  border-radius: 6px;
}

.flight-sketch__field {
  position: relative;
  aspect-ratio: 1.11;
  mask-image: linear-gradient(transparent, #000 5% 95%, transparent);
}

.flight-sketch__field::before {
  position: absolute;
  inset: 4% 2%;
  pointer-events: none;
  opacity: 0.36;
  background: radial-gradient(circle, var(--vp-c-text-3) 0.65px, transparent 0.85px) center / 19px 19px;
  mask-image: radial-gradient(ellipse, #000 18%, transparent 76%);
  content: "";
}

canvas {
  position: relative;
  display: block;
  width: 100%;
  height: 100%;
}

@media (max-width: 760px) {
  .flight-sketch__field {
    aspect-ratio: 1.23;
  }
}
</style>
