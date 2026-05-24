<template>
  <section id="hero" class="relative min-h-[100dvh] bg-[#0a0908] overflow-hidden flex items-center pt-[72px]">

    <!-- Grid background -->
    <div class="absolute inset-0 pointer-events-none" :style="{ backgroundImage: 'linear-gradient(rgba(193,154,56,0.045) 1px, transparent 1px), linear-gradient(90deg, rgba(193,154,56,0.045) 1px, transparent 1px)', backgroundSize: '50px 50px' }"></div>

    <!-- Radial glow -->
    <div class="absolute top-1/2 right-1/4 -translate-y-1/2 w-[500px] h-[500px] rounded-full pointer-events-none opacity-[0.08]"
      style="background:radial-gradient(circle,#C19A38 0%,transparent 70%)">
    </div>

    <!-- Main container -->
    <div class="relative z-10 w-full max-w-[1400px] mx-auto px-5 md:px-10 py-8
                flex flex-col-reverse md:flex-row items-center justify-between gap-8 md:gap-16">

      <!-- LEFT: Text content -->
      <div class="flex-1 max-w-xl text-center md:text-left">
        <p class="flex items-center justify-center md:justify-start gap-4 mb-5 text-[0.6rem] md:text-[0.65rem] font-bold text-[#C19A38] tracking-[0.3em]">
          <span class="hidden md:block w-10 h-px bg-[#C19A38] flex-shrink-0"></span>
          WEB DEVELOPER
        </p>

        <h1 class="leading-[1.0] mb-5 font-serif">
          <span class="block font-light text-white" style="font-size:clamp(2.5rem,10vw,6rem); letter-spacing:-0.01em">
            TITANIA
          </span>
          <em class="block font-normal italic text-[#C19A38]" style="font-size:clamp(2rem,8vw,5rem); letter-spacing:0.02em">
            Portfolio.
          </em>
        </h1>

        <p class="font-light text-white/60 leading-relaxed mb-8 text-sm md:text-base max-w-md mx-auto md:mx-0">
          Saya membangun pengalaman digital yang bersih, cepat, dan penuh makna.
        </p>

        <!-- CTA Buttons -->
        <div class="flex flex-col sm:flex-row items-center justify-center md:justify-start gap-3 mb-10">
          <a href="#projects" @click.prevent="scrollTo('projects')"
            class="w-full sm:w-auto min-w-[160px] text-center text-[0.6rem] md:text-[0.65rem] font-bold tracking-[0.2em]
                   bg-[#C19A38] text-[#0a0908] px-6 py-3.5 md:px-8 md:py-4
                   hover:opacity-85 active:scale-95 transition-all duration-300 rounded-sm">
            LIHAT PROYEK
          </a>
          <a href="#contact" @click.prevent="scrollTo('contact')"
            class="w-full sm:w-auto min-w-[160px] text-center text-[0.6rem] md:text-[0.65rem] font-bold tracking-[0.2em]
                   text-white/70 border-b border-white/30 px-6 py-3.5 md:px-8 md:py-4
                   hover:text-[#C19A38] hover:border-[#C19A38] transition-all duration-300 rounded-sm">
            HUBUNGI SAYA
          </a>
        </div>

        <!-- Stats -->
        <div class="flex items-center justify-center md:justify-start gap-6 md:gap-8">
          <div v-for="(stat, i) in stats" :key="stat.label" class="flex flex-col items-center md:items-start gap-1">
            <span class="font-normal text-[#C19A38] leading-none font-serif" style="font-size:clamp(1.5rem,5vw,1.9rem)">
              {{ stat.num }}
            </span>
            <span class="text-[0.5rem] md:text-[0.55rem] font-bold uppercase text-white/40 tracking-[0.15em] whitespace-nowrap">
              {{ stat.label }}
            </span>
          </div>
          <div v-if="i < stats.length - 1" class="w-px h-7 bg-[#C19A38]/20"></div>
        </div>
      </div>

      <!-- RIGHT: Avatar with YOUR PHOTO -->
      <div class="relative flex items-center justify-center flex-shrink-0 mb-6 md:mb-0"
        :style="{ width: 'clamp(200px,40vw,340px)', height: 'clamp(200px,40vw,340px)' }">

        <!-- Outer dashed ring -->
        <div class="absolute inset-0 rounded-full border border-dashed border-[#C19A38]/25" style="animation:spin 20s linear infinite"></div>
        
        <!-- Inner ring -->
        <div class="absolute rounded-full border border-[#C19A38]/15" :style="{ inset: '35px', animation: 'spin 14s linear infinite reverse' }"></div>

        <!-- Dot decorators -->
        <div class="absolute top-0 left-1/2 -translate-x-1/2 w-1.5 h-1.5 rounded-full bg-[#C19A38] opacity-60"></div>
        <div class="absolute bottom-0 left-1/2 -translate-x-1/2 w-1.5 h-1.5 rounded-full bg-[#C19A38] opacity-40"></div>
        <div class="absolute right-0 top-1/2 -translate-y-1/2 w-1.5 h-1.5 rounded-full bg-[#C19A38] opacity-60"></div>
        <div class="absolute left-0 top-1/2 -translate-y-1/2 w-1.5 h-1.5 rounded-full bg-[#C19A38] opacity-40"></div>

        <!-- Avatar circle dengan FOTO ANDA -->
        <div class="relative z-10 rounded-full bg-[#C19A38]/10 border-2 border-[#C19A38]/40 flex items-center justify-center overflow-hidden"
          :style="{ width: 'clamp(130px,22vw,180px)', height: 'clamp(130px,22vw,180px)' }">
          
          <!-- FOTO ANDA -->
          <img 
            src="/src/assets/akuuu.jpeg" 
            alt="Alwi"
            class="w-full h-full object-cover"
          />
        </div>

        <!-- Floating tech badges -->
        <div class="absolute top-2 -left-2 md:top-3 md:left-0 text-[0.5rem] md:text-[0.55rem] font-bold text-white/80 bg-[#0d0c0a] border border-[#C19A38]/35 px-2.5 py-1.5 md:px-3 whitespace-nowrap tracking-[0.1em]"
          style="animation:float 4s ease-in-out infinite">
          Vue.js
        </div>
        <div class="absolute top-1/2 -right-2 md:-right-1 -translate-y-1/2 text-[0.5rem] md:text-[0.55rem] font-bold text-white/80 bg-[#0d0c0a] border border-[#C19A38]/35 px-2.5 py-1.5 md:px-3 whitespace-nowrap tracking-[0.1em]"
          style="animation:float 4s ease-in-out 1.3s infinite">
          React
        </div>
        <div class="absolute bottom-3 -left-1 md:bottom-5 md:left-1 text-[0.5rem] md:text-[0.55rem] font-bold text-white/80 bg-[#0d0c0a] border border-[#C19A38]/35 px-2.5 py-1.5 md:px-3 whitespace-nowrap tracking-[0.1em]"
          style="animation:float 4s ease-in-out 0.7s infinite">
          Node.js
        </div>
      </div>
    </div>

    <!-- Scroll indicator -->
    <div class="absolute bottom-6 left-1/2 -translate-x-1/2 z-10 hidden md:flex flex-col items-center gap-2">
      <span class="text-[0.5rem] font-bold text-white/30 tracking-[0.25em]">SCROLL</span>
      <div class="w-px h-10" :style="{ background: 'linear-gradient(to bottom,#C19A38,transparent)', animation: 'pulseLine 2s ease-in-out infinite' }"></div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { num: '12+', label: 'Projects' },
  { num: '3+',  label: 'Years Exp' },
  { num: '8+',  label: 'Clients' },
]

const scrollTo = (id) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<style scoped>
@keyframes float {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-6px); }
}
@keyframes pulseLine {
  0%,100% { opacity:1; transform:scaleY(1); }
  50%      { opacity:0.3; transform:scaleY(0.7); }
}
@keyframes spin {
  from { transform: rotate(0deg); }
  to   { transform: rotate(360deg); }
}
</style>