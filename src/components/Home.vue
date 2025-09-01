<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const motto = ref("Life is like riding a bicycle. To keep your balance, you must keep moving.")
const githubLink = ref("https://github.com/qianzhouyu594-ai") 
const wechatId = ref("13921487856") // TODO: Replace with actual WeChat ID
const email = ref("13921487856@163.com") // TODO: Replace with actual email

const currentDate = ref('')
let dateInterval: number | undefined

const updateDate = () => {
  currentDate.value = new Date().toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    weekday: 'long',
  })
}

onMounted(() => {
  updateDate()
  dateInterval = setInterval(updateDate, 1000 * 60) // Update every minute
})

onUnmounted(() => {
  if (dateInterval) {
    clearInterval(dateInterval)
  }
})
</script>

<template>
  <div class="personal-page">
    <!-- 动态背景元素 -->
    <div class="background-animations">
      <div class="floating-cloud cloud-1"></div>
      <div class="floating-cloud cloud-2"></div>
      <div class="floating-cloud cloud-3"></div>
      <div class="floating-star star-1">⭐</div>
      <div class="floating-star star-2">✨</div>
      <div class="floating-star star-3">🌟</div>
      <div class="floating-heart heart-1">💚</div>
      <div class="floating-heart heart-2">💙</div>
      <div class="floating-circle circle-1"></div>
      <div class="floating-circle circle-2"></div>
    </div>
    <!-- 顶部导航栏 -->
    <nav class="navbar">
      <div class="logo">Kaumi</div>
      <ul class="nav-menu">
        <li><a href="#about">About</a></li>
        <li><a href="#projects">Projects</a></li>
      </ul>
    </nav>
    <!-- Hero 主视觉区 -->
    <section class="hero">
      <div class="hero-left">
        <div class="hero-avatar">
          <img src="https://via.placeholder.com/120x120/5b7c8d/ffffff?text=Avatar" alt="Kaumi Avatar" />
          <div class="hero-emoji">✨🐰🌸</div>
        </div>
      </div>
      <div class="hero-right">
        <h1 class="hero-title">Hi, I'm <span class="hero-name">Kaumi</span> <span class="hero-wave">👋</span></h1>
        <p class="hero-desc">A cute and creative front-end developer who loves design, code, and all things kawaii!</p>
      </div>
    </section>
    <!-- About Me 卡片区 -->
    <section id="about" class="about-section">
      <div class="about-card twocol">
        <div class="about-left">
          <h2>About Me</h2>
          <p>Hi! I’m Kaumi, a passionate front-end developer who loves pastel colors, cute design, and creative coding. I enjoy building beautiful, user-friendly web experiences and sharing positive energy with the world!<br/>Hobbies: Coding, drawing, cats, desserts, travel.</p>
        </div>
        <div class="about-right">
          <h2>Connect with Me</h2>
          <div class="links-grid about-links">
            <a :href="githubLink" target="_blank" rel="noopener noreferrer" class="social-link">
              <i class="fab fa-github"></i> GitHub
            </a>
            <span class="social-item">
              <i class="fab fa-weixin"></i> WeChat: {{ wechatId }}
            </span>
            <span class="social-item">
              <i class="fas fa-envelope"></i> Email: {{ email }}
            </span>
          </div>
        </div>
      </div>
    </section>
    <!-- Projects 卡片区 -->
    <section id="projects" class="projects-section">
      <h2 class="projects-title">Projects</h2>
      <div class="projects-list">
        <div class="project-card project-pink">
          <div class="project-icon"><i class="fas fa-paw"></i></div>
          <div class="project-content">
            <h3>Cute Cat Gallery</h3>
            <p>A gallery app for cat lovers, with adorable UI and smooth experience.</p>
          </div>
        </div>
        <div class="project-card project-blue">
          <div class="project-icon"><i class="fas fa-ice-cream"></i></div>
          <div class="project-content">
            <h3>Dessert Diary</h3>
            <p>Record and share your favorite desserts, with pastel color themes.</p>
          </div>
        </div>
        <div class="project-card project-yellow">
          <div class="project-icon"><i class="fas fa-star"></i></div>
          <div class="project-content">
            <h3>Starry Night Blog</h3>
            <p>A personal blog with starry backgrounds and kawaii elements.</p>
          </div>
        </div>
        <!-- <div class="project-card project-purple">
          <div class="project-icon"><i class="fas fa-bolt"></i></div>
          <div class="project-content">
            <h3>Quick Note</h3>
            <p>Take notes quickly with a cute, minimal interface and emoji support.</p>
          </div>
        </div> -->
      </div>
    </section>
    <!-- 可爱风格页脚 -->
    <footer class="cute-footer">
      <span class="footer-icon"><i class="fas fa-heart"></i></span>
      <span class="footer-icon"><i class="fas fa-star"></i></span>
      <span class="footer-icon"><i class="fas fa-cat"></i></span>
      <span class="footer-icon"><i class="fas fa-ice-cream"></i></span>
      <span class="footer-icon"><i class="fas fa-paw"></i></span>
      <span class="footer-text">&copy; {{ new Date().getFullYear() }} Kaumi. All rights reserved.</span>
    </footer>
  </div>
</template>

<style scoped>
:root {
  --primary-color: #87CEEB; /* Sky Blue */
  --secondary-color: #90EE90; /* Light Green */
  --text-color: #333;
  --background-color: #F8F8F8;
  --card-background: #FFFFFF;
  --shadow-color: rgba(0, 0, 0, 0.1);
}

/* 动态背景样式 */
.background-animations {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: -1;
  overflow: hidden;
}

.floating-cloud {
  position: absolute;
  width: 60px;
  height: 30px;
  background: var(--color-light-blue);
  border-radius: 30px;
  opacity: 0.6;
  animation: float 8s ease-in-out infinite;
}

.floating-cloud::before,
.floating-cloud::after {
  content: '';
  position: absolute;
  background: var(--color-light-blue);
  border-radius: 50%;
}

.floating-cloud::before {
  width: 30px;
  height: 30px;
  top: -15px;
  left: 10px;
}

.floating-cloud::after {
  width: 25px;
  height: 25px;
  top: -10px;
  right: 10px;
}

.cloud-1 {
  top: 20%;
  left: 10%;
  animation-delay: 0s;
}

.cloud-2 {
  top: 60%;
  right: 15%;
  animation-delay: 2s;
}

.cloud-3 {
  top: 80%;
  left: 20%;
  animation-delay: 4s;
}

.floating-star {
  position: absolute;
  font-size: 1.5rem;
  animation: twinkle 3s ease-in-out infinite;
}

.star-1 {
  top: 15%;
  right: 25%;
  animation-delay: 0s;
}

.star-2 {
  top: 45%;
  left: 8%;
  animation-delay: 1s;
}

.star-3 {
  top: 75%;
  right: 10%;
  animation-delay: 2s;
}

.floating-heart {
  position: absolute;
  font-size: 1.2rem;
  animation: float 6s ease-in-out infinite;
}

.heart-1 {
  top: 30%;
  left: 5%;
  animation-delay: 1s;
}

.heart-2 {
  top: 70%;
  right: 5%;
  animation-delay: 3s;
}

.floating-circle {
  position: absolute;
  border-radius: 50%;
  opacity: 0.3;
  animation: float 10s ease-in-out infinite;
}

.circle-1 {
  width: 40px;
  height: 40px;
  background: var(--color-light-green);
  top: 25%;
  right: 8%;
  animation-delay: 0s;
}

.circle-2 {
  width: 30px;
  height: 30px;
  background: var(--color-light-blue);
  top: 85%;
  left: 15%;
  animation-delay: 5s;
}

@keyframes float {
  0%, 100% {
    transform: translateY(0px) rotate(0deg);
  }
  50% {
    transform: translateY(-20px) rotate(5deg);
  }
}

@keyframes twinkle {
  0%, 100% {
    opacity: 0.6;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.2);
  }
}

/* 确保主内容在背景之上 */
.personal-page {
  position: relative;
  z-index: 1;
}

.navbar {
  width: 100%;
  max-width: 900px;
  margin: 0 auto 2.5rem auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.2rem 2rem 1.2rem 1.2rem;
  border-radius: var(--radius-lg);
  background: var(--color-white);
  box-shadow: var(--shadow-main);
  position: sticky;
  top: 0;
  z-index: 20;
}
.logo {
  font-family: 'Poppins', 'Nunito', cursive, sans-serif;
  font-size: 2.1rem;
  font-weight: 700;
  color: var(--color-green);
  letter-spacing: 2px;
  text-shadow: 0 2px 8px var(--color-light-gray);
  user-select: none;
  font-style: italic;
}
.nav-menu {
  display: flex;
  gap: 1.2rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
.nav-menu li {
  display: flex;
}
.nav-menu a {
  display: block;
  padding: 0.5rem 1.2rem;
  border-radius: var(--radius-md);
  background: var(--color-light-green);
  color: var(--color-white);
  font-weight: 600;
  font-size: 1.05rem;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(168, 196, 176, 0.2);
  transition: background 0.2s, transform 0.2s, color 0.2s;
}
.nav-menu a:hover {
  background: var(--color-green);
  color: var(--color-white);
  transform: translateY(-2px) scale(1.06);
}
@media (max-width: 600px) {
  .navbar {
    flex-direction: column;
    gap: 0.8rem;
    padding: 0.8rem 0.5rem;
  }
  .logo {
    font-size: 1.4rem;
  }
  .nav-menu a {
    font-size: 0.98rem;
    padding: 0.4rem 0.8rem;
  }
}

.header {
  text-align: center;
  margin-bottom: 40px;
  padding: 20px;
  background-color: var(--card-background);
  border-radius: 15px;
  box-shadow: 0 4px 15px var(--shadow-color);
  width: 100%;
  max-width: 800px;
}

.avatar-container {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  overflow: hidden;
  margin: 0 auto 20px auto;
  border: 5px solid var(--primary-color);
  box-shadow: 0 0 0 7px var(--secondary-color);
}

.avatar {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

h1 {
  color: var(--primary-color);
  margin-bottom: 10px;
  font-size: 2.5em;
}

.motto {
  font-style: italic;
  margin-top: 0;
  color: #555;
  font-size: 1.1em;
}

.current-date {
  color: #777;
  font-size: 0.9em;
}

.hero {
  width: 100%;
  max-width: 900px;
  margin: 0 auto 2.5rem auto;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2.5rem;
  background: var(--color-white);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-main);
  padding: 2.5rem 2rem 2.5rem 2rem;
  position: relative;
}
.hero-left {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
.hero-avatar {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  background: var(--color-blue);
  box-shadow: 0 4px 24px 0 rgba(139, 163, 184, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  overflow: hidden;
}
.hero-avatar img {
  width: 120px;
  height: 120px;
  border-radius: 50%;
  object-fit: cover;
  background: var(--color-white);
  margin-top: 10px;
}
.hero-emoji {
  position: absolute;
  bottom: 10px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 1.5rem;
  color: var(--color-green);
  user-select: none;
}
.hero-right {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  justify-content: center;
  gap: 1.2rem;
}
.hero-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: var(--color-green);
  margin: 0 0 0.5rem 0;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.hero-name {
  color: var(--color-blue);
  font-weight: 900;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.hero-wave {
  font-size: 2.2rem;
  vertical-align: middle;
}
.hero-desc {
  font-size: 1.2rem;
  color: var(--color-gray);
  margin: 0 0 1.2rem 0;
  font-family: 'Nunito', Arial, sans-serif;
}
.hero-btn {
  display: inline-block;
  padding: 0.7rem 2.2rem;
  border-radius: var(--radius-md);
  background: var(--color-green);
  color: var(--color-white);
  font-weight: 700;
  font-size: 1.1rem;
  text-decoration: none;
  box-shadow: 0 2px 8px rgba(123, 168, 146, 0.2);
  transition: background 0.2s, transform 0.2s;
  margin-top: 0.5rem;
}
.hero-btn:hover {
  background: var(--color-blue);
  color: var(--color-white);
  transform: translateY(-2px) scale(1.06);
}
@media (max-width: 900px) {
  .hero { flex-direction: column; gap: 1.5rem; padding: 1.5rem 0.5rem; }
  .hero-left, .hero-right { align-items: center; text-align: center; }
  .hero-right { align-items: center; }
}

.main-content {
  display: grid;
  grid-template-columns: 1fr;
  gap: 30px;
  width: 100%;
  max-width: 800px;
}

.card {
  background-color: var(--card-background);
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 15px var(--shadow-color);
}

.card h2 {
  color: var(--primary-color);
  margin-top: 0;
  margin-bottom: 20px;
  font-size: 1.8em;
  border-bottom: 2px solid var(--secondary-color);
  padding-bottom: 10px;
}

.about-me p {
  line-height: 1.6;
  margin-bottom: 15px;
}

.links-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.social-link, .social-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 12px 18px;
  border-radius: 12px;
  background-color: var(--color-light-gray);
  color: var(--color-dark-gray);
  text-decoration: none;
  transition: background-color 0.3s ease, transform 0.3s ease;
  font-weight: bold;
  font-size: 1.05rem;
  box-shadow: 0 2px 8px rgba(108, 117, 125, 0.1);
}

.social-link:hover {
  background-color: var(--color-light-blue);
  color: var(--color-white);
  transform: translateY(-2px) scale(1.04);
}

.social-link i, .social-item i {
  color: var(--color-blue);
  font-size: 1.3em;
}

.footer {
  margin-top: 40px;
  padding: 20px;
  text-align: center;
  color: #777;
  font-size: 0.9em;
  width: 100%;
  max-width: 800px;
}

.about-section {
  width: 100%;
  max-width: 900px;
  margin: 0 auto 2.5rem auto;
  display: flex;
  justify-content: center;
}
.about-card {
  width: 100%;
  display: flex;
  align-items: stretch;
  gap: 2.2rem;
  background: var(--color-white);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-main);
  padding: 2.2rem 2rem;
  position: relative;
  min-height: 180px;
}
.about-card.twocol {
  flex-direction: row;
}
.about-left, .about-right {
  flex: 1;
  min-width: 200px;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.about-left h2, .about-right h2 {
  font-size: 1.5rem;
  color: var(--color-green);
  margin: 0 0 0.7rem 0;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.about-left p {
  font-size: 1.1rem;
  color: var(--color-dark-gray);
  margin: 0;
  line-height: 1.7;
  font-family: 'Nunito', Arial, sans-serif;
}
.about-links {
  margin-top: 0.5rem;
}
.links-grid.about-links {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.about-illustration {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.2rem;
  font-size: 2.5rem;
  color: #ffb6b9;
  opacity: 0.85;
}
.about-icon {
  display: inline-block;
  background: #fffbe7;
  border-radius: 50%;
  box-shadow: 0 2px 8px #ffd6a555;
  padding: 0.7rem;
  margin-bottom: 0.3rem;
}
.about-content {
  flex: 1;
  min-width: 200px;
}
.about-content h2 {
  font-size: 1.8em;
  color: var(--color-pink);
  margin: 0 0 0.7rem 0;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.about-content p {
  font-size: 1.1rem;
  color: #333;
  margin: 0;
  line-height: 1.7;
  font-family: 'Nunito', Arial, sans-serif;
}
@media (max-width: 900px) {
  .about-card { flex-direction: column; gap: 1.2rem; padding: 1.2rem 0.5rem; }
  .about-illustration { flex-direction: row; gap: 0.8rem; }
  .about-content h2 { font-size: 1.3rem; }
  .about-card.twocol { flex-direction: column; gap: 1.2rem; }
}

.projects-section {
  width: 100%;
  max-width: 900px;
  margin: 0 auto 2.5rem auto;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.projects-title {
  font-size: 2rem;
  color: var(--color-blue);
  margin-bottom: 1.5rem;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.projects-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 2rem;
  width: 100%;
}
.project-card {
  background: var(--color-white);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-main);
  padding: 2rem 1.2rem 1.2rem 1.2rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: transform 0.18s, box-shadow 0.18s;
  position: relative;
  min-height: 180px;
}
.project-card:hover {
  transform: translateY(-6px) scale(1.03);
  box-shadow: 0 8px 32px 0 rgba(139, 163, 184, 0.2);
}
.project-icon {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  color: var(--color-green);
  background: var(--color-light-gray);
  border-radius: 50%;
  box-shadow: 0 2px 8px rgba(108, 117, 125, 0.1);
  padding: 0.7rem;
}
.project-pink { background: var(--color-light-green); }
.project-blue { background: var(--color-light-blue); }
.project-yellow { background: var(--color-light-gray); }
.project-purple { background: linear-gradient(120deg, #c3b1e1 60%, #fffbe7 100%); }
.project-content h3 {
  font-size: 1.2rem;
  color: var(--color-green);
  margin: 0 0 0.5rem 0;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.project-content p {
  font-size: 1rem;
  color: var(--color-dark-gray);
  margin: 0;
  font-family: 'Nunito', Arial, sans-serif;
}
@media (max-width: 900px) {
  .projects-list { grid-template-columns: 1fr; gap: 1.2rem; }
}

.contact-section {
  width: 100%;
  max-width: 900px;
  margin: 0 auto 2.5rem auto;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.contact-card {
  display: flex;
  align-items: stretch;
  gap: 2.2rem;
  background: linear-gradient(120deg, #fffbe7 60%, #aee2ff 100%);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-main);
  padding: 2.2rem 2rem;
  position: relative;
  min-height: 220px;
  width: 100%;
  justify-content: space-between;
}
.contact-form {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}
.contact-form h2 {
  font-size: 2rem;
  color: var(--color-blue);
  margin: 0 0 0.7rem 0;
  font-family: 'Poppins', 'Nunito', Arial, sans-serif;
}
.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}
.form-group label {
  font-size: 1rem;
  color: var(--color-pink);
  font-weight: 600;
  margin-bottom: 0.1rem;
}
.form-group input,
.form-group textarea {
  border: none;
  border-radius: var(--radius-md);
  padding: 0.7rem 1rem;
  font-size: 1rem;
  font-family: 'Nunito', Arial, sans-serif;
  background: #fff;
  box-shadow: 0 2px 8px #ffd6a555;
  margin-bottom: 0.2rem;
  resize: none;
}
.form-group input:focus,
.form-group textarea:focus {
  outline: 2px solid var(--color-blue);
  background: #f0f8ff;
}
.contact-btn {
  align-self: flex-start;
  padding: 0.6rem 2rem;
  border-radius: var(--radius-md);
  background: linear-gradient(90deg, #ffb6b9 0%, #aee2ff 100%);
  color: #fff;
  font-weight: 700;
  font-size: 1.1rem;
  border: none;
  box-shadow: 0 2px 8px #ffd6a555;
  cursor: pointer;
  transition: background 0.2s, transform 0.2s;
  margin-top: 0.5rem;
}
.contact-btn:hover {
  background: linear-gradient(90deg, #aee2ff 0%, #ffb6b9 100%);
  color: var(--color-pink);
  transform: translateY(-2px) scale(1.06);
}
.contact-illustration {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 160px;
  max-width: 200px;
}
.contact-illustration img {
  width: 100%;
  max-width: 180px;
  border-radius: var(--radius-lg);
  box-shadow: 0 2px 8px #ffd6a555;
  background: #fff;
}
@media (max-width: 900px) {
  .contact-card { flex-direction: column; gap: 1.2rem; align-items: center; }
  .contact-illustration { min-width: 100px; max-width: 120px; }
}

@media (min-width: 768px) {
  .main-content {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 480px) {
  h1 {
    font-size: 2em;
  }

  .card {
    padding: 20px;
  }

  .links-grid {
    grid-template-columns: 1fr;
  }
}
.cute-footer {
  margin: 2.5rem auto 0 auto;
  padding: 1.2rem 0 0.5rem 0;
  text-align: center;
  color: var(--color-green);
  font-size: 1.1em;
  width: 100%;
  max-width: 900px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: var(--color-white);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-main);
}
.footer-icon {
  font-size: 1.3em;
  margin: 0 2px;
  color: var(--color-blue);
  filter: drop-shadow(0 1px 2px var(--color-light-gray));
}
.footer-text {
  color: var(--color-gray);
  margin-left: 8px;
  font-size: 0.98em;
  font-family: 'Nunito', Arial, sans-serif;
}
@media (max-width: 600px) {
  .cute-footer { font-size: 0.98em; gap: 5px; padding: 0.7rem 0 0.3rem 0; }
  .footer-icon { font-size: 1.1em; }
}
.about-links {
  margin-top: 0.5rem;
}
.links-grid.about-links {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}
.projects-section, .cute-footer, .hero {
  width: 100%;
  max-width: 900px;
  margin-left: auto;
  margin-right: auto;
}
</style>
