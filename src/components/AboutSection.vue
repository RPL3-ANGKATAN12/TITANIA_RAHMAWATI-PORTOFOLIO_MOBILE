<template>
  <section id="about" class="about-section">
    <div class="container about-inner">
      <div class="about-left">
        <p class="section-label">About Me</p>
        <h2 class="section-title">Tentang<br><em>diriku</em></h2>
        <div class="gold-line"></div>
        <p class="about-text">
          Saya <strong>Titania</strong>, seorang Web Developer dengan fokus pada pengalaman pengguna yang bersih dan performa tinggi. Saya percaya bahwa kode yang baik adalah kode yang tidak terlihat — yang bekerja mulus di balik layar.
        </p>
        <p class="about-text">
          Dengan pengalaman membangun aplikasi dari nol menggunakan teknologi modern seperti Vue.js, React, dan Node.js, saya selalu berusaha menghadirkan solusi digital yang tidak hanya indah, tapi juga fungsional dan mudah digunakan.
        </p>
        
        <div class="about-info-grid">
          <div class="info-item">
            <span class="info-label">📍 Lokasi</span>
            <span class="info-value">Indonesia</span>
          </div>
          <div class="info-item">
            <span class="info-label">📧 Email</span>
            <span class="info-value">titania@gmail.com</span>
          </div>
          <div class="info-item">
            <span class="info-label">🎓 Pendidikan</span>
            <span class="info-value">S1 Informatika</span>
          </div>
          <div class="info-item">
            <span class="info-label">💼 Status</span>
            <span class="info-value">Freelance Available</span>
          </div>
        </div>

        <div class="about-stats">
          <div class="stat" v-for="s in stats" :key="s.label">
            <span class="stat-num">{{ s.num }}</span>
            <span class="stat-label">{{ s.label }}</span>
          </div>
        </div>
      </div>
      
      <div class="about-right">
        <!-- FOTO ANDA -->
        <div class="about-photo">
          <div class="photo-frame">
            <img 
              src="/src/assets/akuuu.jpeg" 
              alt="Alwi"
              class="profile-photo"
            />
            <div class="photo-glow"></div>
          </div>
        </div>
        
        <div class="about-card">
          <div class="card-header">
            <span class="card-dot red"></span>
            <span class="card-dot yellow"></span>
            <span class="card-dot green"></span>
            <span class="card-title">about.js</span>
          </div>
          <pre class="code-block"><span class="c-comment">// about.js</span>
<span class="c-key">const</span> <span class="c-var">developer</span> = {
  <span class="c-prop">name</span>:     <span class="c-str">"Titania"</span>,
  <span class="c-prop">role</span>:     <span class="c-str">"Web Developer"</span>,
  <span class="c-prop">location</span>: <span class="c-str">"Indonesia"</span>,
  <span class="c-prop">focus</span>:    <span class="c-str">"Frontend &amp; Fullstack"</span>,
  <span class="c-prop">loves</span>: [
    <span class="c-str">"Clean Code"</span>,
    <span class="c-str">"Elegant UI"</span>,
    <span class="c-str">"Fast Performance"</span>,
  ],
  <span class="c-prop">available</span>: <span class="c-bool">true</span>,
}</pre>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const stats = [
  { num: '2+', label: 'Tahun Pengalaman' },
  { num: '15+', label: 'Proyek Selesai' },
  { num: '10+', label: 'Klien Puas' },
]
</script>

<style scoped>
.about-section {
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
  .about-section { padding: 4rem 0; }
  .container { padding: 0 1.25rem; }
}

.about-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: start;
}

@media (max-width: 768px) {
  .about-inner { grid-template-columns: 1fr; gap: 2rem; }
}

.section-label {
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #C19A38;
  margin-bottom: 1rem;
}

.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2rem, 5vw, 2.8rem);
  font-weight: 400;
  line-height: 1.2;
  margin-bottom: 1rem;
}

.section-title em {
  font-style: italic;
  color: #C19A38;
}

.gold-line {
  width: 50px;
  height: 2px;
  background: #C19A38;
  margin: 1.5rem 0;
}

.about-text {
  font-size: 0.9rem;
  color: #d4d4d4;
  line-height: 1.8;
  margin-bottom: 1rem;
}

.about-text strong { color: #C19A38; }

.about-info-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
  margin: 1.5rem 0;
  padding: 1rem 0;
  border-top: 1px solid #1f1f1f;
  border-bottom: 1px solid #1f1f1f;
}

.info-item { display: flex; flex-direction: column; gap: 0.25rem; }
.info-label { font-size: 0.65rem; letter-spacing: 0.1em; text-transform: uppercase; color: #6b6b6b; }
.info-value { font-size: 0.85rem; color: #d4d4d4; }

.about-stats {
  display: flex;
  gap: 2rem;
  margin-top: 1.5rem;
}

.stat { display: flex; flex-direction: column; }
.stat-num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.8rem;
  font-weight: 300;
  color: #C19A38;
  line-height: 1;
}
.stat-label {
  font-size: 0.65rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #6b6b6b;
  margin-top: 0.25rem;
}

.about-right { display: flex; flex-direction: column; gap: 1.5rem; }
.about-photo { display: flex; justify-content: center; }

.photo-frame {
  position: relative;
  width: 220px;
  height: 220px;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid #C19A38;
  box-shadow: 0 0 30px rgba(193, 154, 56, 0.2);
}

@media (max-width: 768px) {
  .photo-frame { width: 180px; height: 180px; }
}

.profile-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.photo-glow {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, rgba(193, 154, 56, 0.2), transparent);
  pointer-events: none;
}

.about-card {
  background: #141210;
  border: 1px solid #1f1f1f;
  border-radius: 12px;
  overflow: hidden;
}

.card-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1rem;
  background: rgba(0, 0, 0, 0.2);
  border-bottom: 1px solid #1f1f1f;
}

.card-dot { width: 12px; height: 12px; border-radius: 50%; }
.card-dot.red { background: #ff5f57; }
.card-dot.yellow { background: #febc2e; }
.card-dot.green { background: #28c840; }
.card-title { font-size: 0.75rem; color: #6b6b6b; margin-left: 0.5rem; }

.code-block {
  font-family: 'Courier New', monospace;
  font-size: 0.75rem;
  line-height: 1.8;
  padding: 1.25rem;
  white-space: pre-wrap;
  overflow-x: auto;
  background: #141210;
  margin: 0;
}

@media (max-width: 768px) {
  .code-block { font-size: 0.7rem; padding: 1rem; }
}

.c-comment { color: #6a9955; }
.c-key { color: #569cd6; }
.c-var { color: #9cdcfe; }
.c-prop { color: #dcdcaa; }
.c-str { color: #ce9178; }
.c-bool { color: #c586c0; }
</style>