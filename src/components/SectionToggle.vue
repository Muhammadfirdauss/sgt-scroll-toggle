<template>
  <section class="wrapper galaxy">
    <div class="panel discover">
      <div class="stars layer1"></div>
      <div class="stars layer2"></div>

      <div class="content">
        <span class="tag">01</span>
        <transition name="fade-slide" mode="out-in">
          <div :key="activeDiscover" class="text-group">
            <h2 class="shimmer-title">{{ discoverSteps[activeDiscover].title }}</h2>
            <p>{{ discoverSteps[activeDiscover].text }}</p>
          </div>
        </transition>
      </div>

      <div class="image-container">
        <transition name="fade-image" mode="out-in">
          <img
            :key="discoverSteps[activeDiscover].image"
            :src="discoverSteps[activeDiscover].image"
            class="main-img"
          />
        </transition>
      </div>
    </div>

    <div class="panel experience">
      <div class="stars layer1"></div>
      <div class="stars layer2"></div>

      <div class="content">
        <span class="tag">02</span>
        <transition name="fade-slide" mode="out-in">
          <div :key="activeExperience" class="text-group">
            <h2 class="shimmer-title">{{ experienceSteps[activeExperience].title }}</h2>
            <p>{{ experienceSteps[activeExperience].text }}</p>
          </div>
        </transition>
      </div>

      <div class="image-container">
        <transition name="fade-image" mode="out-in">
          <img
            :key="experienceSteps[activeExperience].image"
            :src="experienceSteps[activeExperience].image"
            class="main-img"
          />
        </transition>
      </div>
    </div>
  </section>
</template>

<script>
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);

export default {
  name: "SectionToggle",
  data() {
    return {
      activeDiscover: 0,
      activeExperience: 0,
      discoverSteps: [
        { title: "Discover", text: "Exploring the universe of user needs and possibilities.", image: "https://images.unsplash.com/photo-1519389950473-47ba0277781c" },
        { title: "Analyze", text: "Finding patterns hidden within complexity.", image: "https://images.unsplash.com/photo-1559028012-481c04fa702d" },
        { title: "Design", text: "Shaping clarity from the vastness of ideas.", image: "https://images.unsplash.com/photo-1522202176988-66273c2fd55f" }
      ],
      experienceSteps: [
        { title: "Experience", text: "Creating smooth journeys through digital space.", image: "https://images.unsplash.com/photo-1552664730-d307ca884978" },
        { title: "Optimize", text: "Refining motion, performance, and flow.", image: "https://images.unsplash.com/photo-1517248135467-4c7edcad34c4" },
        { title: "Delight", text: "Leaving a memorable trace in the user’s mind.", image: "https://images.unsplash.com/photo-1492724441997-5dc865305da7" }
      ]
    };
  },
  mounted() {
    const panels = this.$el.querySelectorAll(".panel");
    panels.forEach((panel, index) => {
      ScrollTrigger.create({
        trigger: panel,
        pin: true,
        scrub: true,
        start: "top top",
        end: "+=300%",
        onUpdate: self => {
          const step = Math.min(2, Math.floor(self.progress * 3));
          if (index === 0) this.activeDiscover = step;
          else this.activeExperience = step;
        }
      });
    });
  }
};
</script>

<style scoped>
.wrapper { width: 100%; }

.panel {
  position: relative;
  height: 100vh;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  padding: 0 10%;
  color: #e5e7eb;
  overflow: hidden;
  background: #020617;
}

/* Background Effects */
.stars {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 1;
}
.layer1 { background-image: radial-gradient(1px 1px at 20% 30%, white, transparent), radial-gradient(1px 1px at 70% 60%, white, transparent); opacity: 0.3; }
.layer2 { background-image: radial-gradient(1.5px 1.5px at 10% 40%, white, transparent), radial-gradient(1px 1px at 80% 20%, white, transparent); opacity: 0.15; }

/* Content Styling */
.content { position: relative; z-index: 2; padding-right: 40px; }
.tag { color: #38ef7d; font-family: monospace; letter-spacing: 4px; margin-bottom: 20px; display: block; }
.shimmer-title {
  font-size: clamp(40px, 5vw, 64px);
  font-weight: 800;
  margin-bottom: 20px;
  background: linear-gradient(to right, #ffffff, #38ef7d, #ffffff);
  background-size: 200% auto;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  animation: shine 4s linear infinite;
}

.text-group p { font-size: 18px; line-height: 1.6; color: #94a3b8; }

/* Image Container */
.image-container { display: flex; justify-content: flex-end; position: relative; z-index: 2; }
.main-img {
  width: 100%;
  max-width: 500px;
  border-radius: 24px;
  box-shadow: 0 40px 100px rgba(0,0,0,0.6);
}

/* Transitions (Dihaluskan) */
.fade-slide-enter-active, .fade-slide-leave-active,
.fade-image-enter-active, .fade-image-leave-active {
  transition: all 0.7s cubic-bezier(0.4, 0, 0.2, 1);
}

.fade-slide-enter { opacity: 0; transform: translateX(-30px); }
.fade-slide-leave-to { opacity: 0; transform: translateX(30px); }

.fade-image-enter { opacity: 0; transform: scale(0.9) rotate(-2deg); }
.fade-image-leave-to { opacity: 0; transform: scale(1.1) rotate(2deg); }

@keyframes shine {
  to { background-position: 200% center; }
}

@media (max-width: 992px) {
  .panel { grid-template-columns: 1fr; text-align: center; }
  .image-container { display: none; }
}
</style>