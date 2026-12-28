<script setup lang="ts">
import { ref } from 'vue'
import { ArrowRight, Sprout, Cog, Satellite, Ship } from '@lucide/vue'

const steps = [
  {
    number: '01',
    title: 'Grow',
    summary: 'We partner with 5,000+ registered smallholders across Mount Elgon, the Rwenzori, and central Uganda.',
    points: [
      'CWD-resistant Robusta & highland Arabica seedlings from our Kakiri nursery',
      'Field agronomy training and quality-tiered farm-gate pricing',
    ],
    icon: Sprout,
  },
  {
    number: '02',
    title: 'Process',
    summary: 'Washed and natural lots are milled, sorted, and cupped before export.',
    points: [
      'Eco-pulping, raised-bed drying, and optical color sorting',
      'Moisture, screen-size, and sensory cupping checks at our Kampala lab',
    ],
    icon: Cog,
  },
  {
    number: '03',
    title: 'Trace',
    summary: 'Farm-level GPS polygon mapping prepares the data EU buyers need for EUDR.',
    points: [
      '1,847 farm polygons GPS-verified in the 2025/26 season',
      'Satellite check for no deforestation after 31 December 2020',
    ],
    icon: Satellite,
  },
  {
    number: '04',
    title: 'Sell',
    summary: 'Direct export contracts in green coffee, alongside local Ugandan roasting.',
    points: [
      'FOB Mombasa, CIF destination, or FOT Kampala contracts (1 FCL or micro-lot pallets)',
      '300g–1kg green samples dispatched by DHL/FedEx with cup scores',
    ],
    icon: Ship,
  },
]
</script>

<template>
  <section id="services" class="py-section bg-offwhite" aria-labelledby="how-it-works-heading">
    <div class="shell">
      <div class="center-text" style="margin-bottom: 2.75rem;">
        <span class="section-label">How It Works</span>
        <h2 id="how-it-works-heading" class="section-title">
          What we do, <em>from farm to export</em>
        </h2>
        <p class="section-subtitle">
          Four connected stages take Ugandan coffee from smallholder plots to your roastery, with clear records at each step.
        </p>
      </div>

      <div class="workflow-grid">
        <article v-for="step in steps" :key="step.number" class="workflow-card">
          <div class="workflow-top">
            <span class="workflow-num">{{ step.number }}</span>
            <div class="workflow-icon">
              <component :is="step.icon" :size="22" :stroke-width="2" />
            </div>
          </div>
          <h3>{{ step.title }}</h3>
          <p class="workflow-summary">{{ step.summary }}</p>
          <ul class="workflow-points">
            <li v-for="point in step.points" :key="point">{{ point }}</li>
          </ul>
        </article>
      </div>

      <div class="center-text" style="margin-top: 2.25rem;">
        <NuxtLink to="/activities" class="text-link">
          See all 8 operational activities in detail <span><ArrowRight :size="16" :stroke-width="2.5" /></span>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>

<style scoped>
.workflow-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 1.5rem;
}

.workflow-card {
  background: var(--cream);
  border: var(--card-border);
  border-radius: 18px;
  padding: 1.65rem;
  display: flex;
  flex-direction: column;
  transition: var(--transition);
}

.workflow-card:hover {
  transform: translateY(-4px);
  border-color: var(--gold);
  box-shadow: var(--card-shadow);
}

.workflow-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 1.15rem;
}

.workflow-num {
  font-family: var(--mono-font);
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--gold-ink);
  background: rgba(212, 163, 56, 0.14);
  border: 1px solid rgba(212, 163, 56, 0.35);
  padding: 0.25rem 0.65rem;
  border-radius: 8px;
}

.workflow-icon {
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--forest);
  color: var(--gold-light);
  display: flex;
  align-items: center;
  justify-content: center;
}

.workflow-card h3 {
  font-size: 1.35rem;
  margin-bottom: 0.5rem;
}

.workflow-summary {
  font-size: 0.94rem;
  color: var(--roast-umber);
  line-height: 1.55;
  margin-bottom: 1rem;
}

.workflow-points {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: auto;
  padding-top: 0.9rem;
  border-top: 1px solid var(--parchment-border);
}

.workflow-points li {
  position: relative;
  padding-left: 1rem;
  font-size: 0.86rem;
  color: var(--muted);
  line-height: 1.45;
}

.workflow-points li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.52em;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--gold);
}

@media (max-width: 1080px) {
  .workflow-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 640px) {
  .workflow-grid {
    grid-template-columns: 1fr;
  }
}
</style>
