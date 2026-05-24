<template>
  <nav
    class="fixed top-0 left-0 right-0 z-50 h-[72px] flex items-center px-4 md:px-10 transition-all duration-500"
    :class="isScrolled ? 'bg-[#0a0908]/95 backdrop-blur-md border-b border-[#C19A38]/20' : 'bg-transparent'"
  >
    <div class="w-full max-w-[1400px] mx-auto flex items-center justify-between">

      <!-- Logo -->
      <a href="#hero" @click.prevent="scrollTo('hero')"
        class="text-2xl font-semibold text-white hover:text-[#C19A38] transition-colors duration-300 font-serif tracking-[0.05em]">
        Titania.
      </a>

      <!-- Desktop Links -->
      <ul class="hidden md:flex items-center gap-8 lg:gap-12 list-none">
        <li v-for="item in navItems" :key="item.id">
          <a :href="`#${item.id}`" @click.prevent="scrollTo(item.id)"
            class="relative text-[0.68rem] font-bold pb-1 group transition-colors duration-300 tracking-[0.2em]"
            :class="activeSection === item.id ? 'text-[#C19A38]' : 'text-white/60 hover:text-[#C19A38]'">
            {{ item.label }}
            <span class="absolute bottom-0 left-0 h-px bg-[#C19A38] transition-all duration-300"
              :class="activeSection === item.id ? 'w-full' : 'w-0 group-hover:w-full'">
            </span>
          </a>
        </li>
      </ul>

      <!-- Hire Me Desktop -->
      <a href="#contact" @click.prevent="scrollTo('contact')"
        class="hidden md:inline-block text-[0.65rem] font-bold text-[#C19A38] border border-[#C19A38] px-5 py-2.5 hover:bg-[#C19A38] hover:text-[#0a0908] transition-all duration-300 tracking-[0.2em]">
        HIRE ME
      </a>

      <!-- Hamburger Button -->
      <button @click="toggleMenu" class="md:hidden relative z-[115] w-10 h-10 flex flex-col items-center justify-center gap-[5px] p-2 rounded-md hover:bg-white/5 transition-colors" aria-label="Menu">
        <span class="block h-[2px] bg-[#C19A38] transition-all duration-300 origin-center rounded-full"
          :class="menuOpen ? 'w-6 translate-y-[7px] rotate-45' : 'w-6'"></span>
        <span class="block h-[2px] bg-[#C19A38] transition-all duration-300 rounded-full"
          :class="menuOpen ? 'opacity-0 scale-x-0' : 'w-5'"></span>
        <span class="block h-[2px] bg-[#C19A38] transition-all duration-300 origin-center rounded-full"
          :class="menuOpen ? 'w-6 -translate-y-[7px] -rotate-45' : 'w-6'"></span>
      </button>
    </div>

    <!-- Mobile Menu -->
    <Teleport to="body">
      <Transition name="fade">
        <div v-if="menuOpen" @click="closeMenu"
          class="fixed inset-0 bg-black/80 backdrop-blur-sm z-[105] md:hidden">
        </div>
      </Transition>

      <Transition name="slide">
        <div v-if="menuOpen"
          class="fixed top-0 right-0 h-[100dvh] w-[min(80vw,320px)] bg-[#0d0c0a] shadow-2xl z-[110] flex flex-col md:hidden">
          <div class="flex items-center justify-between px-6 py-5 border-b border-[#C19A38]/15">
            <span class="text-2xl font-semibold text-white font-serif">Titania.</span>
            <button @click="closeMenu"
              class="w-8 h-8 rounded-full border border-[#C19A38]/40 text-[#C19A38] flex items-center justify-center hover:bg-[#C19A38]/10 transition-colors text-sm">
              ✕
            </button>
          </div>

          <ul class="flex-1 py-6 list-none">
            <li v-for="(item, i) in navItems" :key="item.id">
              <a :href="`#${item.id}`" @click.prevent="scrollTo(item.id); closeMenu()"
                class="flex items-center gap-4 px-6 py-4 border-l-[3px] transition-all duration-200 group"
                :class="activeSection === item.id
                  ? 'border-[#C19A38] bg-[#C19A38]/5 text-[#C19A38]'
                  : 'border-transparent hover:border-[#C19A38] hover:bg-[#C19A38]/5'">
                <span class="text-[0.6rem] font-bold text-[#C19A38]/60 w-6 tracking-[0.15em]">0{{ i + 1 }}</span>
                <span class="text-[0.75rem] font-bold transition-colors duration-200 tracking-[0.2em]"
                  :class="activeSection === item.id ? 'text-[#C19A38]' : 'text-white/70 group-hover:text-[#C19A38]'">
                  {{ item.label }}
                </span>
              </a>
            </li>
          </ul>

          <div class="px-6 pb-6">
            <a href="#contact" @click.prevent="scrollTo('contact'); closeMenu()"
              class="block w-full text-center text-[0.68rem] font-bold text-[#0a0908] bg-[#C19A38] py-3.5 hover:opacity-85 transition-opacity tracking-[0.2em]">
              HIRE ME
            </a>
          </div>

          <div class="px-6 py-4 border-t border-[#C19A38]/10">
            <p class="text-[0.6rem] text-white/30 tracking-[0.1em]">Web Developer Portfolio</p>
          </div>
        </div>
      </Transition>
    </Teleport>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const navItems = [
  { id: 'hero',     label: 'HOME' },
  { id: 'about',    label: 'ABOUT' },
  { id: 'skills',   label: 'SKILLS' },
  { id: 'projects', label: 'PROJECTS' },
  { id: 'contact',  label: 'CONTACT' },
]

const menuOpen      = ref(false)
const isScrolled    = ref(false)
const activeSection = ref('hero')

const toggleMenu = () => (menuOpen.value = !menuOpen.value)
const closeMenu  = () => (menuOpen.value = false)
const scrollTo   = (id) => {
  const element = document.getElementById(id)
  if (element) {
    element.scrollIntoView({ behavior: 'smooth' })
    closeMenu()
  }
}

const onScroll = () => {
  isScrolled.value = window.scrollY > 50
  const sections = ['hero', 'about', 'skills', 'projects', 'contact']
  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i])
    if (el && window.scrollY >= el.offsetTop - 120) {
      activeSection.value = sections[i]
      break
    }
  }
}

onMounted(() => {
  window.addEventListener('scroll', onScroll)
  onScroll()
})
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.slide-enter-active { transition: transform 0.3s cubic-bezier(0.16,1,0.3,1); }
.slide-leave-active { transition: transform 0.25s cubic-bezier(0.7,0,0.84,0); }
.slide-enter-from, .slide-leave-to { transform: translateX(100%); }

.fade-enter-active, .fade-leave-active { transition: opacity 0.25s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>