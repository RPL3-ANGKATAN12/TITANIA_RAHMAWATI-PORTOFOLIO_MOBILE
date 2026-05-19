<template>
  <!-- ═══════════════════════════════════════════
       NAVBAR  —  Desktop horizontal + Mobile drawer
  ════════════════════════════════════════════ -->
  <nav
    class="fixed top-0 left-0 right-0 z-50 h-[72px] flex items-center px-6 md:px-10 transition-all duration-500"
    :class="isScrolled
      ? 'bg-obsidian/95 backdrop-blur-md border-b border-gold-border'
      : 'bg-transparent'"
  >
    <div class="w-full max-w-[1400px] mx-auto flex items-center justify-between">

      <!-- Logo -->
      <a href="#hero" @click.prevent="scrollTo('hero')"
        class="font-serif text-2xl font-semibold text-white tracking-wide hover:text-gold transition-colors duration-300">
        ALWI.
      </a>

      <!-- Desktop Links -->
      <ul class="hidden md:flex items-center gap-12 list-none">
        <li v-for="item in navItems" :key="item.id">
          <a
            :href="`#${item.id}`"
            @click.prevent="scrollTo(item.id)"
            class="relative font-sans text-[0.68rem] font-bold tracking-widest3 transition-colors duration-300 pb-1 group"
            :class="activeSection === item.id ? 'text-gold' : 'text-white/60 hover:text-gold'"
          >
            {{ item.label }}
            <!-- underline bar -->
            <span class="absolute bottom-0 left-0 h-px bg-gold transition-all duration-300"
              :class="activeSection === item.id ? 'w-full' : 'w-0 group-hover:w-full'">
            </span>
          </a>
        </li>
      </ul>

      <!-- Hire Me (Desktop) -->
      <a href="#contact" @click.prevent="scrollTo('contact')"
        class="hidden md:inline-block font-sans text-[0.65rem] font-bold tracking-widest2 text-gold border border-gold px-5 py-2.5 hover:bg-gold hover:text-obsidian transition-all duration-300">
        HIRE ME
      </a>

      <!-- Hamburger (Mobile) -->
      <button
        @click="toggleMenu"
        class="md:hidden flex flex-col gap-[5px] p-2 z-[110]"
        aria-label="Open menu"
      >
        <span class="block h-[1.5px] bg-gold transition-all duration-300 origin-center"
          :class="menuOpen ? 'w-6 translate-y-[6.5px] rotate-45' : 'w-7'"></span>
        <span class="block h-[1.5px] bg-gold transition-all duration-300"
          :class="menuOpen ? 'opacity-0 scale-x-0' : 'w-5'"></span>
        <span class="block h-[1.5px] bg-gold transition-all duration-300 origin-center"
          :class="menuOpen ? 'w-6 -translate-y-[6.5px] -rotate-45' : 'w-7'"></span>
      </button>
    </div>

    <!-- ── Overlay ── -->
    <Transition name="fade">
      <div
        v-if="menuOpen"
        @click="closeMenu"
        class="fixed inset-0 bg-black/75 backdrop-blur-sm z-[105] md:hidden"
      ></div>
    </Transition>

    <!-- ── Sidebar Drawer ── -->
    <Transition name="slide">
      <div
        v-if="menuOpen"
        class="fixed top-0 right-0 h-[100dvh] w-[min(85vw,320px)] bg-obsidian-2 border-l border-gold-border z-[110] flex flex-col md:hidden"
      >
        <!-- Header -->
        <div class="flex items-center justify-between px-7 py-6 border-b border-gold/10">
          <span class="font-serif text-2xl font-semibold text-white tracking-wide">ALWI.</span>
          <button
            @click="closeMenu"
            class="w-9 h-9 rounded-full border border-gold/30 text-gold text-sm flex items-center justify-center hover:bg-gold/10 transition-colors"
            aria-label="Close menu"
          >✕</button>
        </div>

        <!-- Nav Links -->
        <ul class="flex-1 py-8 list-none">
          <li
            v-for="(item, i) in navItems"
            :key="item.id"
            class="animate-fade-up"
            :style="{ animationDelay: `${i * 70}ms` }"
          >
            <a
              :href="`#${item.id}`"
              @click.prevent="scrollTo(item.id); closeMenu()"
              class="flex items-center gap-5 px-7 py-4 border-l-[3px] transition-all duration-250 group"
              :class="activeSection === item.id
                ? 'border-gold bg-gold/5'
                : 'border-transparent hover:border-gold hover:bg-gold/5'"
            >
              <span class="font-sans text-[0.6rem] font-bold tracking-widest text-gold/60">
                0{{ i + 1 }}
              </span>
              <span
                class="font-sans text-[0.72rem] font-bold tracking-widest2 transition-colors duration-250"
                :class="activeSection === item.id ? 'text-gold' : 'text-white/70 group-hover:text-gold'"
              >{{ item.label }}</span>
            </a>
          </li>
        </ul>

        <!-- Hire Me -->
        <div class="px-7 pb-6">
          <a
            href="#contact"
            @click.prevent="scrollTo('contact'); closeMenu()"
            class="block w-full text-center font-sans text-[0.68rem] font-bold tracking-widest2 text-obsidian bg-gold py-4 hover:opacity-85 transition-opacity"
          >HIRE ME</a>
        </div>

        <!-- Footer -->
        <div class="px-7 py-4 border-t border-gold/10">
          <p class="font-sans text-[0.6rem] tracking-wider text-white/20">Web Developer Portfolio</p>
        </div>
      </div>
    </Transition>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const navItems = [
  { id: 'about',    label: 'ABOUT'    },
  { id: 'skills',   label: 'SKILLS'   },
  { id: 'projects', label: 'PROJECTS' },
  { id: 'contact',  label: 'CONTACT'  },
]

const menuOpen      = ref(false)
const isScrolled    = ref(false)
const activeSection = ref('hero')

const toggleMenu = () => (menuOpen.value = !menuOpen.value)
const closeMenu  = () => (menuOpen.value = false)

const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}

const onScroll = () => {
  isScrolled.value = window.scrollY > 50
  const sections = ['hero', ...navItems.map(i => i.id)]
  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i])
    if (el && window.scrollY >= el.offsetTop - 120) {
      activeSection.value = sections[i]; break
    }
  }
}

onMounted(()  => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
/* Slide transition for sidebar */
.slide-enter-active { transition: transform 0.4s cubic-bezier(0.16,1,0.3,1); }
.slide-leave-active { transition: transform 0.35s cubic-bezier(0.7,0,0.84,0); }
.slide-enter-from,
.slide-leave-to     { transform: translateX(100%); }

/* Fade transition for overlay */
.fade-enter-active, .fade-leave-active { transition: opacity 0.3s ease; }
.fade-enter-from,   .fade-leave-to     { opacity: 0; }
</style>