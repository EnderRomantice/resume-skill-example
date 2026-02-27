<template>
  <section class="about-section">
    <h2 class="glitch" :data-text="title">{{ title }}</h2>
    
    <div class="terminal-window">
      <div class="terminal-header">
        <span class="terminal-dot red"></span>
        <span class="terminal-dot yellow"></span>
        <span class="terminal-dot green"></span>
        <span class="terminal-title">about.txt</span>
      </div>
      <div class="terminal-body">
        <div class="code-line">
          <span class="line-number">01</span>
          <span class="code-comment">// {{ comment }}</span>
        </div>
        <div v-for="(line, index) in formattedContent" :key="index" class="code-line">
          <span class="line-number">{{ String(index + 2).padStart(2, '0') }}</span>
          <span :class="line.class">{{ line.text }}</span>
        </div>
      </div>
    </div>
    
    <!-- ASCII Divider -->
    <pre class="ascii-divider">
/*==========[ DATA_BLOCK_END ]==========*/
    </pre>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  title: string
  content: string
  comment?: string
}>()

const formattedContent = computed(() => {
  const lines = props.content.split('\n').filter(line => line.trim())
  return lines.map(line => ({
    text: line,
    class: getLineClass(line)
  }))
})

const getLineClass = (line: string): string => {
  if (line.startsWith('  ') || line.startsWith('\t')) return 'code-indent'
  if (line.includes('function') || line.includes('=>')) return 'code-function'
  if (line.includes('const') || line.includes('let') || line.includes('var')) return 'code-keyword'
  return 'code-text'
}
</script>

<style scoped>
.about-section {
  margin: var(--space-xxl) 0;
}

.terminal-window {
  margin-top: var(--space-lg);
}

.code-line {
  display: flex;
  gap: var(--space-md);
  font-family: var(--font-mono);
  font-size: 0.9rem;
  line-height: 1.8;
}

.line-number {
  color: var(--text-muted);
  user-select: none;
  min-width: 2em;
}

.code-comment {
  color: var(--text-dim);
  font-style: italic;
}

.code-text {
  color: var(--text-secondary);
}

.code-indent {
  color: var(--text-secondary);
  padding-left: var(--space-lg);
}

.code-function {
  color: var(--accent-cyan);
}

.code-keyword {
  color: var(--accent-magenta);
}

.ascii-divider {
  text-align: center;
  color: var(--text-dim);
  margin-top: var(--space-xl);
  font-size: 0.8rem;
}
</style>
