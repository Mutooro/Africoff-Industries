<script setup lang="ts">
import type { NuxtError } from '#app'
import { ArrowLeft, ArrowUpRight } from '@lucide/vue'

const props = defineProps<{
  error: NuxtError
}>()

const is404 = props.error?.statusCode === 404

function handleBackHome() {
  clearError({ redirect: '/' })
}
</script>

<template>
  <div class="error-shell">
    <div class="error-card">
      <span class="section-label">{{ is404 ? 'Page not found · 404' : `Error · ${error?.statusCode || 500}` }}</span>
      <h1>{{ is404 ? 'We could not find that page.' : 'Something went wrong.' }}</h1>
      <p>
        {{
          is404
            ? 'The link may have moved or the address may be mistyped. Return to the AFRICOFF homepage or contact our Kampala trade desk.'
            : 'An unexpected error occurred while loading this page. Please return home or try again.'
        }}
      </p>

      <div class="error-actions">
        <button type="button" class="btn-primary" @click="handleBackHome">
          <ArrowLeft :size="18" :stroke-width="2.5" />
          <span>Back to homepage</span>
        </button>
        <NuxtLink to="/contact" class="btn-outline-dark" @click="clearError()">
          <span>Contact our team</span>
          <ArrowUpRight :size="18" :stroke-width="2.5" />
        </NuxtLink>
      </div>
    </div>
  </div>
</template>

<style scoped>
.error-shell {
  min-height: 100vh;
  background: var(--offwhite);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
}

.error-card {
  max-width: 560px;
  width: 100%;
  background: var(--cream);
  border: 1.5px solid var(--parchment-border);
  border-radius: 20px;
  padding: 3rem 2.5rem;
  box-shadow: var(--card-shadow);
}

.error-card h1 {
  margin-bottom: 1rem;
}

.error-card p {
  margin-bottom: 2rem;
  color: var(--roast-umber);
}

.error-actions {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}
</style>
