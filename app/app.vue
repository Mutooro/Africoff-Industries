<script setup lang="ts">
const route = useRoute()
const runtimeConfig = useRuntimeConfig()
const siteUrl = runtimeConfig.public.siteUrl as string

useSeoMeta({
  ogSiteName: 'AFRICOFF Industries (U) Limited',
  ogType: 'website',
  ogImage: `${siteUrl}/assets/images/new-logo.png`,
  twitterCard: 'summary_large_image',
})

useHead(() => ({
  link: [
    {
      rel: 'canonical',
      href: `${siteUrl}${route.path === '/' ? '' : route.path}`,
    },
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'Organization',
        name: 'AFRICOFF Industries (U) Limited',
        url: siteUrl,
        logo: `${siteUrl}/assets/images/new-logo.png`,
        email: 'info@africoffindustries.com',
        address: {
          '@type': 'PostalAddress',
          streetAddress: '52 Kampala Road, King Fahad Plaza, 3rd Floor',
          addressLocality: 'Kampala',
          addressCountry: 'UG',
        },
      }),
    },
  ],
}))
</script>

<template>
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>
