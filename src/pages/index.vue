<template>
  <div>
    <Header />

    <section class="intro">
      <div class="shapes">
        <div ref="s1" class="shape s1"></div>
        <div ref="s2" class="shape s2"></div>
        <div ref="s3" class="shape s3"></div>
      </div>

      <div class="intro-content">
        <div class="intro-text">
          <p ref="sub" class="subtitle shiny-text">Scroll Interaction Demo By:</p>
          <h1 ref="title" class="shiny-text">
            Muhammad<br /><span class="highlight">Firdaus</span>
          </h1>
          <div ref="line" class="decor-line"></div>
        </div>

        <div ref="heroWrap" class="intro-image">
          <img
            ref="heroImg"
            src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f"
            alt="Hero Visual"
          />
        </div>
      </div>
    </section>

    <SectionToggle />
    <Footer />
  </div>
</template>

<script>
import Header from "@/components/Header.vue";
import SectionToggle from "@/components/SectionToggle.vue";
import Footer from "@/components/Footer.vue";
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export default {
  name: "HomePage",
  components: {
    Header,
    SectionToggle,
    Footer
  },
  mounted() {
    // 1. Entrance Timeline
    const tl = gsap.timeline({ defaults: { ease: "power4.out" } });

    tl.from(this.$refs.sub, { opacity: 0, x: -30, duration: 1, delay: 0.3 })
      .from(this.$refs.title, { opacity: 0, y: 50, duration: 1.2 }, "-=0.8")
      .from(this.$refs.line, { scaleX: 0, transformOrigin: "left", duration: 1 }, "-=0.8")
      .from(this.$refs.heroWrap, { opacity: 0, scale: 0.9, duration: 1.5 }, "-=1");

    // 2. Animasi Mengkilat (Shimmer Effect)
    // Kita menganimasikan posisi background gradient-nya
    gsap.to(".shiny-text", {
      backgroundPositionX: "200%",
      duration: 3,
      repeat: -1,
      ease: "linear"
    });

    // 3. Animasi Floating (Tetap dipertahankan agar dinamis)
    gsap.to(this.$refs.title, {
      y: -15,
      duration: 2,
      repeat: -1,
      yoyo: true,
      ease: "sine.inOut"
    });

    gsap.to(this.$refs.heroWrap, {
      y: 20,
      duration: 3,
      repeat: -1,
      yoyo: true,
      ease: "sine.inOut"
    });
  }
};
</script>

<style scoped>
.intro {
  position: relative;
  height: 100vh;
  background: radial-gradient(circle at 20% 30%, #1a3641 0%, #0f2027 100%);
  color: white;
  overflow: hidden;
  display: flex;
  align-items: center;
}

.intro-content {
  width: 100%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  padding: 0 80px;
  z-index: 2;
}

/* ===== SHINY TEXT EFFECT ===== */
.shiny-text {
  background: linear-gradient(
    to right,
    #ffffff 0%,
    #ffffff 40%,
    #38ef7d 50%, 
    #ffffff 60%,
    #ffffff 100%
  );
  background-size: 200% auto;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  display: inline-block;
}

.subtitle {
  font-size: 14px;
  letter-spacing: 5px;
  text-transform: uppercase;
  margin-bottom: 20px;
}

.intro-text h1 {
  font-size: 64px;
  line-height: 1.1;
  font-weight: 800;
  margin: 0;
}

/* Highlight tetap berwarna gradien hijau-biru */
.highlight {
  background: linear-gradient(to right, #38ef7d, #396afc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.decor-line {
  margin-top: 32px;
  width: 80px;
  height: 3px;
  background: #38ef7d;
}

.intro-image {
  display: flex;
  justify-content: flex-end;
}

.intro-image img {
  width: 100%;
  max-width: 550px;
  border-radius: 20px;
  box-shadow: 0 30px 60px rgba(0,0,0,0.5);
}

.shape {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.2;
}
.s1 { width: 400px; height: 400px; background: #38ef7d; top: -10%; left: -5%; }
.s2 { width: 350px; height: 350px; background: #396afc; bottom: 10%; right: 5%; }
.s3 { width: 250px; height: 250px; background: #ffffff; top: 40%; left: 40%; }
</style>