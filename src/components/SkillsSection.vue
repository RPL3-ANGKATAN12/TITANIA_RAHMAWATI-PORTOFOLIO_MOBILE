<template>
  <section id="skills" class="skills-section">
    <div class="container">
      <div class="section-header">
        <p class="section-label">Skills & Tools</p>
        <h2 class="section-title">Teknologi yang<br><em>saya kuasai</em></h2>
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
    category: 'Frontend Development',
    items: [
      { name: 'Vue.js / Nuxt', level: 90 },
      { name: 'React / Next.js', level: 82 },
      { name: 'HTML5 & CSS3', level: 95 },
      { name: 'Tailwind CSS', level: 88 },
      { name: 'TypeScript', level: 75 },
    ]
  },
  {
    category: 'Backend & Database',
    items: [
      { name: 'Node.js / Express', level: 78 },
      { name: 'Laravel / PHP', level: 72 },
      { name: 'RESTful API', level: 85 },
      { name: 'PostgreSQL', level: 70 },
      { name: 'MongoDB', level: 65 },
    ]
  },
]

const techTags = [
  'Git', 'GitHub', 'Vite', 'Webpack', 'Docker', 
  'Figma', 'Firebase', 'GraphQL', 'Jest', 'Vercel',
  'Netlify', 'CI/CD', 'Linux', 'VS Code', 'Postman'
]
</script>

<style scoped>
.skills-section {
  padding: 6rem 0;
  background: #0a0908;
}

.container {
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

@media (max-width: 768px) {
  .skills-section { padding: 4rem 0; }
  .container { padding: 0 1.25rem; }
}

.section-header { margin-bottom: 3rem; }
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
.gold-line { width: 50px; height: 2px; background: #C19A38; margin-top: 1rem; }

.skills-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2.5rem;
  margin-bottom: 3rem;
}

@media (max-width: 768px) {
  .skills-grid { grid-template-columns: 1fr; gap: 2rem; }
}

.group-title {
  font-size: 0.8rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: #C19A38;
  margin-bottom: 1.5rem;
  padding-bottom: 0.5rem;
  border-bottom: 1px solid #1f1f1f;
}

.skill-item { margin-bottom: 1.25rem; }
.skill-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}
.skill-name { font-size: 0.85rem; color: #d4d4d4; }
.skill-pct { font-size: 0.7rem; color: #6b6b6b; }
.skill-bar { height: 3px; background: #1f1f1f; border-radius: 2px; overflow: hidden; }
.skill-fill {
  height: 100%;
  background: linear-gradient(90deg, #C19A38, #D4AF5A);
  border-radius: 2px;
  transition: width 1s ease;
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  padding-top: 2rem;
  border-top: 1px solid #1f1f1f;
}
.tech-tag {
  font-size: 0.7rem;
  letter-spacing: 0.05em;
  padding: 0.35rem 1rem;
  border: 1px solid #2a2a2a;
  color: #6b6b6b;
  transition: all 0.3s;
  cursor: default;
}
.tech-tag:hover {
  border-color: #C19A38;
  color: #C19A38;
  background: rgba(193, 154, 56, 0.1);
}
</style>