<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Portfolio</p>
        <h2 class="section-title">Karya<br><em>pilihan</em></h2>
        <div class="gold-line"></div>
        <p class="section-desc">Beberapa project yang telah saya kerjakan</p>
      </div>
      
      <div class="projects-list">
        <div
          class="project-card"
          v-for="(project, i) in projects"
          :key="project.title"
        >
          <div class="project-num">{{ String(i + 1).padStart(2, '0') }}</div>
          <div class="project-info">
            <div class="project-tags">
              <span class="tag" v-for="t in project.tags" :key="t">{{ t }}</span>
            </div>
            <h3 class="project-title">{{ project.title }}</h3>
            <p class="project-desc">{{ project.desc }}</p>
          </div>
          <div class="project-links">
            <a :href="project.demo" class="link-btn" target="_blank">Live Demo ↗</a>
            <a :href="project.github" class="link-btn ghost" target="_blank">GitHub</a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: 'E-Commerce Platform',
    desc: 'Platform belanja online full-stack dengan fitur autentikasi, cart, dan payment gateway.',
    tags: ['Vue.js', 'Node.js', 'PostgreSQL'],
    demo: '#', github: '#'
  },
  {
    title: 'Dashboard Analytics',
    desc: 'Dashboard data real-time dengan visualisasi interaktif untuk monitoring bisnis.',
    tags: ['React', 'TypeScript', 'Chart.js'],
    demo: '#', github: '#'
  },
  {
    title: 'Portfolio CMS',
    desc: 'Content Management System custom untuk pengelolaan portofolio dengan admin panel.',
    tags: ['Nuxt.js', 'Laravel', 'MySQL'],
    demo: '#', github: '#'
  },
  {
    title: 'Mobile Banking App',
    desc: 'Antarmuka aplikasi perbankan mobile dengan UX yang intuitif dan keamanan tinggi.',
    tags: ['Vue.js', 'Tailwind', 'Firebase'],
    demo: '#', github: '#'
  },
]
</script>

<style scoped>
.projects-section {
  padding: 6rem 0;
  background: #0f0e0c;
  border-top: 1px solid #1f1f1f;
  border-bottom: 1px solid #1f1f1f;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

@media (max-width: 768px) {
  .projects-section { padding: 4rem 0; }
  .container { padding: 0 1.25rem; }
}

.section-header { margin-bottom: 2.5rem; }
.section-label {
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #C19A38;
  margin-bottom: 1rem;
}
.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(1.8rem, 5vw, 2.5rem);
  font-weight: 400;
  line-height: 1.2;
  margin-bottom: 1rem;
}
.section-title em { font-style: italic; color: #C19A38; }
.section-desc { font-size: 0.85rem; color: #6b6b6b; margin-top: 1rem; }
.gold-line { width: 50px; height: 2px; background: #C19A38; }

.project-card {
  display: grid;
  grid-template-columns: 50px 1fr auto;
  gap: 1.5rem;
  align-items: center;
  padding: 1.75rem 0;
  border-bottom: 1px solid #1f1f1f;
  transition: all 0.3s;
}

@media (max-width: 768px) {
  .project-card {
    grid-template-columns: 40px 1fr;
    grid-template-rows: auto auto;
    gap: 1rem;
  }
  .project-links { grid-column: 2 / -1; flex-direction: row; }
}

.project-card:first-child { border-top: 1px solid #1f1f1f; }
.project-card:hover { padding-left: 0.75rem; }
.project-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.5rem;
  font-weight: 300;
  color: #2a2a2a;
  transition: color 0.3s;
}
.project-card:hover .project-num { color: #C19A38; }
.project-tags { display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 0.5rem; }
.tag {
  font-size: 0.6rem;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: #C19A38;
  background: rgba(193, 154, 56, 0.1);
  padding: 0.2rem 0.6rem;
  border-radius: 2px;
}
.project-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.2rem;
  font-weight: 500;
  margin-bottom: 0.4rem;
  color: #ffffff;
}
.project-desc {
  font-size: 0.8rem;
  color: #6b6b6b;
  line-height: 1.6;
  max-width: 480px;
}
.project-links {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  min-width: 110px;
}
@media (max-width: 768px) {
  .project-links { flex-direction: row; min-width: auto; }
}
.link-btn {
  font-size: 0.7rem;
  letter-spacing: 0.05em;
  text-align: center;
  padding: 0.4rem 1rem;
  border: 1px solid #C19A38;
  color: #C19A38;
  transition: all 0.3s;
  display: inline-block;
  text-decoration: none;
}
.link-btn:hover { background: #C19A38; color: #0a0a0a; }
.link-btn.ghost {
  border-color: #1f1f1f;
  color: #6b6b6b;
}
.link-btn.ghost:hover {
  border-color: #2a2a2a;
  color: #d4d4d4;
  background: transparent;
}
</style>