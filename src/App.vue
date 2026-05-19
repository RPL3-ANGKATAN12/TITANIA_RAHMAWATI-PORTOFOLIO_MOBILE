<template>
  <div class="min-h-screen bg-obsidian text-white font-sans">
    <NavBar />
    <main>
      <RouterView />
    </main>
  </div>
</template>

<script setup>
import NavBar from '@/components/NavBar.vue'
</script>

<style>
/* Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400;1,600&family=Raleway:wght@300;400;600;700&display=swap');

/* Base resets */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }

body {
  background: #0a0908;
  color: #f0ece4;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom scrollbar */
::-webkit-scrollbar { width: 4px; }
::-webkit-scrollbar-track { background: #0a0908; }
::-webkit-scrollbar-thumb { background: rgba(193,154,56,0.45); border-radius: 2px; }
::-webkit-scrollbar-thumb:hover { background: #C19A38; }

/* Selection */
::selection { background: rgba(193,154,56,0.2); color: #f0ece4; }

/* Prevent iOS tap highlight */
* { -webkit-tap-highlight-color: transparent; }

/* Shared section styles — use as needed in child components */
.section-wrapper {
  @apply w-full max-w-[1400px] mx-auto px-6 md:px-10 py-20 md:py-28;
}

.section-eyebrow {
  @apply flex items-center gap-4 font-sans text-[0.65rem] font-bold tracking-widest3 text-gold mb-3;
}

.section-eyebrow::before {
  content: '';
  @apply block w-9 h-px bg-gold flex-shrink-0;
}

.section-heading {
  @apply font-serif text-[clamp(2rem,5vw,3.5rem)] font-light text-white leading-[1.1] mb-12;
}

.section-heading em {
  @apply italic text-gold not-italic;
  font-style: italic !important;
}
</style>