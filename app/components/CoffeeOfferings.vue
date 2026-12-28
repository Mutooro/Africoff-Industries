<script setup lang="ts">
import { ArrowRight, ArrowUpRight } from '@lucide/vue'

const featuredCoffees = [
  {
    id: 'bugisu-aa-ab',
    name: 'Bugisu Arabica (AA / AB)',
    origin: 'Mount Elgon · 1,500–2,200m ASL',
    grade: 'Screen 18+ (AA) & Screen 16–17 (AB)',
    process: 'Fully washed, sun-dried on raised beds',
    score: '86.5 SCA (2025/26 avg)',
    notes: 'Blackcurrant, citrus blossom, caramel sweetness',
    image: '/assets/images/z_wp_a.webp',
    alt: 'Washed Bugisu Arabica green coffee beans from Mount Elgon',
    query: 'Bugisu Arabica AA/AB',
  },
  {
    id: 'rwenzori-drugar',
    name: 'Rwenzori Natural Drugar',
    origin: 'Rwenzori Mountains · 1,400–1,900m ASL',
    grade: 'Screen 15+ Specialty Natural',
    process: 'Sun-dried in cherry on raised mesh beds',
    score: '85+ SCA',
    notes: 'Wild berry, dark chocolate, syrupy body',
    image: '/assets/images/z_np.webp',
    alt: 'Rwenzori Natural Drugar green coffee beans',
    query: 'Rwenzori Natural Drugar',
  },
  {
    id: 'natural-uganda-robusta',
    name: 'Natural Uganda Robusta (NUR)',
    origin: 'Central & Lake Victoria Basin · 1,100–1,400m ASL',
    grade: 'Screens 12, 15 & 18',
    process: 'Clean-prepared natural & washed lots',
    score: '82+ Fine Robusta',
    notes: 'Dark cocoa, toasted hazelnut, dense crema',
    image: '/assets/images/12.webp',
    alt: 'Natural Uganda Robusta green coffee beans',
    query: 'Natural Uganda Robusta (NUR)',
  },
]
</script>

<template>
  <section id="coffees" class="py-section bg-cream" aria-labelledby="coffees-heading">
    <div class="shell">
      <div class="coffees-header">
        <div>
          <span class="section-label">What We Export</span>
          <h2 id="coffees-heading" class="section-title">
            Ugandan <em>Arabica &amp; Robusta</em> Lots
          </h2>
          <p class="section-subtitle">
            Direct-origin green coffee prepared to export specification, with pre-shipment cupping scores and farm-level geolocation data.
          </p>
        </div>
        <NuxtLink to="/products" class="btn-outline-dark">
          <span>View all coffee specs</span>
          <ArrowRight class="btn-icon" :size="18" :stroke-width="2.5" />
        </NuxtLink>
      </div>

      <div class="coffee-offers-grid">
        <article v-for="coffee in featuredCoffees" :key="coffee.id" class="coffee-offer-card">
          <div class="coffee-offer-img">
            <img :src="coffee.image" :alt="coffee.alt" loading="lazy" />
            <span class="coffee-score-badge">{{ coffee.score }}</span>
          </div>

          <div class="coffee-offer-body">
            <h3>{{ coffee.name }}</h3>
            <p class="coffee-origin">{{ coffee.origin }}</p>

            <dl class="coffee-specs">
              <div>
                <dt>Grade</dt>
                <dd>{{ coffee.grade }}</dd>
              </div>
              <div>
                <dt>Process</dt>
                <dd>{{ coffee.process }}</dd>
              </div>
              <div>
                <dt>Cup notes</dt>
                <dd>{{ coffee.notes }}</dd>
              </div>
            </dl>

            <div class="coffee-offer-actions">
              <NuxtLink
                :to="{ path: '/contact', query: { product: coffee.query } }"
                class="text-link"
              >
                Request sample <span><ArrowUpRight :size="16" :stroke-width="2.5" /></span>
              </NuxtLink>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.coffees-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 2rem;
  flex-wrap: wrap;
  margin-bottom: 2.75rem;
}

.coffee-offers-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.75rem;
}

.coffee-offer-card {
  background: var(--offwhite);
  border: var(--card-border);
  border-radius: 18px;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: var(--card-shadow);
  transition: var(--transition);
}

.coffee-offer-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--card-shadow-hover);
  border-color: var(--gold);
}

.coffee-offer-img {
  position: relative;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  background: var(--forest-dark);
}

.coffee-offer-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.coffee-score-badge {
  position: absolute;
  top: 0.9rem;
  right: 0.9rem;
  background: rgba(10, 36, 19, 0.9);
  color: var(--gold-light);
  border: 1px solid rgba(212, 163, 56, 0.45);
  font-family: var(--mono-font);
  font-size: 0.74rem;
  font-weight: 700;
  padding: 0.32rem 0.7rem;
  border-radius: 999px;
}

.coffee-offer-body {
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.coffee-offer-body h3 {
  font-size: 1.25rem;
  margin-bottom: 0.3rem;
}

.coffee-origin {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--gold-ink);
  margin-bottom: 1.15rem;
}

.coffee-specs {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  padding: 0.9rem 0;
  border-top: 1px solid var(--parchment-border);
  border-bottom: 1px solid var(--parchment-border);
  margin-bottom: 1.15rem;
}

.coffee-specs div {
  display: grid;
  grid-template-columns: 78px 1fr;
  gap: 0.5rem;
  font-size: 0.88rem;
}

.coffee-specs dt {
  font-weight: 700;
  color: var(--muted);
}

.coffee-specs dd {
  color: var(--forest);
  font-weight: 500;
}

.coffee-offer-actions {
  margin-top: auto;
}

@media (max-width: 980px) {
  .coffee-offers-grid {
    grid-template-columns: 1fr;
  }
}
</style>
