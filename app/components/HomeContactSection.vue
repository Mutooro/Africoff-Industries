<script setup lang="ts">
import { ref } from 'vue'
import { ArrowUpRight, Check, Mail, Phone } from '@lucide/vue'

const form = ref({
  name: '',
  email: '',
  company: '',
  inquiryType: 'Green Coffee Samples (300g–1kg)',
  coffeeInterest: 'Bugisu Arabica (AA/AB)',
  message: '',
})

const honeypot = ref('')
const isSubmitting = ref(false)
const isSubmitted = ref(false)
const errorMessage = ref('')

async function submitForm() {
  errorMessage.value = ''
  if (honeypot.value) {
    isSubmitted.value = true
    return
  }

  isSubmitting.value = true
  try {
    const res = await $fetch('/api/contact', {
      method: 'POST',
      body: { ...form.value, website: honeypot.value },
    })
    if (res && (res as any).ok) {
      isSubmitted.value = true
    } else {
      errorMessage.value = 'Your inquiry could not be sent right now. Please try again or email info@africoffindustries.com.'
    }
  } catch {
    errorMessage.value = 'Your inquiry could not be sent right now. Please try again or email info@africoffindustries.com.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <section id="quick-contact" class="py-section bg-forest" aria-labelledby="home-contact-heading">
    <div class="shell">
      <div class="home-contact-grid">
        <div class="home-contact-info">
          <span class="section-label light">Direct Trade &amp; Out-Grower Desk</span>
          <h2 id="home-contact-heading" class="section-title light">
            Request green samples or <em>partner with us</em>
          </h2>
          <p class="section-subtitle light" style="margin-bottom: 1.75rem;">
            Tell us the grades, volume, or EUDR polygon data you need, or reach out to enroll your coffee farm or cooperative.
          </p>

          <div class="quick-contact-links">
            <a href="mailto:info@africoffindustries.com" class="qc-item">
              <Mail :size="18" :stroke-width="2" />
              <span>info@africoffindustries.com</span>
            </a>
            <a href="tel:+256784851072" class="qc-item">
              <Phone :size="18" :stroke-width="2" />
              <span>+256 784 851 072</span>
            </a>
          </div>
        </div>

        <div class="home-contact-card">
          <div v-if="isSubmitted" class="qc-success" role="status">
            <div class="qc-success-icon"><Check :size="22" :stroke-width="3" /></div>
            <h3>Inquiry received</h3>
            <p>Thank you. Our Kampala trade and agronomy team will reply within 24 hours.</p>
          </div>

          <form v-else class="qc-form" @submit.prevent="submitForm">
            <input
              v-model="honeypot"
              type="text"
              name="website"
              tabindex="-1"
              autocomplete="off"
              class="hp-field"
              aria-hidden="true"
            />

            <div class="qc-row">
              <label>
                <span>Your name *</span>
                <input v-model="form.name" type="text" required placeholder="Full name" />
              </label>
              <label>
                <span>Email address *</span>
                <input v-model="form.email" type="email" required placeholder="you@roastery.com" />
              </label>
            </div>

            <div class="qc-row">
              <label>
                <span>Inquiry type</span>
                <select v-model="form.inquiryType">
                  <option>Green Coffee Samples (300g–1kg)</option>
                  <option>Export Contract (FCL / Pallet)</option>
                  <option>Join as an Out-Grower Farmer</option>
                  <option>EUDR Polygon Data Inquiry</option>
                </select>
              </label>
              <label>
                <span>Coffee of interest</span>
                <select v-model="form.coffeeInterest">
                  <option>Bugisu Arabica (AA/AB)</option>
                  <option>Rwenzori Natural Drugar</option>
                  <option>Natural Uganda Robusta (NUR)</option>
                  <option>Roasted / Private Label</option>
                  <option>Out-Grower Enrollment</option>
                </select>
              </label>
            </div>

            <label>
              <span>Message *</span>
              <textarea
                v-model="form.message"
                rows="3"
                required
                placeholder="Share target volume, destination port, or farm location..."
              />
            </label>

            <p v-if="errorMessage" class="qc-error" role="alert">{{ errorMessage }}</p>

            <button type="submit" :disabled="isSubmitting" class="btn-gold" style="width: 100%; justify-content: center;">
              <span>{{ isSubmitting ? 'Sending...' : 'Send inquiry' }}</span>
              <ArrowUpRight class="btn-icon" :size="18" :stroke-width="2.5" />
            </button>
          </form>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.home-contact-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 3.5rem;
  align-items: center;
}

.quick-contact-links {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.qc-item {
  display: inline-flex;
  align-items: center;
  gap: 0.65rem;
  color: var(--gold-light);
  font-weight: 600;
  font-size: 0.95rem;
}

.qc-item:hover {
  color: #ffffff;
}

.home-contact-card {
  background: var(--offwhite);
  border-radius: 20px;
  padding: 2rem;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.28);
}

.qc-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.hp-field {
  position: absolute;
  left: -9999px;
  opacity: 0;
  pointer-events: none;
}

.qc-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.qc-form label {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.qc-form label span {
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--forest);
}

.qc-form input,
.qc-form select,
.qc-form textarea {
  width: 100%;
  padding: 0.7rem 0.85rem;
  border: 1.5px solid var(--parchment-border);
  border-radius: 10px;
  background: #ffffff;
  color: var(--charcoal);
  font-size: 0.92rem;
}

.qc-form input:focus,
.qc-form select:focus,
.qc-form textarea:focus {
  outline: none;
  border-color: var(--forest);
}

.qc-error {
  color: #b91c1c;
  font-size: 0.86rem;
  font-weight: 600;
}

.qc-success {
  text-align: center;
  padding: 2rem 1rem;
}

.qc-success-icon {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--eudr-tint);
  color: var(--eudr-emerald);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1rem;
}

.qc-success h3 {
  margin-bottom: 0.5rem;
}

@media (max-width: 900px) {
  .home-contact-grid,
  .qc-row {
    grid-template-columns: 1fr;
  }
}
</style>
