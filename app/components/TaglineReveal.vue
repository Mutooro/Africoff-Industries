<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

const sectionRef = ref<HTMLElement | null>(null)
const activeCount = ref(0)

const lines = [
  'Direct Ugandan coffee,',
  'traceable to every mapped plot.',
]

const words = computed(() => {
  const result: { text: string; lineBreakAfter: boolean; index: number }[] = []
  let idx = 0
  lines.forEach((line, lineIdx) => {
    const parts = line.split(' ')
    parts.forEach((word, wordIdx) => {
      result.push({
        text: word,
        lineBreakAfter: wordIdx === parts.length - 1 && lineIdx < lines.length - 1,
        index: idx++,
      })
    })
  })
  return result
})

let rafId: number | null = null

function updateProgress() {
  if (!sectionRef.value) return
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    activeCount.value = words.value.length
    return
  }

  const rect = sectionRef.value.getBoundingClientRect()
  const vh = window.innerHeight || 800
  // Reveal progresses smoothly as the block moves from 85% down the viewport to 35%
  const start = vh * 0.85
  const end = vh * 0.35
  const raw = (start - rect.top) / (start - end)
  const clamped = Math.max(0, Math.min(1, raw))
  activeCount.value = Math.round(clamped * words.value.length)
}

function onScroll() {
  if (rafId !== null) return
  rafId = requestAnimationFrame(() => {
    rafId = null
    updateProgress()
  })
}

onMounted(() => {
  updateProgress()
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onScroll)
  if (rafId !== null) cancelAnimationFrame(rafId)
})
</script>

<template>
  <section ref="sectionRef" class="tagline-reveal-section bg-offwhite" aria-label="Core value statement">
    <div class="shell">
      <p class="tagline-reveal-text">
        <template v-for="item in words" :key="item.index">
          <span
            class="reveal-word"
            :class="{ 'is-active': item.index < activeCount }"
          >{{ item.text }}</span>
          <br v-if="item.lineBreakAfter" />
          <template v-else>{{ ' ' }}</template>
        </template>
      </p>
    </div>
  </section>
</template>

<style scoped>
.tagline-reveal-section {
  padding: 5rem 0 2.5rem;
}

.tagline-reveal-text {
  font-family: var(--heading-font);
  font-size: clamp(1.85rem, 3.6vw, 3rem);
  font-weight: 600;
  line-height: 1.15;
  max-width: 680px;
  margin-inline: auto;
  text-align: center;
  color: var(--forest);
  text-wrap: balance;
}

.reveal-word {
  opacity: 0.28;
  transition: opacity 0.45s cubic-bezier(0.22, 1, 0.36, 1);
}

.reveal-word.is-active {
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .reveal-word {
    opacity: 1;
    transition: none;
  }
}
</style>
