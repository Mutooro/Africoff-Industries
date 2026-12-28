<template>
  <div>
    <a href="#main-content" class="skip-link">Skip to main content</a>
    <SiteHeader />
    <main id="main-content"><slot /></main>
    <SiteFooter />
    <CookieBanner />
    <WhatsappChatbot />
  </div>
</template>
