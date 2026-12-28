<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { Cookie } from '@lucide/vue'

const isVisible = ref(false)

function checkConsent() {
  const saved = localStorage.getItem('africoff_cookie_consent')
  isVisible.value = !saved
}

function setConsent(choice: 'all' | 'essential') {
  localStorage.setItem('africoff_cookie_consent', choice)
  isVisible.value = false
}

function handleReset() {
  isVisible.value = true
}

onMounted(() => {
  checkConsent()
  window.addEventListener('africoff:cookie-reset', handleReset)
})

onUnmounted(() => {
  window.removeEventListener('africoff:cookie-reset', handleReset)
})
</script>

<template>
  <Transition name="cookie-slide">
    <aside
      v-if="isVisible"
      class="cookie-banner"
      role="region"
      aria-label="Cookie consent"
    >
      <div class="cookie-banner-head">
        <Cookie :size="18" :stroke-width="2.2" class="cookie-icon" aria-hidden="true" />
        <strong>Cookie preferences</strong>
      </div>
      <p class="cookie-banner-text">
        We use essential cookies to remember your preferences and keep forms working reliably. Read our
        <NuxtLink to="/cookies" class="cookie-link">Cookie Policy</NuxtLink>.
      </p>
      <div class="cookie-banner-actions">
        <button type="button" class="cookie-btn-secondary" @click="setConsent('essential')">
          Essential only
        </button>
        <button type="button" class="cookie-btn-primary" @click="setConsent('all')">
          Accept all
        </button>
      </div>
    </aside>
  </Transition>
</template>

<style scoped>
.cookie-banner {
  position: fixed;
  left: 1.5rem;
  bottom: 1.5rem;
  z-index: 115;
  width: min(380px, calc(100vw - 2rem));
  background: var(--offwhite);
  border: 1.5px solid var(--parchment-border);
  border-radius: 16px;
  padding: 1.15rem 1.25rem;
  box-shadow: 0 20px 45px rgba(10, 36, 19, 0.22);
}

.cookie-banner-head {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--forest);
  font-size: 0.95rem;
  margin-bottom: 0.45rem;
}

.cookie-icon {
  color: var(--gold-ink);
}

.cookie-banner-text {
  font-size: 0.84rem;
  line-height: 1.55;
  color: var(--roast-umber);
  margin-bottom: 1rem;
}

.cookie-link {
  color: var(--forest);
  font-weight: 700;
  text-decoration: underline;
  text-underline-offset: 2px;
}

.cookie-banner-actions {
  display: flex;
  gap: 0.65rem;
  justify-content: flex-end;
}

.cookie-btn-secondary,
.cookie-btn-primary {
  font-size: 0.82rem;
  font-weight: 600;
  padding: 0.5rem 0.9rem;
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
}

.cookie-btn-secondary {
  background: var(--cream);
  color: var(--forest);
  border: 1px solid var(--parchment-border);
}

.cookie-btn-secondary:hover {
  border-color: var(--forest);
}

.cookie-btn-primary {
  background: var(--forest);
  color: #ffffff;
  border: 1px solid var(--forest);
}

.cookie-btn-primary:hover {
  background: var(--forest-light);
}

.cookie-slide-enter-active,
.cookie-slide-leave-active {
  transition: opacity 0.25s cubic-bezier(0.22, 1, 0.36, 1), transform 0.25s cubic-bezier(0.22, 1, 0.36, 1);
}

.cookie-slide-enter-from,
.cookie-slide-leave-to {
  opacity: 0;
  transform: translateY(12px);
}

@media (max-width: 768px) {
  .cookie-banner {
    left: 1rem;
    bottom: 5.25rem;
  }
}
</style>
