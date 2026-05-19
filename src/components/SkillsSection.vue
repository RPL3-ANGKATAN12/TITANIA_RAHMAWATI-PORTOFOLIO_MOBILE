<template>
  <section id="skills" class="skills-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Skills</p>
        <h2 class="section-title">Teknologi yang<br>saya kuasai</h2>
        <div class="gold-line"></div>
      </div>
      <div class="skills-grid">
        <div class="skill-group" v-for="group in skillGroups" :key="group.category">
          <h3 class="group-title">{{ group.category }}</h3>
          <div class="skill-list">
            <div class="skill-item" v-for="skill in group.items" :key="skill.name">
              <div class="skill-top">
                <span class="skill-name">{{ skill.name }}</span>
                <span class="skill-pct">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar">
                <div class="skill-fill" :style="{ width: skill.level + '%' }"></div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="tech-tags">
        <span class="tech-tag" v-for="t in techTags" :key="t">{{ t }}</span>
      </div>
    </div>
  </section>
</template>

<script setup>
const skillGroups = [
  {
    category: 'Frontend',
    items: [
      { name: 'Vue.js / Nuxt', level: 90 },
      { name: 'React / Next.js', level: 80 },
      { name: 'HTML & CSS', level: 95 },
      { name: 'Tailwind CSS', level: 88 },
    ]
  },
  {
    category: 'Backend',
    items: [
      { name: 'Node.js / Express', level: 78 },
      { name: 'Laravel / PHP', level: 72 },
      { name: 'REST API', level: 85 },
      { name: 'PostgreSQL', level: 70 },
    ]
  },
]

const techTags = [
  'TypeScript', 'Vite', 'Git', 'Docker', 'Figma',
  'Firebase', 'MongoDB', 'GraphQL', 'Linux', 'CI/CD'
]
</script>

<style scoped>
.skills-section { padding: 8rem 0; }

.section-header { margin-bottom: 4rem; }

.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  margin-bottom: 3rem;
}
.group-title {
  font-size: 11px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 1.5rem;
}
.skill-item { margin-bottom: 1.25rem; }
.skill-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 6px;
}
.skill-name { font-size: 14px; color: var(--text-soft); }
.skill-pct  { font-size: 12px; color: var(--text-muted); }

.skill-bar {
  height: 2px;
  background: var(--border-soft);
  border-radius: 1px;
  overflow: hidden;
}
.skill-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--gold), var(--gold-light));
  border-radius: 1px;
  transition: width 1s ease;
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  padding-top: 2.5rem;
  border-top: 1px solid var(--border-soft);
}
.tech-tag {
  font-size: 12px;
  letter-spacing: 1px;
  padding: 0.4rem 1rem;
  border: 1px solid var(--border);
  color: var(--text-muted);
  transition: all 0.3s;
}
.tech-tag:hover {
  border-color: var(--gold);
  color: var(--gold);
  background: var(--gold-dim);
}
</style>