<template>
  <div class="digital-home" id="home" ref="homeRef">
    <header class="top-nav">
      <div class="nav-inner">
        <div class="brand" @click="scrollToSection('home')">
          <div class="brand-mark">
            <span class="sphere" />
            <span class="beam" />
          </div>
          <span class="brand-name">雾境引擎</span>
        </div>
        <nav class="nav-links">
          <a
            v-for="link in navLinks"
            :key="link.label"
            href="#"
            class="nav-link"
            @click.prevent="scrollToSection(link.target)"
          >
            {{ link.label }}
          </a>
        </nav>
        <div class="nav-actions">
          <el-button text class="ghost-btn" @click="goToContact">
            联系我们
          </el-button>
          <el-button type="primary" class="cta-btn" @click="goToShowcase">
            预约演示
            <el-icon class="cta-icon">
              <ArrowRight />
            </el-icon>
          </el-button>
        </div>
      </div>
    </header>

    <main class="page-layout">
      <section class="hero" id="hero">
        <div class="hero-visual" :style="heroBackgroundStyle" ref="heroRef">
          <div class="hero-overlay" />
          <div class="hero-grid" />
          <div class="hero-nebula" />
          <div class="hero-content-frame" :style="heroProjectionStyle">
            <div class="hero-content glass-card">
              <p class="hero-eyebrow">3D · AI · 数字艺术实验室</p>
              <h1>雕刻未来的光影与算法</h1>
              <p class="hero-description">
                我们以生成式 AI 与实时渲染技术，打造沉浸式视觉体验、虚拟空间与数字资产，帮助品牌在虚拟场景中讲述独一无二的故事。
              </p>
              <div class="hero-actions">
                <el-button type="primary" class="primary-btn" @click="goToShowcase">
                  浏览案例
                  <el-icon class="cta-icon">
                    <ArrowRight />
                  </el-icon>
                </el-button>
                <el-button text class="secondary-btn" @click="playHeroVideo">
                  <el-icon><VideoPlay /></el-icon>
                  观看 60 秒创作流程
                </el-button>
              </div>
              <div class="hero-stats">
                <div v-for="stat in heroStats" :key="stat.label" class="stat-item glass-card subtle">
                  <span class="stat-value">{{ stat.value }}</span>
                  <span class="stat-label">{{ stat.label }}</span>
                </div>
              </div>
            </div>
            <div class="hero-floating">
              <div
                v-for="panel in floatingPanels"
                :key="panel.title"
                class="floating-card glass-card subtle"
                :style="getPanelStyle(panel)"
              >
                <span class="floating-label">{{ panel.subtitle }}</span>
                <h4>{{ panel.title }}</h4>
                <p>{{ panel.description }}</p>
                </div>
              </div>
            </div>
        </div>
      </section>

      <section class="service-section" id="services">
        <div class="section-header">
          <p class="section-eyebrow">核心服务</p>
          <h2>让想象在多维空间中生长</h2>
          <p class="section-description">
            我们将算法、艺术与交互科技融合，打造从概念到上线的全流程创意生产力。每一件作品，都以实时反馈与数据驱动为背后引擎。
          </p>
        </div>
        <div class="service-grid">
          <div v-for="service in serviceCards" :key="service.title" class="service-card glass-card">
            <div class="service-tag">{{ service.tag }}</div>
            <h3>{{ service.title }}</h3>
            <p>{{ service.description }}</p>
            <div class="service-meta">
              <span>{{ service.timeline }}</span>
              <span>{{ service.output }}</span>
            </div>
          </div>
        </div>
      </section>

      <section class="gallery-section" id="showcase">
        <div class="section-header compact">
          <p class="section-eyebrow">精选作品</p>
          <h2>深入感受 AI 驱动的视觉叙事</h2>
        </div>
        <div class="gallery-grid">
          <article v-for="work in galleryWorks" :key="work.title" class="gallery-card glass-card">
            <div class="gallery-image" :style="{ backgroundImage: `url(${work.image})` }" />
            <div class="gallery-content">
              <span class="gallery-category">{{ work.category }}</span>
              <h3>{{ work.title }}</h3>
              <p>{{ work.description }}</p>
              <el-button text class="text-link" @click="goToShowcase">
                查看完整项目
                <el-icon>
                  <ArrowRight />
                </el-icon>
              </el-button>
            </div>
          </article>
        </div>
      </section>

      <section class="auth-section" id="auth">
        <div class="section-header">
          <p class="section-eyebrow">加入平台</p>
          <h2>开启创作者与客户的双向链接</h2>
          <p class="section-description">
            通过注册账号即可管理项目、收藏灵感、实时查看创作进度，也可以一键登录接入我们的生成式内容服务。
          </p>
        </div>
        <div class="auth-grid">
          <div v-for="plan in authPlans" :key="plan.action" class="auth-card glass-card">
            <div class="auth-header">
              <span class="auth-label">{{ plan.tag }}</span>
              <h3>{{ plan.title }}</h3>
            </div>
            <p>{{ plan.description }}</p>
            <ul>
              <li v-for="feature in plan.features" :key="feature">{{ feature }}</li>
            </ul>
            <el-button
              type="primary"
              class="primary-btn auth-btn"
              @click="plan.action === 'register' ? goToRegisterPage() : goToLoginPage()"
            >
              {{ plan.cta }}
            </el-button>
            </div>
          </div>
      </section>

      <section class="value-section" id="value">
        <div class="value-hero">
          <p class="section-eyebrow">设计宣言</p>
          <h2>
            让 <span>算法</span> 与 <span>艺术</span> 彼此驱动，
            在真实与虚拟之间建构全新的沉浸体验。
          </h2>
        </div>
        <div class="value-details glass-card">
          <ul>
            <li v-for="item in philosophy.points" :key="item">{{ item }}</li>
          </ul>
          <div class="value-footnote">{{ philosophy.summary }}</div>
        </div>
      </section>

      <section class="about-section" id="about">
        <div class="about-content">
          <div class="about-text">
            <p class="section-eyebrow">关于我们</p>
            <h2>跨越维度的创作团队</h2>
            <p>
              {{ teamInfo.intro }}
            </p>
            <div class="about-metrics">
              <div v-for="metric in teamInfo.metrics" :key="metric.label" class="metric glass-card subtle">
                <span class="metric-value">{{ metric.value }}</span>
                <span class="metric-label">{{ metric.label }}</span>
              </div>
            </div>
          </div>
          <div class="about-visual">
            <div class="about-image glass-card">
              <div class="gallery-image" :style="{ backgroundImage: `url(${aboutImage})` }" />
            </div>
            <div class="about-caption glass-card subtle">
              <h4>实时创作指挥台</h4>
              <p>AI 协作、节点控制与全局光照在同一界面下流转。</p>
            </div>
          </div>
        </div>
      </section>

      <section class="contact-section" id="contact">
        <div class="contact-card glass-card">
          <p class="section-eyebrow">联络我们</p>
          <h2>开启下一场沉浸叙事</h2>
          <p>
            我们期待与媒体、品牌、艺术家与开发者合作，共同塑造更具张力的数字体验。留下需求，我们将在 24 小时内回应。
          </p>
          <div class="contact-info">
            <div class="contact-item" v-for="item in contactInfo" :key="item.label">
              <el-icon><Message /></el-icon>
              <div>
                <span class="contact-label">{{ item.label }}</span>
                <span class="contact-value">{{ item.value }}</span>
        </div>
      </div>
          </div>
          <div class="contact-actions">
            <el-button type="primary" class="primary-btn" @click="openMail">发送创作简报</el-button>
            <el-button text class="secondary-btn" @click="goToContact">下载服务手册</el-button>
          </div>
        </div>
      </section>
    </main>

    <footer class="page-footer">
      <div class="footer-inner">
        <span>© {{ currentYear }} 雾境引擎 · AI 视觉研究社</span>
        <span>3D 创作 · 虚拟展厅 · 数字藏品 · 沉浸互动</span>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref } from 'vue'
import { useRouter } from 'vue-router'
import { ArrowRight, VideoPlay, Message } from '@element-plus/icons-vue'

type FloatingPanel = {
  title: string
  subtitle: string
  description: string
  translate: [number, number, number]
  rotate: [number, number]
  delay: string
}

const router = useRouter()

const navLinks = [
  { label: '首页', target: 'hero' },
  { label: '服务', target: 'services' },
  { label: '作品', target: 'showcase' },
  { label: '理念', target: 'value' },
  { label: '关于我们', target: 'about' },
  { label: '联系', target: 'contact' }
]

const heroStats = [
  { label: '实时项目', value: '24' },
  { label: 'AI 生成时长', value: '3 分钟' },
  { label: '品牌满意度', value: '98%' }
]

const floatingPanels: FloatingPanel[] = [
  {
    title: '体素渲染引擎',
    subtitle: '实验室内测',
    description: '实时体素与光线追踪混合管线，支持 8K 级别输出。',
    translate: [-240, -40, 140],
    rotate: [-6, 18],
    delay: '0s'
  },
  {
    title: '生成式灵感墙',
    subtitle: '语义驱动',
    description: '多模型协同生成概念迭代，让创意探索快一步。',
    translate: [200, -60, 80],
    rotate: [8, -12],
    delay: '0.4s'
  },
  {
    title: '数据实时透视',
    subtitle: '流程监控',
    description: '创作进度、资源占用与交付节点一屏掌握。',
    translate: [160, 140, 120],
    rotate: [-4, -16],
    delay: '0.8s'
  }
]

const serviceCards = [
  {
    title: 'AI 灵感生成与风格定制',
    description: '结合多模型协作与语义控制，快速生成多维灵感板，锁定品牌视觉语言。',
    tag: '生成式 AI',
    timeline: '02 天 交付概念',
    output: '含 12+ 场景雏形'
  },
  {
    title: '超写实 3D 建模与渲染',
    description: '与实时引擎联动，重建材质、光照与粒子系统，为虚拟展陈提供电影级质感。',
    tag: '实时渲染',
    timeline: '04 周 完成交付',
    output: '4K/8K 多终端输出'
  },
  {
    title: '沉浸式互动体验设计',
    description: '打造可交互的虚拟空间与展厅，支持 WebGL、XR 与空间计算平台部署。',
    tag: '互动叙事',
    timeline: '06 周 上线',
    output: '跨平台互动演示'
  }
]

const galleryWorks = [
  {
    title: '赛博光域 · 城市觉醒',
    category: 'XR 沉浸场景',
    description: '通过多视点 AI 合成与实时体素渲染，打造光能城市的夜行故事。',
    image: 'https://images.unsplash.com/photo-1527443224154-bfa157eb6b07?auto=format&fit=crop&w=1400&q=80'
  },
  {
    title: '星际博物馆 · AI 馆藏',
    category: '数字艺术藏品',
    description: '生成式雕塑与声学粒子互动，呈现一座可感知的未来博物馆。',
    image: 'https://images.unsplash.com/photo-1604079628040-94301bb21b11?auto=format&fit=crop&w=1400&q=80'
  },
  {
    title: '流光之海 · 互动视觉',
    category: '沉浸式展演',
    description: '通过深度学习驱动的流体模拟，让观众实时改变海浪的形态与色彩。',
    image: 'https://images.unsplash.com/photo-1521737604893-d14cc237f11d?auto=format&fit=crop&w=1400&q=80'
  },
  {
    title: '雾境叙事 · 品牌发布',
    category: '虚拟发布会',
    description: '为新锐科技品牌定制的虚拟舞台，以光雾交织表达产品哲学。',
    image: 'https://images.unsplash.com/photo-1559060013-ff75a05f2a2b?auto=format&fit=crop&w=1400&q=80'
  }
]

const authPlans = [
  {
    tag: '全新体验',
    title: '注册创作者账号',
    description: '上传作品、创建协作空间，邀请客户实时参与 Review。',
    features: ['AI 灵感面板与素材库', '实时渲染进度跟踪', '跨团队共享 Workspace'],
    cta: '立即注册',
    action: 'register'
  },
  {
    tag: '快速接入',
    title: '登录现有账户',
    description: '继续未完成的项目，或在多端同步你的灵感收藏夹。',
    features: ['一键同步设备', '项目内即时消息', '专属客服顾问'],
    cta: '立即登录',
    action: 'login'
  }
]

const philosophy = {
  points: [
    '以数据驱动创意决策，从洞察到上线保持实时反馈',
    '跨学科团队协作，覆盖视觉、交互、音乐与策略',
    '多平台部署方案，兼顾审美与性能表现',
    '借助自研 AI 工具链实现可持续迭代'
  ],
  summary: '我们相信，艺术感知与算法理性并不冲突，它们互为增幅器。'
}

const teamInfo = {
  intro:
    '由 30+ 位创作者组成，核心成员来自顶尖设计院校与 AAA 游戏工作室，具备 XR、影视、品牌叙事与 AI 研究背景。',
  metrics: [
    { label: '行业项目', value: '120+' },
    { label: '国际奖项', value: '18 项' },
    { label: '合作品牌', value: '65 家' }
  ]
}

const aboutImage =
  'https://images.unsplash.com/photo-1545239351-1141bd82e8a6?auto=format&fit=crop&w=1200&q=80'

const contactInfo = [
  { label: '商务咨询', value: 'hello@nebula-lab.studio' },
  { label: '合作电话', value: '+86 21 5555 2626' },
  { label: '项目协同', value: 'WeChat · NebulaLab' }
]

const currentYear = new Date().getFullYear()

const homeRef = ref<HTMLElement | null>(null)
const heroRef = ref<HTMLElement | null>(null)
const heroRotation = ref({ x: 0, y: 0 })

const heroBackgroundStyle = computed(() => ({
  backgroundImage:
    "url('https://images.unsplash.com/photo-1545239351-1141bd82e8a6?auto=format&fit=crop&w=1600&q=80')"
}))

const heroProjectionStyle = computed(() => ({
  transform: `rotateX(${heroRotation.value.x}deg) rotateY(${heroRotation.value.y}deg)`
}))

const handleHeroMove = (event: MouseEvent) => {
  const target = heroRef.value
  if (!target) return
  const rect = target.getBoundingClientRect()
  const centerX = rect.left + rect.width / 2
  const centerY = rect.top + rect.height / 2
  const deltaX = event.clientX - centerX
  const deltaY = event.clientY - centerY
  const rotateY = Math.max(Math.min((deltaX / rect.width) * 16, 14), -14)
  const rotateX = Math.max(Math.min(-(deltaY / rect.height) * 12, 10), -10)
  heroRotation.value = {
    x: Number(rotateX.toFixed(2)),
    y: Number(rotateY.toFixed(2))
  }
}

onMounted(() => {
  window.addEventListener('mousemove', handleHeroMove)
  window.addEventListener('mousemove', handleCursorGlow)
})

onUnmounted(() => {
  window.removeEventListener('mousemove', handleHeroMove)
  window.removeEventListener('mousemove', handleCursorGlow)
})

const scrollToSection = (id: string) => {
  const section = document.getElementById(id)
  if (section) {
    section.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}

const goToShowcase = () => {
  scrollToSection('showcase')
}

const goToContact = () => {
  scrollToSection('contact')
}

const goToLoginPage = () => {
  router.push('/login')
}

const goToRegisterPage = () => {
  router.push('/register')
}

const playHeroVideo = () => {
  scrollToSection('showcase')
}

const openMail = () => {
  window.location.href = 'mailto:hello@nebula-lab.studio'
}

const getPanelStyle = (panel: FloatingPanel) => ({
  transform: `translate3d(${panel.translate[0]}px, ${panel.translate[1]}px, ${panel.translate[2]}px) rotateX(${panel.rotate[0]}deg) rotateY(${panel.rotate[1]}deg)`,
  animationDelay: panel.delay
})

function handleCursorGlow(event: MouseEvent) {
  const container = homeRef.value
  if (!container) return
  const rect = container.getBoundingClientRect()
  const x = event.clientX - rect.left
  const y = event.clientY - rect.top
  container.style.setProperty('--cursor-x', `${x}px`)
  container.style.setProperty('--cursor-y', `${y}px`)
}
</script>

<style lang="scss" scoped>
.digital-home {
  --cursor-x: 50vw;
  --cursor-y: 50vh;
  min-height: 100vh;
  background: #010103;
  color: #eef2f6;
  font-family: 'Inter', 'HarmonyOS Sans', 'PingFang SC', sans-serif;
  position: relative;
  overflow-x: hidden;
  isolation: isolate;
}

.digital-home::before {
  content: '';
  position: fixed;
  inset: -20vh -20vw;
  background:
    radial-gradient(circle at 20% 30%, rgba(82, 119, 255, 0.35), transparent 55%),
    radial-gradient(circle at 80% 20%, rgba(214, 101, 255, 0.3), transparent 60%),
    radial-gradient(circle at var(--cursor-x) var(--cursor-y), rgba(255, 184, 99, 0.28), transparent 35%);
  filter: blur(0);
  pointer-events: none;
  opacity: 0.9;
  transition: opacity 0.4s ease;
  z-index: -2;
}

.top-nav {
  position: sticky;
  top: 0;
  z-index: 120;
  background: rgba(6, 11, 18, 0.88);
  backdrop-filter: blur(22px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
}

.nav-inner {
  max-width: 1180px;
  margin: 0 auto;
  padding: 18px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
}

.brand-mark {
  width: 42px;
  height: 42px;
  border-radius: 14px;
  background: linear-gradient(135deg, #ffb83f 0%, #ff7b3f 100%);
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 12px 24px rgba(255, 134, 64, 0.35);
}

.brand-mark .sphere {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: #111a24;
}

.brand-mark .beam {
  position: absolute;
  width: 6px;
  height: 22px;
  border-radius: 999px;
  background: rgba(17, 26, 36, 0.82);
  transform: rotate(32deg);
  right: 8px;
  bottom: 6px;
}

.brand-name {
  font-weight: 600;
  letter-spacing: 0.12em;
  font-size: 16px;
  text-transform: uppercase;
}

.nav-links {
  display: flex;
  gap: 24px;
}
  
  .nav-link {
  color: rgba(238, 242, 246, 0.68);
    text-decoration: none;
    font-size: 14px;
    font-weight: 500;
  transition: color 0.2s ease;
    
    &:hover {
    color: #ffffff;
  }
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 16px;
}

.ghost-btn {
  color: rgba(238, 242, 246, 0.75);
  font-weight: 500;
}

.cta-btn,
.primary-btn {
  background: linear-gradient(135deg, #ffd066 0%, #ff8d45 100%);
  border: none;
  border-radius: 999px;
  font-weight: 600;
  color: #121a23;
  padding: 10px 22px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  box-shadow: 0 12px 28px rgba(255, 141, 69, 0.35);
}

.cta-icon {
  font-size: 16px;
}

.page-layout {
  max-width: 1180px;
  margin: 0 auto;
  padding: 120px 32px 160px;
  display: flex;
  flex-direction: column;
  gap: 120px;
}

.hero {
  position: relative;
  perspective: 1600px;
}

.hero-visual {
  position: relative;
  border-radius: 36px;
  overflow: hidden;
  min-height: 540px;
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
  box-shadow: 0 40px 90px rgba(3, 6, 12, 0.6);

  &::after {
    content: '';
    position: absolute;
    inset: 20% 10% 10% 40%;
    background: radial-gradient(circle, rgba(120, 216, 255, 0.25), transparent 65%);
    filter: blur(40px);
    opacity: 0.8;
    pointer-events: none;
  }
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, rgba(6, 11, 18, 0.84) 20%, rgba(6, 11, 18, 0.38) 60%, rgba(6, 11, 18, 0.78) 100%);
}

.hero-grid {
  position: absolute;
  inset: -120px;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.06) 1px, transparent 1px);
  background-size: 120px 120px;
  opacity: 0.4;
  transform: translateZ(-120px) scale(1.2);
}

.hero-nebula {
  position: absolute;
  inset: -40px;
  background: radial-gradient(circle at 20% 20%, rgba(120, 224, 255, 0.25), transparent 45%),
    radial-gradient(circle at 78% 40%, rgba(255, 145, 227, 0.25), transparent 55%);
  mix-blend-mode: screen;
  transform: translateZ(-80px) scale(1.1);
}

.hero-content-frame {
  position: relative;
  height: 100%;
  transform-style: preserve-3d;
  transition: transform 0.2s ease;
}

.hero-content {
  position: relative;
  max-width: 540px;
  margin: 80px;
  padding: 48px;
  display: flex;
  flex-direction: column;
  gap: 24px;
  transform-style: preserve-3d;
}

.hero-eyebrow {
  letter-spacing: 0.4em;
  text-transform: uppercase;
  font-size: 12px;
  color: rgba(255, 255, 255, 0.6);
}

.hero-content h1 {
  font-size: clamp(40px, 4.6vw, 60px);
  line-height: 1.05;
  margin: 0;
  font-weight: 700;
}

.hero-description {
  color: rgba(238, 242, 246, 0.75);
  line-height: 1.8;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  align-items: center;
}

.secondary-btn {
  color: rgba(238, 242, 246, 0.75);
  font-weight: 500;

  &:hover {
    color: #ffffff;
  }
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  transform-style: preserve-3d;
}

.stat-item {
  padding: 20px;
  align-items: flex-start;
}

.stat-value {
  font-size: 24px;
  font-weight: 600;
}

.stat-label {
  color: rgba(238, 242, 246, 0.55);
  font-size: 13px;
}

.hero-floating {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transform-style: preserve-3d;
}

.floating-card {
  position: absolute;
  width: 220px;
  padding: 18px 20px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  animation: float 6s ease-in-out infinite;
}

.floating-label {
  font-size: 12px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: rgba(238, 242, 246, 0.6);
}

.floating-card h4 {
  font-size: 18px;
  margin: 0;
}

.floating-card p {
  font-size: 13px;
  line-height: 1.5;
  color: rgba(238, 242, 246, 0.65);
}

@keyframes float {
  0%,
  100% {
    transform: translateZ(0) scale(1);
  }
  50% {
    transform: translateZ(18px) scale(1.02);
  }
}

.section-header {
  display: flex;
  flex-direction: column;
  gap: 16px;
  max-width: 620px;
}

.section-header.compact {
  max-width: 520px;
}

.section-eyebrow {
  letter-spacing: 0.3em;
  text-transform: uppercase;
  font-size: 12px;
  color: rgba(238, 242, 246, 0.5);
}

.section-header h2 {
  font-size: 36px;
  margin: 0;
}

.section-description {
  color: rgba(238, 242, 246, 0.68);
  line-height: 1.7;
}

.service-grid {
  margin-top: 48px;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 24px;
}

.service-card {
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  position: relative;
  overflow: hidden;

  &::before {
    content: '';
    position: absolute;
    inset: -120% 30% 40% -60%;
    background: linear-gradient(135deg, rgba(90, 140, 255, 0.22), transparent 55%);
    transform: rotate(18deg);
    transition: transform 0.5s ease, opacity 0.5s ease;
    opacity: 0.6;
  }

  &:hover::before {
    transform: rotate(2deg) translateY(20%);
    opacity: 1;
  }
}

.service-tag {
  align-self: flex-start;
  padding: 6px 14px;
  border-radius: 999px;
  background: rgba(255, 208, 102, 0.18);
  color: #ffd066;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.service-card h3 {
  font-size: 20px;
  margin: 0;
}

.service-card p {
  color: rgba(238, 242, 246, 0.68);
  line-height: 1.7;
}

.service-meta {
  display: flex;
  justify-content: space-between;
  color: rgba(238, 242, 246, 0.55);
  font-size: 13px;
}

.gallery-section .gallery-grid {
  margin-top: 48px;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 28px;
}

.gallery-card {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  padding: 0;
  transition: transform 0.3s ease, border-color 0.3s ease;

  &:hover {
    transform: translateY(-10px);
    border-color: rgba(255, 208, 102, 0.25);
  }
}

.gallery-image {
    width: 100%;
  padding-bottom: 62%;
  background-position: center;
  background-size: cover;
  background-repeat: no-repeat;
  border-radius: 18px 18px 0 0;
  transform-origin: center;
  transition: transform 0.4s ease;

  .gallery-card:hover & {
    transform: scale(1.04);
  }
}

.gallery-card .gallery-content {
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.gallery-category {
  font-size: 12px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: rgba(238, 242, 246, 0.5);
}

.gallery-card h3 {
  font-size: 22px;
  margin: 0;
}

.gallery-card p {
  color: rgba(238, 242, 246, 0.68);
  line-height: 1.7;
}

.text-link {
  align-self: flex-start;
  color: #ffd066;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.auth-section {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.auth-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 24px;
}

.auth-card {
  position: relative;
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 18px;
  overflow: hidden;
  transition: transform 0.3s ease, border-color 0.3s ease;

  &::after {
    content: '';
  position: absolute;
    inset: -40%;
    background: radial-gradient(circle, rgba(255, 141, 69, 0.32), transparent 60%);
  opacity: 0;
    transition: opacity 0.4s ease;
    pointer-events: none;
  }

  &:hover {
    transform: translateY(-8px) scale(1.01);
    border-color: rgba(255, 208, 102, 0.35);

    &::after {
      opacity: 1;
    }
  }

  ul {
    margin: 0;
    padding-left: 20px;
    color: rgba(238, 242, 246, 0.72);
  display: flex;
    flex-direction: column;
    gap: 10px;
  }
}

.auth-header {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.auth-label {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 12px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(255, 208, 102, 0.8);
}

.auth-btn {
  align-self: flex-start;
  margin-top: auto;
}

.value-section {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 28px;
  align-items: start;
}

.value-hero {
  grid-column: span 7;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.value-hero h2 {
  font-size: 42px;
  line-height: 1.2;
  margin: 0;
}

.value-hero span {
  color: #ffd066;
}

.value-details {
  grid-column: span 5;
  padding: 32px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.value-details ul {
  margin: 0;
  padding-left: 18px;
  display: flex;
  flex-direction: column;
  gap: 12px;
  color: rgba(238, 242, 246, 0.75);
}

.value-footnote {
  color: rgba(238, 242, 246, 0.55);
  font-size: 13px;
}

.about-section .about-content {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: 32px;
  align-items: stretch;
}

.about-text {
  grid-column: span 6;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.about-text h2 {
  font-size: 34px;
  margin: 0;
}

.about-text p {
  color: rgba(238, 242, 246, 0.68);
  line-height: 1.8;
}

.about-metrics {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}

.metric {
  padding: 20px;
}

.metric-value {
  font-size: 26px;
  font-weight: 600;
}

.metric-label {
  color: rgba(238, 242, 246, 0.55);
  font-size: 13px;
}

.about-visual {
  grid-column: span 6;
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.about-image {
  padding: 0;
  overflow: hidden;
  border-radius: 24px;
}

.about-caption {
  padding: 18px 20px;
}

.contact-section {
  display: flex;
  justify-content: center;
}

.contact-card {
  max-width: 720px;
  padding: 40px;
  display: flex;
  flex-direction: column;
  gap: 24px;
  text-align: center;
}

.contact-card p {
  color: rgba(238, 242, 246, 0.7);
  line-height: 1.8;
}

.contact-info {
  display: flex;
  flex-direction: column;
  gap: 16px;
  margin-top: 8px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 14px;
  justify-content: center;
}

.contact-label {
  display: block;
  font-weight: 600;
}

.contact-value {
  color: rgba(238, 242, 246, 0.65);
}

.contact-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
}

.page-footer {
  border-top: 1px solid rgba(255, 255, 255, 0.04);
  padding: 32px;
  display: flex;
  justify-content: center;
  color: rgba(238, 242, 246, 0.5);
}

.footer-inner {
  width: 100%;
  max-width: 1180px;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
}

.glass-card {
  background: rgba(14, 22, 34, 0.58);
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 24px;
  box-shadow: 0 18px 45px rgba(2, 8, 16, 0.45);
}

.glass-card.subtle {
  background: rgba(16, 26, 38, 0.42);
  box-shadow: none;
}

@media (max-width: 1024px) {
  .nav-links {
    display: none;
  }
  
  .page-layout {
    padding: 120px 24px 120px;
    gap: 96px;
  }

  .hero-content {
    margin: 60px;
    padding: 36px;
  }

  .hero-stats {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .service-grid {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .gallery-section .gallery-grid {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .auth-grid {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .value-section {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .value-hero,
  .value-details {
    grid-column: span 12;
  }

  .about-section .about-content {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .about-text,
  .about-visual {
    grid-column: span 12;
  }

  .about-metrics {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 768px) {
  .nav-inner {
    padding: 16px 20px;
  }

  .brand-name {
    font-size: 14px;
  }

  .page-layout {
    padding: 100px 20px 100px;
    gap: 72px;
  }

  .hero-content {
    margin: 36px;
    padding: 28px;
  }

  .hero-floating {
    display: none;
  }

  .auth-card {
    padding: 28px;
  }

  .section-header h2 {
    font-size: 28px;
  }

  .gallery-card h3 {
    font-size: 20px;
  }

  .value-hero h2 {
    font-size: 32px;
  }

  .about-metrics {
    grid-template-columns: repeat(1, minmax(0, 1fr));
  }

  .contact-card {
    padding: 32px 24px;
  }

  .footer-inner {
    flex-direction: column;
    align-items: flex-start;
  }
}
</style>
