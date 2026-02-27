<template>
  <header class="header">
    <!-- Matrix Rain Canvas -->
    <canvas ref="matrixCanvas" class="matrix-bg"></canvas>
    
    <!-- ASCII Art Logo -->
    <pre class="ascii-art logo-art">
██████╗ ███████╗███████╗██╗   ██╗███╗   ███╗███████╗
██╔══██╗██╔════╝██╔════╝██║   ██║████╗ ████║██╔════╝
██████╔╝█████╗  ███████╗██║   ██║██╔████╔██║█████╗  
██╔══██╗██╔══╝  ╚════██║██║   ██║██║╚██╔╝██║██╔══╝  
██║  ██║███████╗███████║╚██████╔╝██║ ╚═╝ ██║███████╗
╚═╝  ╚═╝╚══════╝╚══════╝ ╚═════╝ ╚═╝     ╚═╝╚══════╝
    </pre>
    
    <!-- Glitch Title -->
    <h1 class="glitch" :data-text="displayName">{{ displayName }}</h1>
    
    <!-- Role with Typewriter Effect -->
    <div class="role-line">
      <span class="prompt">{{ typedRole }}</span>
      <span class="cursor" v-if="showCursor"></span>
    </div>
    
    <!-- Contact Info -->
    <div class="contact-bar">
      <span v-for="(item, index) in contactInfo" :key="index" class="contact-item">
        <span class="bracket">[</span>
        <a :href="item.link" target="_blank" rel="noopener">{{ item.label }}</a>
        <span class="bracket">]</span>
      </span>
    </div>
    
    <!-- Status Bar -->
    <div class="status-bar">
      <span class="status-item">
        <span class="status-indicator online"></span>
        ONLINE
      </span>
      <span class="status-separator">|</span>
      <span class="status-item">LOCATION: {{ location }}</span>
      <span class="status-separator">|</span>
      <span class="status-item">STATUS: {{ status }}</span>
    </div>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps<{
  name: string
  role: string
  location: string
  status: string
  contactInfo: Array<{ label: string; link: string }>
}>()

const matrixCanvas = ref<HTMLCanvasElement | null>(null)
const displayName = ref('')
const typedRole = ref('')
const showCursor = ref(true)

// Matrix Rain Effect
const initMatrix = () => {
  if (!matrixCanvas.value) return
  
  const canvas = matrixCanvas.value
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  
  canvas.width = window.innerWidth
  canvas.height = 300
  
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%^&*'
  const fontSize = 14
  const columns = canvas.width / fontSize
  const drops: number[] = []
  
  for (let i = 0; i < columns; i++) {
    drops[i] = Math.random() * -100
  }
  
  const draw = () => {
    ctx.fillStyle = 'rgba(10, 10, 10, 0.05)'
    ctx.fillRect(0, 0, canvas.width, canvas.height)
    
    ctx.fillStyle = '#00ff41'
    ctx.font = `${fontSize}px monospace`
    
    for (let i = 0; i < drops.length; i++) {
      const char = chars[Math.floor(Math.random() * chars.length)]
      ctx.fillText(char, i * fontSize, drops[i] * fontSize)
      
      if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
        drops[i] = 0
      }
      drops[i]++
    }
  }
  
  const interval = setInterval(draw, 50)
  
  const handleResize = () => {
    canvas.width = window.innerWidth
  }
  window.addEventListener('resize', handleResize)
  
  return () => {
    clearInterval(interval)
    window.removeEventListener('resize', handleResize)
  }
}

// Glitch Name Effect
const glitchName = () => {
  const chars = '!@#$%^&*()_+-=[]{}|;:,.<>?'
  let iterations = 0
  const maxIterations = props.name.length * 3
  
  const interval = setInterval(() => {
    displayName.value = props.name
      .split('')
      .map((char, index) => {
        if (index < iterations / 3) {
          return props.name[index]
        }
        return chars[Math.floor(Math.random() * chars.length)]
      })
      .join('')
    
    iterations++
    if (iterations > maxIterations) {
      clearInterval(interval)
      displayName.value = props.name
    }
  }, 50)
}

// Typewriter Effect
const typeRole = () => {
  let i = 0
  const interval = setInterval(() => {
    typedRole.value = props.role.slice(0, i)
    i++
    if (i > props.role.length) {
      clearInterval(interval)
      setInterval(() => {
        showCursor.value = !showCursor.value
      }, 500)
    }
  }, 100)
}

onMounted(() => {
  initMatrix()
  glitchName()
  setTimeout(typeRole, 1000)
})
</script>

<style scoped>
.header {
  text-align: center;
  padding: var(--space-xxl) 0;
  position: relative;
}

.logo-art {
  margin-bottom: var(--space-lg);
  opacity: 0.6;
  animation: pulse 4s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 0.4; }
  50% { opacity: 0.8; }
}

.role-line {
  margin: var(--space-lg) 0;
  font-size: 1.2rem;
  color: var(--text-secondary);
}

.contact-bar {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: var(--space-md);
  margin: var(--space-xl) 0;
}

.contact-item {
  color: var(--text-dim);
}

.contact-item .bracket {
  color: var(--text-dim);
}

.contact-item a {
  color: var(--accent-cyan);
}

.contact-item a::before,
.contact-item a::after {
  content: '';
  margin: 0;
}

.status-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: var(--space-md);
  margin-top: var(--space-xl);
  padding: var(--space-sm) var(--space-md);
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  font-size: 0.8rem;
}

.status-item {
  display: flex;
  align-items: center;
  gap: var(--space-xs);
  color: var(--text-dim);
}

.status-separator {
  color: var(--text-muted);
}

.status-indicator {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--text-primary);
  animation: blink 2s infinite;
}

.status-indicator.online {
  box-shadow: 0 0 8px var(--text-primary);
}

@media (max-width: 768px) {
  .logo-art {
    font-size: 0.4rem;
  }
  
  .contact-bar {
    flex-direction: column;
    gap: var(--space-sm);
  }
  
  .status-bar {
    flex-wrap: wrap;
    font-size: 0.7rem;
  }
}
</style>
