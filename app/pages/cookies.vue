<script setup lang="ts">
import { ref, onMounted } from 'vue'
import { Check } from '@lucide/vue'

useSeoMeta({
  title: 'Cookie Policy · AFRICOFF Industries',
  description: 'How AFRICOFF Industries (U) Limited uses essential cookies and browser storage, and how you can manage your preferences.',
})

const currentChoice = ref<string | null>(null)
const resetConfirmed = ref(false)

onMounted(() => {
  currentChoice.value = localStorage.getItem('africoff_cookie_consent')
})

function resetConsent() {
  localStorage.removeItem('africoff_cookie_consent')
  currentChoice.value = null
  resetConfirmed.value = true
  window.dispatchEvent(new CustomEvent('africoff:cookie-reset'))
}
</script>

<template>
  <div>
    <section class="page-intro">
      <div class="shell">
        <div class="page-intro-inner">
          <span class="section-label">Legal &amp; transparency</span>
          <h1>Cookie Policy &amp; <em>Browser Preferences</em></h1>
          <p>How AFRICOFF Industries (U) Limited uses essential cookies and local storage on africoffindustries.com.</p>
        </div>
      </div>
    </section>

    <section class="py-section-lg bg-offwhite">
      <div class="shell" style="max-width: 860px;">
        <div class="legal-card">
          <span class="section-label">Effective Date: December 2026</span>
          <h2 class="section-title">How We Use Cookies</h2>

          <div class="legal-content">
            <h3>1. What Are Cookies?</h3>
            <p>
              Cookies and local browser storage are small text files saved on your device when you visit a website. They help the site remember your preferences, keep forms working reliably, and avoid asking you the same questions on every page.
            </p>

            <h3>2. Categories We Use</h3>
            <ul>
              <li>
                <strong>Essential Cookies &amp; Storage:</strong> Required for core site functionality, such as remembering your cookie consent choice (<code>africoff_cookie_consent</code>) and protecting contact or newsletter forms against automated abuse.
              </li>
              <li>
                <strong>Functional Preferences:</strong> Supports smooth navigation, mobile menu state, and media playback (such as our Kampala export operations video).
              </li>
              <li>
                <strong>External Services Opened by You:</strong> When you choose to open WhatsApp from our floating assistant or footer, or send an inquiry, you interact directly with WhatsApp under its own privacy terms.
              </li>
            </ul>

            <h3>3. No Advertising Trackers</h3>
            <p>
              AFRICOFF Industries does not sell visitor data or run third-party behavioral advertising cookies on this website.
            </p>

            <h3>4. Managing Your Preferences</h3>
            <p>
              You can block or delete cookies at any time through your browser settings. You can also reset your consent preference on this site below:
            </p>

            <div class="cookie-pref-box">
              <div>
                <strong>Current preference:</strong>
                <span>{{ currentChoice === 'all' ? 'All cookies accepted' : currentChoice === 'essential' ? 'Essential only' : 'Not yet set' }}</span>
              </div>
              <button type="button" class="btn-outline-dark btn-sm" @click="resetConsent">
                Reset cookie preference
              </button>
              <p v-if="resetConfirmed" class="pref-reset-msg" role="status">
                <Check :size="15" :stroke-width="3" /> Preference cleared. The consent banner is now available again.
              </p>
            </div>

            <h3>5. Contact</h3>
            <p>
              Questions about this Cookie Policy or our <NuxtLink to="/privacy" style="color: var(--leaf); font-weight: 700; text-decoration: underline;">Privacy &amp; EUDR Policy</NuxtLink> can be sent to
              <a href="mailto:privacy@africoffindustries.com" style="color: var(--leaf); font-weight: 700;">privacy@africoffindustries.com</a>.
            </p>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.legal-card {
  background: #ffffff;
  border-radius: 20px;
  padding: 3.5rem 3rem;
  border: 1px solid var(--line);
  box-shadow: var(--card-shadow);
}

.legal-content {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
}

.legal-content h3 {
  font-size: 1.35rem;
  color: var(--forest);
  margin-top: 1rem;
}

.legal-content p {
  font-size: 1rem;
  color: var(--roast-umber);
  line-height: 1.7;
}

.legal-content ul {
  padding-left: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  color: var(--roast-umber);
}

.legal-content li strong {
  color: var(--forest);
}

.legal-content code {
  font-family: var(--mono-font);
  font-size: 0.85em;
  background: var(--cream);
  padding: 0.1rem 0.4rem;
  border-radius: 6px;
}

.cookie-pref-box {
  background: var(--cream);
  border: 1px solid var(--parchment-border);
  border-radius: 14px;
  padding: 1.25rem 1.5rem;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.85rem;
}

.cookie-pref-box span {
  margin-left: 0.5rem;
  color: var(--forest);
  font-weight: 600;
}

.pref-reset-msg {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--eudr-emerald);
}

@media (max-width: 600px) {
  .legal-card {
    padding: 2rem 1.5rem;
  }
}
</style>
