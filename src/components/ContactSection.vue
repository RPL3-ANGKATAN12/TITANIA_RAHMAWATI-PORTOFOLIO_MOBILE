<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="contact-inner">
        <div class="contact-left">
          <p class="section-label">Contact</p>
          <h2 class="section-title">Mari<br><em>berkolaborasi</em></h2>
          <div class="gold-line"></div>
          <p class="contact-text">
            Punya proyek menarik atau sekadar ingin ngobrol soal teknologi? Saya selalu terbuka untuk peluang baru.
          </p>
          <div class="contact-links">
            <a href="mailto:your@email.com" class="contact-link">
              <span class="link-label">Email</span>
              <span class="link-val">titaniaimud@email.com</span>
            </a>
            <a href="https://linkedin.com/in/yourname" class="contact-link" target="_blank">
              <span class="link-label">LinkedIn</span>
              <span class="link-val">linkedin.com/in/Titania</span>
            </a>
            <a href="https://github.com/yourname" class="contact-link" target="_blank">
              <span class="link-label">GitHub</span>
              <span class="link-val">github.com/Titania</span>
            </a>
          </div>
        </div>
        <div class="contact-right">
          <form class="contact-form" @submit.prevent="handleSubmit">
            <div class="form-group">
              <label>Nama</label>
              <input v-model="form.name" type="text" placeholder="Titania Rahmawati" />
            </div>
            <div class="form-group">
              <label>Email</label>
              <input v-model="form.email" type="email" placeholder="titaniaimud@gmail.com" />
            </div>
            <div class="form-group">
              <label>Pesan</label>
              <textarea v-model="form.message" rows="5" placeholder="Ceritakan proyekmu..."></textarea>
            </div>
            <button type="submit" class="submit-btn">
              {{ sent ? 'Pesan Terkirim ✓' : 'Kirim Pesan' }}
            </button>
          </form>
        </div>
      </div>
    </div>
    <footer class="footer">
      <div class="container footer-inner">
        <span class="footer-copy">© 2026 Titania Rahmawati. All rights reserved.</span>
        <span class="footer-made">Built with Vue + Vite ⚡</span>
      </div>
    </footer>
  </section>
</template>

<script setup>
import { ref, reactive } from 'vue'

const sent = ref(false)
const form = reactive({ name: '', email: '', message: '' })

function handleSubmit() {
  if (!form.name || !form.email || !form.message) return
  sent.value = true
  setTimeout(() => { sent.value = false }, 3000)
  form.name = ''; form.email = ''; form.message = ''
}
</script>

<style scoped>
.contact-section { padding: 8rem 0 0; }
.contact-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  padding-bottom: 6rem;
}
.contact-left em {
  font-family: var(--font-display);
  font-style: italic;
  color: var(--gold);
}
.contact-text {
  font-size: 15px;
  color: var(--text-soft);
  line-height: 1.9;
  margin-bottom: 2.5rem;
}
.contact-links { display: flex; flex-direction: column; gap: 1rem; }
.contact-link {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--border-soft);
  transition: border-color 0.3s;
}
.contact-link:hover { border-color: var(--gold); }
.link-label {
  font-size: 10px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--text-muted);
}
.link-val {
  font-size: 13px;
  color: var(--text-soft);
  transition: color 0.3s;
}
.contact-link:hover .link-val { color: var(--gold); }

.contact-form { display: flex; flex-direction: column; gap: 1.25rem; }

.form-group { display: flex; flex-direction: column; gap: 0.4rem; }
.form-group label {
  font-size: 10px;
  letter-spacing: 2px;
  text-transform: uppercase;
  color: var(--text-muted);
}
.form-group input,
.form-group textarea {
  background: var(--bg2);
  border: 1px solid var(--border-soft);
  color: var(--text);
  font-family: var(--font-body);
  font-size: 14px;
  padding: 0.75rem 1rem;
  outline: none;
  resize: none;
  transition: border-color 0.3s;
  border-radius: 0;
}
.form-group input::placeholder,
.form-group textarea::placeholder { color: var(--text-muted); font-size: 13px; }
.form-group input:focus,
.form-group textarea:focus { border-color: var(--gold); }

.submit-btn {
  background: transparent;
  border: 1px solid var(--gold);
  color: var(--gold);
  font-family: var(--font-body);
  font-size: 12px;
  letter-spacing: 2px;
  text-transform: uppercase;
  padding: 0.9rem;
  cursor: pointer;
  transition: all 0.3s;
}
.submit-btn:hover {
  background: var(--gold);
  color: #0a0a0a;
}

.footer {
  border-top: 1px solid var(--border-soft);
  padding: 1.75rem 0;
}
.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.footer-copy, .footer-made {
  font-size: 12px;
  color: var(--text-muted);
}
</style>