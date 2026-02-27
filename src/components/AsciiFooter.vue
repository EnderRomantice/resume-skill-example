<template>
  <footer class="footer">
    <!-- ASCII Art Divider -->
    <pre class="footer-divider">
╔══════════════════════════════════════════════════════════════╗
║  END OF TRANSMISSION                                         ║
╚══════════════════════════════════════════════════════════════╝
    </pre>
    
    <!-- Footer Content -->
    <div class="footer-content">
      <div class="footer-section">
        <h4>SYSTEM_INFO</h4>
        <div class="system-info">
          <div class="info-line">
            <span class="info-label">OS:</span>
            <span class="info-value">{{ systemInfo.os }}</span>
          </div>
          <div class="info-line">
            <span class="info-label">SHELL:</span>
            <span class="info-value">{{ systemInfo.shell }}</span>
          </div>
          <div class="info-line">
            <span class="info-label">UPTIME:</span>
            <span class="info-value">{{ uptime }}</span>
          </div>
        </div>
      </div>
      
      <div class="footer-section">
        <h4>CONTACT</h4>
        <div class="contact-list">
          <a 
            v-for="(contact, index) in contacts" 
            :key="index"
            :href="contact.link"
            target="_blank"
            rel="noopener"
            class="contact-link"
          >
            {{ contact.label }}
          </a>
        </div>
      </div>
      
      <div class="footer-section">
        <h4>TERMINAL</h4>
        <div class="terminal-mini">
          <span class="prompt-user">echo $STATUS</span>
          <span class="terminal-output">{{ statusMessage }}</span>
          <span class="cursor"></span>
        </div>
      </div>
    </div>
    
    <!-- Copyright -->
    <div class="copyright">
      <pre class="ascii-small">
  ____  _____ ____  _   _ ___ _   _ 
 |  _ \| ____| __ )| | | |_ _| \ | |
 | | | |  _| |  _ \| | | || ||  \| |
 | |_| | |___| |_) | |_| || || |\  |
 |____/|_____|____/ \___/___|_| \_|
      </pre>
      <p class="copy-text">
        &lt; {{ year }} // {{ name }} // ALL_RIGHTS_RESERVED /&gt;
      </p>
    </div>
    
    <!-- Scroll to Top -->
    <button class="scroll-top" @click="scrollToTop" title="Back to Top">
      [↑]
    </button>
  </footer>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps<{
  name: string
  systemInfo: {
    os: string
    shell: string
  }
  contacts: Array<{ label: string; link: string }>
}>()

const year = new Date().getFullYear()
const uptime = ref('00:00:00')
const statusMessage = ref('AVAILABLE_FOR_HIRE')

let uptimeInterval: number | null = null
let messageInterval: number | null = null

// Uptime Counter
const startUptime = () => {
  let seconds = 0
  uptimeInterval = window.setInterval(() => {
    seconds++
    const hours = String(Math.floor(seconds / 3600)).padStart(2, '0')
    const mins = String(Math.floor((seconds % 3600) / 60)).padStart(2, '0')
    const secs = String(seconds % 60).padStart(2, '0')
    uptime.value = `${hours}:${mins}:${secs}`
  }, 1000)
}

// Status Message Rotator
const messages = [
  'AVAILABLE_FOR_HIRE',
  'OPEN_TO_COLLABORATE',
  'READY_TO_DEPLOY',
  'SYSTEM_ONLINE',
  'WAITING_FOR_INPUT'
]

const rotateMessage = () => {
  let index = 0
  messageInterval = window.setInterval(() => {
    index = (index + 1) % messages.length
    statusMessage.value = messages[index]
  }, 5000)
}

const scrollToTop = () => {
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

onMounted(() => {
  startUptime()
  rotateMessage()
})

onUnmounted(() => {
  if (uptimeInterval) clearInterval(uptimeInterval)
  if (messageInterval) clearInterval(messageInterval)
})
</script>

<style scoped>
.footer {
  margin-top: var(--space-xxl);
  padding: var(--space-xl) 0;
  border-top: 2px solid var(--border-color);
}

.footer-divider {
  text-align: center;
  color: var(--text-dim);
  font-size: 0.7rem;
  margin-bottom: var(--space-xl);
  opacity: 0.7;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: var(--space-xl);
  margin-bottom: var(--space-xl);
}

.footer-section {
  border: 1px solid var(--border-color);
  padding: var(--space-md);
  background: var(--bg-secondary);
}

.footer-section h4 {
  margin: 0 0 var(--space-md);
  color: var(--accent-cyan);
  font-size: 0.9rem;
  border-bottom: 1px dashed var(--border-color);
  padding-bottom: var(--space-xs);
}

.footer-section h4::before {
  content: '$ ';
  color: var(--text-primary);
}

.system-info {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.info-line {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
}

.info-label {
  color: var(--text-dim);
}

.info-value {
  color: var(--text-secondary);
}

.contact-list {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.contact-link {
  color: var(--text-secondary);
  font-size: 0.85rem;
  padding: var(--space-xs) 0;
  border-bottom: 1px solid transparent;
  transition: all 0.3s;
}

.contact-link::before,
.contact-link::after {
  content: '';
}

.contact-link:hover {
  color: var(--accent-cyan);
  border-bottom-color: var(--border-color);
  padding-left: var(--space-sm);
}

.terminal-mini {
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
  font-size: 0.85rem;
}

.terminal-output {
  color: var(--text-primary);
  padding-left: var(--space-md);
}

.copyright {
  text-align: center;
  margin-top: var(--space-xl);
  padding-top: var(--space-xl);
  border-top: 1px solid var(--border-color);
}

.ascii-small {
  color: var(--text-dim);
  font-size: 0.5rem;
  line-height: 1;
  opacity: 0.5;
  margin-bottom: var(--space-md);
}

.copy-text {
  color: var(--text-muted);
  font-size: 0.8rem;
}

.scroll-top {
  position: fixed;
  bottom: var(--space-lg);
  right: var(--space-lg);
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--bg-secondary);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  cursor: pointer;
  transition: all 0.3s;
  z-index: 100;
}

.scroll-top:hover {
  background: var(--text-primary);
  color: var(--bg-primary);
  box-shadow: 0 0 15px var(--border-glow);
}

@media (max-width: 768px) {
  .footer-content {
    grid-template-columns: 1fr;
  }
  
  .footer-divider {
    font-size: 0.5rem;
  }
  
  .scroll-top {
    bottom: var(--space-sm);
    right: var(--space-sm);
  }
}
</style>
