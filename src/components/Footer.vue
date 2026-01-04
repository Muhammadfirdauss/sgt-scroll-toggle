<template>
  <footer ref="footer" class="footer">
    <div class="footer-bg">
      <span class="blob b1"></span>
      <span class="blob b2"></span>
      <span class="blob b3"></span>
    </div>

    <div class="footer-inner">
      <div class="footer-brand">
        <h3>SGT Scroll Demo</h3>
        <p>
          Interactive scroll-based interface crafted with Vue and GSAP
          ScrollTrigger.
        </p>
      </div>

      <div class="footer-links">
        <h4>Sections</h4>
        <ul>
          <li>Intro</li>
          <li>Discover</li>
          <li>Experience</li>
        </ul>
      </div>

      <div class="footer-meta">
        <h4>Built With</h4>
        <ul>
          <li>Vue.js</li>
          <li>GSAP</li>
          <li>ScrollTrigger</li>
        </ul>
      </div>
    </div>

    <div class="footer-bottom">
      © 2026 • Technical Test Submission
    </div>
  </footer>
</template>

<script>
export default {
  name: "MainFooter",
  mounted() {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          this.$refs.footer.classList.add("visible");
          observer.disconnect();
        }
      },
      {
        threshold: 0.2
      }
    );

    observer.observe(this.$refs.footer);
  }
};
</script>

<style scoped>
/* ===== BASE ===== */
.footer {
  position: relative;
  background: linear-gradient(180deg, #0f172a, #020617);
  color: #e5e7eb;
  /* DIKECILKAN: Padding atas dari 100px jadi 60px, bawah tetap 32px */
  padding: 60px 80px 32px;
  overflow: hidden;

  /* fade-in initial state */
  opacity: 0;
  transform: translateY(60px);
  transition: opacity 1.2s ease, transform 1.2s ease;
}

/* visible state */
.footer.visible {
  opacity: 1;
  transform: translateY(0);
}

/* ===== BACKGROUND BLOBS ===== */
.footer-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

.blob {
  position: absolute;
  width: 280px;
  height: 280px;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.35;
  animation: blobFloat 16s ease-in-out infinite;
}

.b1 { background: #38ef7d; top: 10%; left: 10%; }
.b2 { background: #396afc; bottom: 20%; right: 15%; animation-delay: 5s; }
.b3 { background: white; top: 50%; left: 60%; opacity: 0.15; animation-delay: 9s; }

/* ===== CONTENT ===== */
.footer-inner {
  position: relative;
  z-index: 2;
  max-width: 1200px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr;
  gap: 48px;
}

.footer-brand h3 {
  font-size: 20px; /* Diperkecil sedikit */
  margin-bottom: 12px;
  letter-spacing: 1px;
}

.footer-brand p {
  font-size: 14px; /* Diperkecil sedikit */
  opacity: 0.75;
  line-height: 1.6;
}

.footer-links h4,
.footer-meta h4 {
  font-size: 12px; /* Diperkecil sedikit */
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 15px;
  opacity: 0.8;
}

.footer-links ul,
.footer-meta ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-links li,
.footer-meta li {
  font-size: 14px; /* Diperkecil sedikit */
  margin-bottom: 10px;
  opacity: 0.7;
  transition: opacity 0.3s ease, transform 0.3s ease;
}

.footer-links li:hover,
.footer-meta li:hover {
  opacity: 1;
  transform: translateX(6px);
}

/* ===== BOTTOM ===== */
.footer-bottom {
  position: relative;
  z-index: 2;
  /* DIKECILKAN: Jarak garis atas dikurangi dari 72px ke 40px */
  margin-top: 40px; 
  padding-top: 20px;
  border-top: 1px solid rgba(255,255,255,0.08);
  text-align: center;
  font-size: 13px;
  opacity: 0.6;
}

/* ===== ANIMATION ===== */
@keyframes blobFloat {
  0% { transform: translate(0, 0); }
  50% { transform: translate(30px, -40px); }
  100% { transform: translate(0, 0); }
}

/* Responsif sederhana untuk layar kecil */
@media (max-width: 768px) {
  .footer { padding: 40px 30px 20px; }
  .footer-inner { grid-template-columns: 1fr; gap: 30px; }
}
</style>