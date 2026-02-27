<template>
  <section class="projects-section">
    <h2 class="glitch" :data-text="title">{{ title }}</h2>
    
    <div class="projects-grid">
      <div 
        v-for="(project, index) in projects" 
        :key="index"
        class="project-card"
        :class="{ 'active': activeIndex === index }"
        @mouseenter="activeIndex = index"
        @mouseleave="activeIndex = null"
      >
        <!-- Project Header -->
        <div class="project-header">
          <div class="folder-icon">
            <span v-if="activeIndex === index">📂</span>
            <span v-else>📁</span>
          </div>
          <h3 class="project-name">{{ project.name }}</h3>
          <div class="project-links">
            <a 
              v-if="project.github" 
              :href="project.github" 
              target="_blank" 
              rel="noopener"
              class="project-link"
            >
              [GH]
            </a>
            <a 
              v-if="project.demo" 
              :href="project.demo" 
              target="_blank" 
              rel="noopener"
              class="project-link"
            >
              [DEMO]
            </a>
          </div>
        </div>
        
        <!-- Project Description -->
        <p class="project-description">{{ project.description }}</p>
        
        <!-- Project Stats -->
        <div class="project-stats">
          <div class="stat">
            <span class="stat-label">LANG:</span>
            <span class="stat-value">{{ project.language }}</span>
          </div>
          <div class="stat">
            <span class="stat-label">STAT:</span>
            <span class="stat-value" :class="project.status">{{ project.status }}</span>
          </div>
        </div>
        
        <!-- Tech Stack -->
        <div class="project-tech">
          <span 
            v-for="(tech, tIndex) in project.technologies" 
            :key="tIndex" 
            class="project-tech-item"
          >
            {{ tech }}
          </span>
        </div>
        
        <!-- ASCII Decoration -->
        <pre class="project-ascii" v-if="activeIndex === index">
+------------------+
| RUNNING...       |
+------------------+
        </pre>
      </div>
    </div>
    
    <!-- Load More Indicator -->
    <div class="load-more">
      <span class="prompt-user">ls -la projects/</span>
      <div class="file-list">
        <span v-for="(project, index) in projects" :key="index" class="file-item">
          drwxr-xr-x {{ project.name.toLowerCase().replace(/\s+/g, '_') }}/
        </span>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Project {
  name: string
  description: string
  technologies: string[]
  language: string
  status: string
  github?: string
  demo?: string
}

const props = defineProps<{
  title: string
  projects: Project[]
}>()

const activeIndex = ref<number | null>(null)
</script>

<style scoped>
.projects-section {
  margin: var(--space-xxl) 0;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: var(--space-lg);
  margin-top: var(--space-xl);
}

.project-card {
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  padding: var(--space-lg);
  position: relative;
  transition: all 0.3s;
  overflow: hidden;
}

.project-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(0, 255, 65, 0.05),
    transparent
  );
  transition: left 0.5s;
}

.project-card:hover::before {
  left: 100%;
}

.project-card.active {
  border-color: var(--text-primary);
  box-shadow: 0 0 20px rgba(0, 255, 65, 0.15);
}

.project-header {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
  border-bottom: 1px dashed var(--border-color);
  padding-bottom: var(--space-sm);
}

.folder-icon {
  font-size: 1.2rem;
}

.project-name {
  flex: 1;
  margin: 0;
  color: var(--text-primary);
  font-size: 1.1rem;
}

.project-name::before {
  content: '';
}

.project-links {
  display: flex;
  gap: var(--space-xs);
}

.project-link {
  color: var(--accent-cyan);
  font-size: 0.8rem;
  padding: 2px 6px;
  border: 1px solid var(--border-color);
  transition: all 0.3s;
}

.project-link::before,
.project-link::after {
  content: '';
}

.project-link:hover {
  background: var(--accent-cyan);
  color: var(--bg-primary);
  box-shadow: 0 0 10px var(--accent-cyan);
}

.project-description {
  color: var(--text-secondary);
  font-size: 0.9rem;
  line-height: 1.6;
  margin-bottom: var(--space-md);
}

.project-stats {
  display: flex;
  gap: var(--space-lg);
  margin-bottom: var(--space-md);
  font-size: 0.8rem;
}

.stat {
  display: flex;
  gap: var(--space-xs);
}

.stat-label {
  color: var(--text-dim);
}

.stat-value {
  color: var(--accent-amber);
}

.stat-value.active {
  color: var(--text-primary);
}

.stat-value.completed {
  color: var(--accent-cyan);
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-xs);
}

.project-tech-item {
  border: 1px solid var(--border-color);
  padding: 2px 8px;
  font-size: 0.75rem;
  color: var(--text-dim);
  background: var(--bg-terminal);
}

.project-tech-item::before {
  content: '#';
  color: var(--text-muted);
  margin-right: 2px;
}

.project-tech-item::after {
  content: '';
}

.project-ascii {
  position: absolute;
  bottom: var(--space-sm);
  right: var(--space-sm);
  color: var(--text-primary);
  font-size: 0.6rem;
  opacity: 0.5;
  animation: ascii-flicker 0.5s infinite;
}

@keyframes ascii-flicker {
  0%, 100% { opacity: 0.5; }
  50% { opacity: 0.8; }
}

/* Load More Section */
.load-more {
  margin-top: var(--space-xxl);
  padding: var(--space-lg);
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
}

.file-list {
  margin-top: var(--space-md);
  display: flex;
  flex-direction: column;
  gap: var(--space-xs);
}

.file-item {
  color: var(--accent-cyan);
  font-size: 0.85rem;
}

.file-item::before {
  content: '';
}

@media (max-width: 768px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
  
  .project-header {
    flex-wrap: wrap;
  }
}
</style>
