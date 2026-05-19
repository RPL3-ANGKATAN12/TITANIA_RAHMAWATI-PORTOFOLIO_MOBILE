<template>
  <section id="about" class="about-section">
    <div class="container about-inner">
      <div class="about-left">
        <p class="section-label">About Me</p>
        <h2 class="section-title">Membangun dengan<br><em>presisi &amp; passion</em></h2>
        <div class="gold-line"></div>
        <p class="about-text">
          Saya adalah Web Developer dengan fokus pada pengalaman pengguna yang bersih dan performa tinggi. Saya percaya bahwa kode yang baik adalah kode yang tidak terlihat — yang bekerja mulus di balik layar.
        </p>
        <p class="about-text">
          Dengan pengalaman membangun aplikasi dari nol menggunakan teknologi modern, saya selalu berusaha menghadirkan solusi digital yang tidak hanya indah, tapi juga fungsional.
        </p>
        <div class="about-stats">
          <div class="stat" v-for="s in stats" :key="s.label">
            <span class="stat-num">{{ s.num }}</span>
            <span class="stat-label">{{ s.label }}</span>
          </div>
        </div>
      </div>
      <div class="about-right">
        <div class="about-card">
          <div class="card-header">
            <span class="card-dot red"></span>
            <span class="card-dot yellow"></span>
            <span class="card-dot green"></span>
          </div>
          <pre class="code-block"><span class="c-comment">// about.js</span>
<span class="c-key">const</span> <span class="c-var">developer</span> = {
  <span class="c-prop">name</span>:     <span class="c-str">"Titania Rahmawati"</span>,
  <span class="c-prop">role</span>:     <span class="c-str">"Web Developer"</span>,
  <span class="c-prop">location</span>: <span class="c-str">"Indonesia"</span>,
  <span class="c-prop">focus</span>:    <span class="c-str">"Frontend &amp; Fullstack"</span>,
  <span class="c-prop">loves</span>: [
    <span class="c-str">"Clean Code"</span>,
    <span class="c-str">"Elegant UI"</span>,
    <span class="c-str">"Fast Performance"</span>,
  ],
  <span class="c-prop">available</span>: <span class="c-bool">true</span>,
}
</pre>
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
  padding: 8rem 0;
  background: var(--bg2);
  border-top: 1px solid var(--border-soft);
  border-bottom: 1px solid var(--border-soft);
}
.about-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
}
.about-left em {
  font-family: var(--font-display);
  font-style: italic;
  color: var(--gold);
}
.about-text {
  font-size: 15px;
  color: var(--text-soft);
  line-height: 1.9;
  margin-bottom: 1rem;
}
.about-stats {
  display: flex;
  gap: 2.5rem;
  margin-top: 2.5rem;
  padding-top: 2rem;
  border-top: 1px solid var(--border-soft);
}
.stat { display: flex; flex-direction: column; }
.stat-num {
  font-family: var(--font-display);
  font-size: 2.2rem;
  font-weight: 300;
  color: var(--gold);
  line-height: 1;
}
.stat-label {
  font-size: 11px;
  letter-spacing: 1px;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-top: 4px;
}

.about-card {
  background: var(--bg3);
  border: 1px solid var(--border-soft);
  border-radius: 8px;
  overflow: hidden;
}
.card-header {
  display: flex;
  gap: 6px;
  padding: 0.75rem 1rem;
  border-bottom: 1px solid var(--border-soft);
}
.card-dot {
  width: 11px; height: 11px;
  border-radius: 50%;
}
.card-dot.red    { background: #ff5f57; }
.card-dot.yellow { background: #febc2e; }
.card-dot.green  { background: #28c840; }

.code-block {
  font-family: 'Courier New', monospace;
  font-size: 13px;
  line-height: 1.9;
  padding: 1.5rem;
  white-space: pre;
  overflow-x: auto;
}
.c-comment { color: #555; }
.c-key     { color: #c792ea; }
.c-var     { color: #82aaff; }
.c-prop    { color: #7db4d8; }
.c-str     { color: #c3e88d; }
.c-bool    { color: var(--gold); }
</style>