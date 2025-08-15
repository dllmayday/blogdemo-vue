<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import BlogPost from '@/components/BlogPost.vue'


type Category = '技术文章' | '生活闲聊'
interface Post {
  id: number
  title: string
  content: string
  date: string
  author: string
  category: Category
}

const posts = ref<Post[]>([
  {
    id: 1,
    title: '我的第一篇博客',
    content: '这是我在这个博客上发布的第一篇文章，主要介绍这个博客的创建过程和技术栈。',
    date: '2023-10-15',
    author: '作者',
    category: '技术文章'
  },
  {
    id: 2,
    title: 'Vue 3 新特性',
    content: 'Vue 3 带来了许多令人兴奋的新特性，如组合式API、性能提升等。',
    date: '2023-10-16',
    author: '作者',
    category: '技术文章'
  },
  {
    id: 3,
    title: '周末随笔',
    content: '今天阳光明媚，和朋友一起去公园散步，感受生活的美好。',
    date: '2023-10-20',
    author: '作者',
    category: '生活闲聊'
  },
  {
    id: 4,
    title: '咖啡与代码',
    content: '一杯咖啡，一台电脑，开启高效的一天。',
    date: '2023-10-22',
    author: '作者',
    category: '生活闲聊'
  }
])

// 星星动效（掉落+消失）
let starCanvas: HTMLCanvasElement | null = null
let ctx: CanvasRenderingContext2D | null = null
const colors = ['#ff5e57', '#ffd500', '#00ffae', '#00c3ff', '#ff00ea', '#aaff00']

interface Star {
  x: number
  y: number
  vx: number
  vy: number
  size: number
  color: string
  angle: number
  alpha: number
  life: number
  maxLife: number
}

let stars: Star[] = []
let animationId: number | null = null

function createStar(x: number, y: number) {
  const color = colors[Math.floor(Math.random() * colors.length)]
  const size = Math.random() * 3 + 3
  const angle = Math.random() * Math.PI * 2
  const vx = (Math.random() - 0.5) * 1.2
  const vy = Math.random() * 1 + 1.2
  const maxLife = 40 + Math.random() * 20
  stars.push({ x, y, vx, vy, size, color, angle, alpha: 0.9, life: 0, maxLife })
}

function drawStar(star: Star) {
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

function handleMouseMove(e: MouseEvent) {
  if (!starCanvas) return
  const rect = starCanvas.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  for (let i = 0; i < 1; i++) {
    createStar(x + Math.random() * 20 - 10, y + Math.random() * 20 - 10)
  }
}

onMounted(() => {
  starCanvas = document.getElementById('star-canvas') as HTMLCanvasElement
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
})

onBeforeUnmount(() => {
  window.removeEventListener('mousemove', handleMouseMove)
  if (animationId) cancelAnimationFrame(animationId)
})
</script>

<template>
  <div style="position: relative;">
    <canvas id="star-canvas" style="position:fixed;left:0;top:0;pointer-events:none;z-index:9999;"></canvas>
    <div class="blog-container">
      <h1 class="text-3xl font-bold mb-8">我的博客</h1>
      <div id="tech">
        <h2 style="margin-bottom: 1rem;">技术文章</h2>
        <div class="posts">
          <BlogPost 
            v-for="post in posts.filter(p => p.category === '技术文章')" 
            :key="post.id"
            :post="post"
          />
        </div>
      </div>
      <div id="life" style="margin-top:2.5rem;">
        <h2 style="margin-bottom: 1rem;">生活闲聊</h2>
        <div class="posts">
          <BlogPost 
            v-for="post in posts.filter(p => p.category === '生活闲聊')" 
            :key="post.id"
            :post="post"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.blog-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
}

.posts {
  display: grid;
  gap: 2rem;
}
</style>