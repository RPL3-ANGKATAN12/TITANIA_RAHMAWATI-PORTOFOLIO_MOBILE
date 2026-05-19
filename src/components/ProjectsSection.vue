<template>
  <section id="projects" class="projects-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Projects</p>
        <h2 class="section-title">Karya pilihan</h2>
        <div class="gold-line"></div>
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
  padding: 8rem 0;
  background: var(--bg2);
  border-top: 1px solid var(--border-soft);
  border-bottom: 1px solid var(--border-soft);
}
.section-header { margin-bottom: 3rem; }

.project-card {
  display: grid;
  grid-template-columns: 60px 1fr auto;
  gap: 2rem;
  align-items: center;
  padding: 2rem 0;
  border-bottom: 1px solid var(--border-soft);
  transition: all 0.3s;
}
.project-card:hover { padding-left: 1rem; }
.project-card:first-child { border-top: 1px solid var(--border-soft); }

.project-num {
  font-family: var(--font-display);
  font-size: 1.8rem;
  font-weight: 300;
  color: var(--border);
  transition: color 0.3s;
}
.project-card:hover .project-num { color: var(--gold); }

.project-tags {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 0.5rem;
}
.tag {
  font-size: 10px;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--gold);
  background: var(--gold-dim);
  padding: 3px 10px;
}
.project-title {
  font-family: var(--font-display);
  font-size: 1.4rem;
  font-weight: 400;
  margin-bottom: 0.4rem;
}
.project-desc {
  font-size: 13px;
  color: var(--text-muted);
  line-height: 1.7;
  max-width: 480px;
}
.project-links {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  min-width: 110px;
}
.link-btn {
  font-size: 12px;
  letter-spacing: 1px;
  text-align: center;
  padding: 0.5rem 1rem;
  border: 1px solid var(--gold);
  color: var(--gold);
  transition: all 0.3s;
}
.link-btn:hover {
  background: var(--gold);
  color: #0a0a0a;
}
.link-btn.ghost {
  border-color: var(--border-soft);
  color: var(--text-muted);
}
.link-btn.ghost:hover {
  border-color: var(--border);
  color: var(--text);
  background: transparent;
}
</style>