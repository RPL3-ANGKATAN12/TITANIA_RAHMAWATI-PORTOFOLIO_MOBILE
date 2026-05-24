<template>
  <section id="contact" class="contact-section">
    <div class="container">
      <div class="contact-inner">
        <div class="contact-left">
          <p class="section-label">Get In Touch</p>
          <h2 class="section-title">Mari<br><em>berkolaborasi</em></h2>
          <div class="gold-line"></div>
          <p class="contact-text">
            Punya proyek menarik atau sekadar ingin ngobrol soal teknologi? 
            Saya selalu terbuka untuk peluang baru dan diskusi menarik.
          </p>
          
          <div class="contact-info-list">
            <div class="contact-info-item">
              <span class="info-icon">📞</span>
              <div>
                <span class="info-label">Phone</span>
                <span class="info-value">+62 812 3456 7890</span>
              </div>
            </div>
            <div class="contact-info-item">
              <span class="info-icon">✉️</span>
              <div>
                <span class="info-label">Email</span>
                <span class="info-value">titaniarahmawati513@gmail.com</span>
              </div>
            </div>
            <div class="contact-info-item">
              <span class="info-icon">📍</span>
              <div>
                <span class="info-label">Location</span>
                <span class="info-value">Indonesia</span>
              </div>
            </div>
          </div>

          <div class="contact-links">
            <a :href="'mailto:' + emailAddress" class="contact-link">
              <span class="link-label">Email</span>
              <span class="link-val">{{ emailAddress }}</span>
            </a>
            
            <a :href="'https://instagram.com/' + instagramUsername" class="contact-link" target="_blank">
              <span class="link-label">Instagram</span>
              <span class="link-val">@{{ instagramUsername }}</span>
            </a>
            
            <a :href="'https://linkedin.com/in/' + linkedinUsername" class="contact-link" target="_blank">
              <span class="link-label">LinkedIn</span>
              <span class="link-val">linkedin.com/in/{{ linkedinUsername }}</span>
            </a>
            
            <a :href="'https://github.com/' + githubUsername" class="contact-link" target="_blank">
              <span class="link-label">GitHub</span>
              <span class="link-val">github.com/{{ githubUsername }}</span>
            </a>
          </div>
        </div>
        
        <div class="contact-right">
          <form class="contact-form" @submit.prevent="handleSubmit">
            <div class="form-group">
              <label>Nama Lengkap</label>
              <input v-model="form.name" type="text" placeholder="Titania Rahmawati" />
            </div>
            <div class="form-group">
              <label>Alamat Email</label>
              <input v-model="form.email" type="email" placeholder="email@example.com" />
            </div>
            <div class="form-group">
              <label>Pesan</label>
              <textarea v-model="form.message" rows="4" placeholder="Ceritakan proyek atau pertanyaan Anda..."></textarea>
            </div>
            <button type="submit" class="submit-btn">
              Kirim Pesan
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

// AKUN MEDIA SOSIAL
const emailAddress = 'titaniarahmawati513@gmail.com'
const instagramUsername = 'tiitaaniiaaa'
const linkedinUsername = 'titania'
const githubUsername = 'titaniarahmawati'

const sent = ref(false)
const form = reactive({ name: '', email: '', message: '' })

function handleSubmit() {
  if (!form.name || !form.email || !form.message) {
    alert('Mohon isi semua field yang diperlukan')
    return
  }
  
  // Buka email client
  const subject = encodeURIComponent(`Pesan dari ${form.name} - Portfolio`)
  const body = encodeURIComponent(
    `Nama: ${form.name}\nEmail: ${form.email}\n\nPesan:\n${form.message}`
  )
  window.location.href = `mailto:${emailAddress}?subject=${subject}&body=${body}`
  
  // Reset form
  form.name = ''
  form.email = ''
  form.message = ''
  
  sent.value = true
  setTimeout(() => {
    sent.value = false
  }, 3000)
}
</script>

<style scoped>
.contact-section { 
  padding: 6rem 0 0; 
  background: #0a0908;
  display: block !important;
  visibility: visible !important;
}
.container { 
  max-width: 1280px; 
  margin: 0 auto; 
  padding: 0 1.5rem;
}
.contact-inner {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  padding-bottom: 5rem;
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
  font-size: clamp(1.8rem, 5vw, 2.5rem);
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
.contact-text { 
  font-size: 0.9rem; 
  color: #d4d4d4; 
  line-height: 1.8; 
  margin-bottom: 2rem; 
}
.contact-info-list { 
  margin-bottom: 2rem; 
  padding-bottom: 1rem; 
  border-bottom: 1px solid #1f1f1f; 
}
.contact-info-item { 
  display: flex; 
  align-items: center; 
  gap: 1rem; 
  margin-bottom: 1rem; 
}
.info-icon { font-size: 1.2rem; }
.info-label { 
  font-size: 0.65rem; 
  letter-spacing: 0.1em; 
  text-transform: uppercase; 
  color: #6b6b6b; 
  display: block; 
}
.info-value { 
  font-size: 0.85rem; 
  color: #d4d4d4; 
  display: block; 
}
.contact-links { 
  display: flex; 
  flex-direction: column; 
  gap: 0.75rem; 
}
.contact-link {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.75rem 0;
  border-bottom: 1px solid #1f1f1f;
  transition: all 0.3s;
  text-decoration: none;
  color: inherit;
}
.contact-link:hover { 
  border-color: #C19A38; 
  padding-left: 0.5rem;
}
.link-label { 
  font-size: 0.65rem; 
  letter-spacing: 0.15em; 
  text-transform: uppercase; 
  color: #6b6b6b; 
}
.link-val { 
  font-size: 0.85rem; 
  color: #d4d4d4; 
}
.contact-link:hover .link-label,
.contact-link:hover .link-val { 
  color: #C19A38; 
}
.contact-form { 
  display: flex; 
  flex-direction: column; 
  gap: 1.25rem; 
}
.form-group { 
  display: flex; 
  flex-direction: column; 
  gap: 0.4rem; 
}
.form-group label { 
  font-size: 0.65rem; 
  letter-spacing: 0.15em; 
  text-transform: uppercase; 
  color: #6b6b6b; 
}
.form-group input,
.form-group textarea {
  background: #0f0e0c;
  border: 1px solid #1f1f1f;
  color: #ffffff;
  font-family: 'Raleway', sans-serif;
  font-size: 0.85rem;
  padding: 0.75rem 1rem;
  outline: none;
  resize: none;
  transition: border-color 0.3s;
  border-radius: 4px;
}
.form-group input:focus,
.form-group textarea:focus { 
  border-color: #C19A38; 
}
.submit-btn {
  background: transparent;
  border: 1px solid #C19A38;
  color: #C19A38;
  font-family: 'Raleway', sans-serif;
  font-size: 0.7rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  padding: 0.9rem;
  cursor: pointer;
  transition: all 0.3s;
  border-radius: 4px;
}
.submit-btn:hover { 
  background: #C19A38; 
  color: #0a0a0a; 
}
.footer { 
  border-top: 1px solid #1f1f1f; 
  padding: 1.5rem 0; 
}
.footer-inner { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  flex-wrap: wrap; 
  gap: 1rem; 
}
.footer-copy, .footer-made { 
  font-size: 0.7rem; 
  color: #6b6b6b; 
}

@media (max-width: 768px) {
  .contact-section { padding: 4rem 0 0; }
  .container { padding: 0 1.25rem; }
  .contact-inner { grid-template-columns: 1fr; gap: 2rem; padding-bottom: 3rem; }
  .contact-link { flex-direction: column; align-items: flex-start; gap: 0.25rem; }
  .footer-inner { flex-direction: column; text-align: center; }
}
</style>