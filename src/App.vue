<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'
import { onMounted, onBeforeUnmount } from 'vue'

// 全局星星动效
let starCanvas = null
let ctx = null
const colors = ['#ff5e57', '#ffd500', '#00ffae', '#00c3ff', '#ff00ea', '#aaff00']
let stars = []
let animationId = null

function createStar(x, y) {
  const color = colors[Math.floor(Math.random() * colors.length)]
  const size = Math.random() * 3 + 3 // 星星尺寸
  const angle = Math.random() * Math.PI * 2
  const vx = (Math.random() - 0.5) * 1.2
  const vy = Math.random() * 1 + 1.2
  const maxLife = 40 + Math.random() * 20
  stars.push({ x, y, vx, vy, size, color, angle, alpha: 0.9, life: 0, maxLife })
}

function drawStar(star) {
  if (!ctx) return
  ctx.save()
  ctx.globalAlpha = star.alpha
  ctx.translate(star.x, star.y)
  ctx.rotate(star.angle)
  ctx.beginPath()
  for (let i = 0; i < 5; i++) {
    ctx.lineTo(Math.cos((18 + i * 72) / 180 * Math.PI) * star.size,
               -Math.sin((18 + i * 72) / 180 * Math.PI) * star.size)
    ctx.lineTo(Math.cos((54 + i * 72) / 180 * Math.PI) * (star.size / 2.5),
               -Math.sin((54 + i * 72) / 180 * Math.PI) * (star.size / 2.5))
  }
  ctx.closePath()
  ctx.fillStyle = star.color
  ctx.shadowColor = star.color
  ctx.shadowBlur = 8
  ctx.fill()
  ctx.restore()
}

function animateStars() {
  if (!ctx || !starCanvas) return
  ctx.clearRect(0, 0, starCanvas.width, starCanvas.height)
  for (let i = stars.length - 1; i >= 0; i--) {
    const star = stars[i]
    star.x += star.vx
    star.y += star.vy
    star.life++
    star.alpha = Math.max(0, 0.9 * (1 - star.life / star.maxLife))
    drawStar(star)
    if (star.life > star.maxLife) {
      stars.splice(i, 1)
    }
  }
  animationId = requestAnimationFrame(animateStars)
}

function handleMouseMove(e) {
  if (!starCanvas) return
  const rect = starCanvas.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  for (let i = 0; i < 1; i++) {
    createStar(x + Math.random() * 20 - 10, y + Math.random() * 20 - 10)
  }
}

onMounted(() => {
  setTimeout(() => {
    starCanvas = document.getElementById('star-canvas')
    if (starCanvas) {
      ctx = starCanvas.getContext('2d')
      starCanvas.width = window.innerWidth
      starCanvas.height = window.innerHeight
      window.addEventListener('resize', () => {
        if (starCanvas) {
          starCanvas.width = window.innerWidth
          starCanvas.height = window.innerHeight
        }
      })
      window.addEventListener('mousemove', handleMouseMove)
      animateStars()
    }
  }, 0)
})

onBeforeUnmount(() => {
  window.removeEventListener('mousemove', handleMouseMove)
  if (animationId) cancelAnimationFrame(animationId)
})
</script>

<template>
  <div class="app">
    <canvas id="star-canvas" style="position:fixed;left:0;top:0;pointer-events:none;z-index:9999;"></canvas>
    <header class="header">
      <h1 class="title">Starry Don's BLOG</h1>
      <nav class="nav">
        <RouterLink to="/" class="nav-link">首页</RouterLink>
        <template v-if="$route.path === '/'">
          <span class="nav-divider">|</span>
          <a href="#tech" class="nav-link">技术文章</a>
          <span class="nav-divider">|</span>
          <a href="#life" class="nav-link">生活闲聊</a>
          <span class="nav-divider">|</span>
        </template>
        <RouterLink to="/about" class="nav-link">关于</RouterLink>
      </nav>
    </header>
    <main class="main">
      <RouterView />
    </main>
    <footer class="footer">
      <p>© 2025 Starry Don's BLOG - 记录与分享</p>
    </footer>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.header {
  background-color: #2c3e50;
  color: white;
  padding: 1rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.title {
  margin: 0;
  font-size: 1.5rem;
}

.nav {
  display: flex;
  gap: 1rem;
  align-items: center;
}

.nav-divider {
  color: #fff;
  opacity: 0.5;
  margin: 0 0.2em;
}

.nav-link {
  color: white;
  text-decoration: none;
  padding: 0.5rem;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.nav-link:hover {
  background-color: #34495e;
}

.main {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 2rem;
  width: 100%;
  min-height: 60vh;
}

.footer {
  background-color: #2c3e50;
  color: white;
  text-align: center;
  padding: 1rem;
}
</style>
