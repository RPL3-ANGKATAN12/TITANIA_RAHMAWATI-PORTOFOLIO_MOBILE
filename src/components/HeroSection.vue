<template>
  <!-- ═══════════════════════════════════════
       HERO SECTION  —  Full-screen opening
  ════════════════════════════════════════ -->
  <section id="hero" class="relative min-h-[100dvh] bg-obsidian overflow-hidden flex items-center pt-[72px]">

    <!-- Grid Background -->
    <div class="absolute inset-0 pointer-events-none"
      style="background-image: linear-gradient(rgba(193,154,56,0.045) 1px, transparent 1px), linear-gradient(90deg, rgba(193,154,56,0.045) 1px, transparent 1px); background-size: 60px 60px;">
    </div>

    <!-- Right accent line -->
    <div class="absolute right-0 top-0 bottom-0 w-[3px] opacity-50"
      style="background: linear-gradient(to bottom, transparent, #C19A38, transparent);">
    </div>

    <!-- Radial glow center-right -->
    <div class="absolute top-1/2 right-1/4 -translate-y-1/2 w-[500px] h-[500px] rounded-full opacity-10 pointer-events-none"
      style="background: radial-gradient(circle, #C19A38 0%, transparent 70%);">
    </div>

    <!-- ── Main Container ── -->
    <div class="relative z-10 w-full max-w-[1400px] mx-auto px-6 md:px-10 py-12
                flex flex-col-reverse md:flex-row items-center justify-between gap-10 md:gap-16">

      <!-- ── Left: Content ── -->
      <div class="flex-1 max-w-xl text-center md:text-left">

        <!-- Role tag -->
        <p class="flex items-center justify-center md:justify-start gap-4
                   font-sans text-[0.65rem] font-bold tracking-widest3 text-gold mb-6 animate-fade-up"
           style="animation-delay:0.1s">
          <span class="hidden md:block w-10 h-px bg-gold flex-shrink-0"></span>
          WEB DEVELOPER
        </p>

        <!-- Name -->
        <h1 class="font-serif leading-[1.0] mb-6 animate-fade-up" style="animation-delay:0.2s">
          <span class="block text-[clamp(3rem,9vw,6.5rem)] font-light text-white tracking-tight">
            Alwi
          </span>
          <em class="block text-[clamp(2.6rem,8vw,5.8rem)] font-normal italic text-gold">
            Portfolio.
          </em>
        </h1>

        <!-- Description -->
        <p class="font-sans text-[clamp(0.85rem,2vw,0.95rem)] font-light text-white/55 leading-[1.9] mb-10 animate-fade-up"
           style="animation-delay:0.3s">
          Saya membangun pengalaman digital yang bersih,
          <br class="hidden md:block"/>
          cepat, dan penuh makna.
        </p>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row items-center justify-center md:justify-start gap-4 mb-12 animate-fade-up"
             style="animation-delay:0.4s">
          <a href="#projects" @click.prevent="scrollTo('projects')"
            class="w-full sm:w-auto min-w-[170px] text-center font-sans text-[0.65rem] font-bold tracking-widest2
                   bg-gold text-obsidian px-8 py-4 hover:opacity-80 active:scale-95 transition-all duration-300">
            LIHAT PROYEK
          </a>
          <a href="#contact" @click.prevent="scrollTo('contact')"
            class="w-full sm:w-auto min-w-[170px] text-center font-sans text-[0.65rem] font-bold tracking-widest2
                   text-white/80 border-b border-white/30 px-8 py-4 hover:text-gold hover:border-gold transition-all duration-300">
            HUBUNGI SAYA
          </a>
        </div>

        <!-- Stats -->
        <div class="flex items-center justify-center md:justify-start gap-8 animate-fade-up"
             style="animation-delay:0.5s">
          <div v-for="(stat, i) in stats" :key="stat.label" class="flex items-center gap-8">
            <div class="flex flex-col gap-1">
              <span class="font-serif text-[1.9rem] font-normal text-gold leading-none">{{ stat.num }}</span>
              <span class="font-sans text-[0.58rem] font-bold tracking-widest text-white/40 uppercase">{{ stat.label }}</span>
            </div>
            <div v-if="i < stats.length - 1" class="w-px h-9 bg-gold/20"></div>
          </div>
        </div>
      </div>

      <!-- ── Right: Avatar Visual ── -->
      <div class="relative flex items-center justify-center
                  w-[240px] h-[240px] sm:w-[300px] sm:h-[300px] md:w-[360px] md:h-[360px]
                  flex-shrink-0 animate-fade-up"
           style="animation-delay:0.15s">

        <!-- Outer spinning ring -->
        <div class="absolute inset-0 rounded-full border border-dashed border-gold/20 animate-spin-slow"></div>
        <!-- Inner spinning ring -->
        <div class="absolute inset-[40px] rounded-full border border-gold/15 animate-spin-reverse"></div>

        <!-- Corner decorators -->
        <div class="absolute top-0 left-1/2 -translate-x-1/2 w-2 h-2 bg-gold rounded-full opacity-60"></div>
        <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-1.5 h-1.5 bg-gold rounded-full opacity-40"></div>
        <div class="absolute left-0 top-1/2 -translate-y-1/2 w-1.5 h-1.5 bg-gold rounded-full opacity-40"></div>
        <div class="absolute right-0 top-1/2 -translate-y-1/2 w-2 h-2 bg-gold rounded-full opacity-60"></div>

        <!-- Avatar circle -->
        <div class="relative z-10 w-[120px] h-[120px] sm:w-[150px] sm:h-[150px] rounded-full
                    bg-gold/10 border-2 border-gold/40 flex items-center justify-center">
          <span class="font-serif text-[2.2rem] sm:text-[2.8rem] font-light text-gold tracking-wider">AL</span>
        </div>

        <!-- Floating tech badges -->
        <div class="absolute top-4 left-0 font-sans text-[0.55rem] font-bold tracking-wider
                    text-white/80 bg-obsidian-2 border border-gold/30 px-3 py-1.5 animate-float">
          Vue.js
        </div>
        <div class="absolute top-1/2 -right-2 -translate-y-1/2 font-sans text-[0.55rem] font-bold tracking-wider
                    text-white/80 bg-obsidian-2 border border-gold/30 px-3 py-1.5 animate-float-delay">
          React
        </div>
        <div class="absolute bottom-6 left-2 font-sans text-[0.55rem] font-bold tracking-wider
                    text-white/80 bg-obsidian-2 border border-gold/30 px-3 py-1.5"
             style="animation: float 4s ease-in-out 0.7s infinite">
          Node.js
        </div>
      </div>
    </div>

    <!-- Scroll indicator (Desktop only) -->
    <div class="absolute bottom-8 left-1/2 -translate-x-1/2 z-10
                hidden md:flex flex-col items-center gap-2">
      <span class="font-sans text-[0.55rem] font-bold tracking-widest text-white/30">SCROLL</span>
      <div class="w-px h-12 animate-pulse-line"
           style="background: linear-gradient(to bottom, #C19A38, transparent);">
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { num: '12+', label: 'Projects'  },
  { num: '3+',  label: 'Years Exp' },
  { num: '8+',  label: 'Clients'   },
]
const scrollTo = (id) => document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
</script>