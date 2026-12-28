<script setup lang="ts">
import { testimonials } from '~/data/site'
import { ArrowUpRight, ArrowRight, Quote } from '@lucide/vue'

useSeoMeta({
  title: 'AFRICOFF Industries — Traceable Ugandan Coffee From Farm to Roastery',
  description: 'AFRICOFF Industries works with smallholders in Mount Elgon, the Rwenzori and across Uganda to supply traceable Arabica and Robusta with farm-level location data.',
})

const farmerStory = testimonials[1]
</script>

<template>
  <div>
    <!-- 1. Headline, one-sentence description, and two audience buttons -->
    <HomeHero />

    <!-- 2. Four verified, dated figures (2025/26 season) -->
    <StatsCounter />

    <!-- 3. Coffees: origin, grade, process and score -->
    <CoffeeOfferings />

    <!-- Tagline reveal -->
    <TaglineReveal />

    <!-- 4. How it works: Grow, Process, Trace, Sell -->
    <ServicesGrid />

    <!-- 5. Traceability and EUDR evidence -->
    <section class="py-section bg-forest" aria-labelledby="eudr-heading">
      <div class="shell">
        <div class="eudr-spotlight-grid">
          <div>
            <span class="section-label light">Traceability &amp; EUDR Evidence</span>
            <h2 id="eudr-heading" class="section-title light">
              Farm-level geolocation data for <em>your EUDR due diligence</em>
            </h2>
            <p class="section-subtitle light" style="margin-bottom: 2rem;">
              Our GIS team surveys smallholder farm boundaries and checks each plot against satellite forest-cover data for no deforestation after 31 December 2020, providing the geolocation and traceability data your due diligence statement needs.
            </p>

            <div class="eudr-points">
              <div class="eudr-point">
                <div class="point-num">01</div>
                <div>
                  <h4>GPS Polygon Boundary Surveys</h4>
                  <p>1,847 out-grower plots polygon-verified in the 2025/26 season by our Kampala land-survey and field teams; remaining registered plots are in active mapping.</p>
                </div>
              </div>
              <div class="eudr-point">
                <div class="point-num">02</div>
                <div>
                  <h4>31 December 2020 Cut-Off Check</h4>
                  <p>Polygon boundaries are cross-checked against EU Observatory and public forest-cover reference layers for no deforestation after 31 December 2020.</p>
                </div>
              </div>
              <div class="eudr-point">
                <div class="point-num">03</div>
                <div>
                  <h4>Export GeoJSON Lot Packages</h4>
                  <p>Each export lot ships with GeoJSON farm coordinates, harvest dates, and washing-station intake logs so EU operators can file their due diligence statement.</p>
                </div>
              </div>
            </div>

            <div style="margin-top: 2.5rem;">
              <NuxtLink to="/activities" class="btn-gold">
                <span>See EUDR mapping process</span>
                <ArrowUpRight class="btn-icon" :size="18" :stroke-width="2.5" />
              </NuxtLink>
            </div>
          </div>

          <div class="eudr-card-visual">
            <div class="visual-glass-card">
              <div class="card-status-pill">
                <span class="pulse-dot" style="background: var(--sage); box-shadow: 0 0 8px var(--sage);" />
                <span>EXAMPLE · LOT TRACEABILITY RECORD</span>
              </div>
              <h3>Example Lot Certificate #UG-ELG-2026</h3>
              <div class="lot-meta-grid">
                <div>
                  <span class="meta-label">Origin</span>
                  <span class="meta-val">Mount Elgon, Uganda</span>
                </div>
                <div>
                  <span class="meta-label">Altitude</span>
                  <span class="meta-val">1,850m ASL</span>
                </div>
                <div>
                  <span class="meta-label">Variety</span>
                  <span class="meta-val">SL-14 / SL-28 Arabica</span>
                </div>
                <div>
                  <span class="meta-label">Forest-Cover Check</span>
                  <span class="meta-val" style="color: var(--sage-light);">No deforestation after 31 Dec 2020</span>
                </div>
              </div>
              <div class="polygon-visual-mock">
                <div class="map-grid-line" />
                <div class="map-polygon" />
                <span class="polygon-tag">Example GPS Polygon (GeoJSON)</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. Farmer impact, with one real story & captioned photography -->
    <section class="py-section bg-offwhite" aria-labelledby="impact-story-heading">
      <div class="shell">
        <div class="impact-story-grid">
          <div class="impact-copy">
            <span class="section-label">Farmer Impact &amp; Operations</span>
            <h2 id="impact-story-heading" class="section-title">
              Built with Ugandan growers, <em>from nursery to cup</em>
            </h2>
            <p class="lead" style="margin-bottom: 1.5rem;">
              We work directly with farming communities across Mount Elgon, the Rwenzori, and central Uganda—combining Kakiri nursery seedlings, field agronomy, and quality-tiered payments.
            </p>

            <blockquote v-if="farmerStory" class="farmer-quote-card">
              <Quote :size="20" class="quote-icon" aria-hidden="true" />
              <p>“{{ farmerStory.quote }}”</p>
              <footer>
                <strong>{{ farmerStory.author }}</strong> · {{ farmerStory.role }}, {{ farmerStory.location }}
              </footer>
            </blockquote>

            <div class="impact-links">
              <NuxtLink to="/out-growers" class="btn-primary">
                <span>Join as a farmer</span>
                <ArrowRight class="btn-icon" :size="18" :stroke-width="2.5" />
              </NuxtLink>
              <NuxtLink to="/impact" class="text-link">
                Read our impact &amp; programs <span><ArrowRight :size="16" :stroke-width="2.5" /></span>
              </NuxtLink>
            </div>
          </div>

          <div class="field-gallery">
            <figure class="gallery-card">
              <img src="/assets/images/women.jpeg" alt="Women coffee farmers sorting harvested cherries" loading="lazy" />
              <figcaption>Women-led producer group sorting ripe cherries at harvest</figcaption>
            </figure>
            <figure class="gallery-card">
              <img src="/assets/images/lab_test01.jpeg" alt="AFRICOFF Kampala cupping and moisture analysis laboratory" loading="lazy" />
              <figcaption>Pre-shipment cupping and moisture checks at our Kampala lab</figcaption>
            </figure>
            <figure class="gallery-card">
              <img src="/assets/images/nursery-bed.jpeg" alt="Coffee seedlings at AFRICOFF Kakiri nursery bed" loading="lazy" />
              <figcaption>Coffee seedlings raised at our Kakiri nursery bed along Hoima Road</figcaption>
            </figure>
            <figure class="gallery-card">
              <ClientOnly>
                <video
                  src="/assets/images/field_imgs/export_coffee.mp4"
                  title="AFRICOFF coffee export operations"
                  autoplay
                  muted
                  loop
                  playsinline
                  preload="metadata"
                />
                <template #fallback>
                  <img src="/assets/images/picking.jpg" alt="Coffee harvest in Uganda" loading="lazy" />
                </template>
              </ClientOnly>
              <figcaption>Export bag preparation and lot inspection in Kampala</figcaption>
            </figure>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. Short FAQ and contact form -->
    <FaqSection />
    <HomeContactSection />
  </div>
</template>

<style scoped>
.pulse-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--eudr-tint);
  box-shadow: 0 0 0 0 rgba(220, 252, 231, 0.7);
  animation: pulseDot 2.2s infinite;
}

@keyframes pulseDot {
  0% { box-shadow: 0 0 0 0 rgba(220, 252, 231, 0.7); }
  70% { box-shadow: 0 0 0 12px rgba(220, 252, 231, 0); }
  100% { box-shadow: 0 0 0 0 rgba(220, 252, 231, 0); }
}

/* EUDR Spotlight */
.eudr-spotlight-grid {
  display: grid;
  grid-template-columns: 1.15fr 0.85fr;
  gap: 5rem;
  align-items: center;
}

.eudr-points {
  display: flex;
  flex-direction: column;
  gap: 1.75rem;
}

.eudr-point {
  display: flex;
  gap: 1.4rem;
  align-items: flex-start;
}

.point-num {
  font-family: var(--heading-font);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--gold-light);
  background: rgba(212, 163, 56, 0.15);
  border: 1px solid rgba(212, 163, 56, 0.35);
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.eudr-point h4 {
  color: #ffffff;
  font-size: 1.15rem;
  margin-bottom: 0.35rem;
}

.eudr-point p {
  color: rgba(255, 255, 255, 0.78);
  font-size: 0.92rem;
  line-height: 1.55;
}

.visual-glass-card {
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(212, 163, 56, 0.35);
  backdrop-filter: blur(20px);
  border-radius: 24px;
  padding: 2.25rem;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.35);
}

.card-status-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(165, 209, 172, 0.15);
  border: 1px solid rgba(165, 209, 172, 0.35);
  color: var(--sage-light);
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  padding: 0.35rem 0.85rem;
  border-radius: 100px;
  margin-bottom: 1.25rem;
}

.visual-glass-card h3 {
  color: #ffffff;
  font-size: 1.3rem;
  margin-bottom: 1.25rem;
}

.lot-meta-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin-bottom: 1.75rem;
  background: rgba(0, 0, 0, 0.2);
  padding: 1.25rem;
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

.meta-label {
  display: block;
  font-size: 0.72rem;
  text-transform: uppercase;
  color: rgba(255, 255, 255, 0.6);
  margin-bottom: 0.2rem;
}

.meta-val {
  font-family: var(--mono-font);
  font-weight: 600;
  font-size: 0.85rem;
  color: #ffffff;
}

.polygon-visual-mock {
  height: 135px;
  border-radius: 14px;
  background: linear-gradient(135deg, rgba(31, 84, 47, 0.5), rgba(10, 36, 19, 0.9));
  border: 1px solid rgba(255, 255, 255, 0.15);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-polygon {
  position: absolute;
  width: 90px;
  height: 70px;
  border: 2px dashed var(--gold-light);
  background: rgba(212, 163, 56, 0.18);
  clip-path: polygon(25% 0%, 100% 0%, 75% 100%, 0% 100%);
}

.polygon-tag {
  position: relative;
  z-index: 2;
  font-size: 0.8rem;
  font-weight: 700;
  color: #ffffff;
  background: rgba(10, 36, 19, 0.85);
  padding: 0.4rem 0.9rem;
  border-radius: 100px;
  border: 1px solid var(--gold);
}

/* Farmer Impact & Story */
.impact-story-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: 3.5rem;
  align-items: center;
}

.farmer-quote-card {
  background: var(--cream);
  border: 1.5px solid var(--parchment-border);
  border-radius: 14px;
  padding: 1.4rem 1.5rem;
  margin-bottom: 2rem;
}

.quote-icon {
  color: var(--gold-ink);
  margin-bottom: 0.5rem;
}

.farmer-quote-card p {
  font-size: 0.98rem;
  line-height: 1.65;
  color: var(--forest);
  margin-bottom: 0.75rem;
}

.farmer-quote-card footer {
  font-size: 0.85rem;
  color: var(--muted);
}

.impact-links {
  display: flex;
  gap: 1.25rem;
  align-items: center;
  flex-wrap: wrap;
}

.field-gallery {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
}

.gallery-card {
  background: var(--cream);
  border: var(--card-border);
  border-radius: 14px;
  overflow: hidden;
}

.gallery-card img,
.gallery-card video {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  display: block;
}

.gallery-card figcaption {
  padding: 0.65rem 0.85rem;
  font-size: 0.78rem;
  line-height: 1.4;
  color: var(--muted);
  font-weight: 500;
}

@media (max-width: 1024px) {
  .eudr-spotlight-grid,
  .impact-story-grid {
    grid-template-columns: 1fr;
    gap: 2.75rem;
  }
}

@media (max-width: 560px) {
  .field-gallery,
  .lot-meta-grid {
    grid-template-columns: 1fr;
  }
}
</style>
