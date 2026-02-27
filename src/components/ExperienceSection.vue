<template>
  <section class="experience-section">
    <h2 class="glitch" :data-text="title">{{ title }}</h2>
    
    <div class="timeline">
      <div 
        v-for="(job, index) in experiences" 
        :key="index" 
        class="timeline-item"
        :class="{ 'glitching': activeGlitch === index }"
        @mouseenter="triggerGlitch(index)"
      >
        <!-- Timeline Connector -->
        <div class="timeline-connector">
          <div class="timeline-dot"></div>
          <div v-if="index < experiences.length - 1" class="timeline-line"></div>
        </div>
        
        <!-- Job Card -->
        <div class="job-card">
          <div class="job-header">
            <div class="job-title-section">
              <h3 class="job-title">{{ job.title }}</h3>
              <span class="job-company">
                <span class="at">@</span>{{ job.company }}
              </span>
            </div>
            <div class="job-meta">
              <span class="job-period">[ {{ job.period }} ]</span>
              <span class="job-location">{{ job.location }}</span>
            </div>
          </div>
          
          <!-- Job Description -->
          <ul class="job-duties">
            <li v-for="(duty, dIndex) in job.duties" :key="dIndex">
              {{ duty }}
            </li>
          </ul>
          
          <!-- Tech Stack Tags -->
          <div class="job-tech">
            <span class="tech-label">TECH:</span>
            <span 
              v-for="(tech, tIndex) in job.technologies" 
              :key="tIndex" 
              class="job-tech-tag"
            >
              {{ tech }}
            </span>
          </div>
          
          <!-- ASCII Corner Decoration -->
          <pre class="corner-decoration">+--</pre>
        </div>
      </div>
    </div>
    
    <!-- End Marker -->
    <pre class="timeline-end">
/*==========[ EXPERIENCE_DATA_EOF ]==========*/
    </pre>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Experience {
  title: string
  company: string
  period: string
  location: string
  duties: string[]
  technologies: string[]
}

const props = defineProps<{
  title: string
  experiences: Experience[]
}>()

const activeGlitch = ref<number | null>(null)

const triggerGlitch = (index: number) => {
  activeGlitch.value = index
  setTimeout(() => {
    activeGlitch.value = null
  }, 300)
}
</script>

<style scoped>
.experience-section {
  margin: var(--space-xxl) 0;
}

.timeline {
  position: relative;
  margin-top: var(--space-xl);
  padding-left: var(--space-xl);
}

.timeline-item {
  display: flex;
  gap: var(--space-lg);
  margin-bottom: var(--space-xl);
  position: relative;
}

.timeline-item.glitching .job-card {
  animation: card-glitch 0.3s;
}

@keyframes card-glitch {
  0%, 100% { transform: translate(0); }
  20% { transform: translate(-2px, 2px); }
  40% { transform: translate(2px, -2px); }
  60% { transform: translate(-2px, 0); }
  80% { transform: translate(2px, 2px); }
}

.timeline-connector {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
}

.timeline-dot {
  width: 12px;
  height: 12px;
  background: var(--text-primary);
  border: 2px solid var(--bg-primary);
  box-shadow: 0 0 0 2px var(--text-primary);
  flex-shrink: 0;
}

.timeline-line {
  width: 2px;
  flex: 1;
  background: linear-gradient(
    to bottom,
    var(--text-dim) 0%,
    var(--border-color) 100%
  );
  min-height: 50px;
}

.job-card {
  flex: 1;
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  padding: var(--space-lg);
  position: relative;
  transition: all 0.3s;
}

.job-card:hover {
  border-color: var(--text-dim);
  box-shadow: 0 0 20px rgba(0, 255, 65, 0.1);
}

.job-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
  border-bottom: 1px dashed var(--border-color);
  padding-bottom: var(--space-sm);
}

.job-title-section {
  display: flex;
  align-items: baseline;
  gap: var(--space-sm);
  flex-wrap: wrap;
}

.job-title {
  margin: 0;
  color: var(--text-primary);
}

.job-title::before {
  content: '';
}

.job-company {
  color: var(--accent-cyan);
  font-size: 1rem;
}

.job-company .at {
  color: var(--text-dim);
  margin-right: 2px;
}

.job-meta {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: var(--space-xs);
}

.job-period {
  color: var(--accent-amber);
  font-size: 0.85rem;
}

.job-location {
  color: var(--text-dim);
  font-size: 0.8rem;
}

.job-duties {
  margin: var(--space-md) 0;
}

.job-duties li {
  margin-bottom: var(--space-sm);
  line-height: 1.6;
}

.job-duties li::before {
  content: '=>';
  color: var(--accent-cyan);
}

.job-tech {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--space-xs);
  margin-top: var(--space-md);
  padding-top: var(--space-sm);
  border-top: 1px solid var(--border-color);
}

.tech-label {
  color: var(--text-dim);
  font-size: 0.8rem;
  margin-right: var(--space-sm);
}

.job-tech-tag {
  border: 1px solid var(--border-color);
  padding: 2px 6px;
  font-size: 0.75rem;
  color: var(--text-secondary);
  background: var(--bg-terminal);
}

.job-tech-tag::before,
.job-tech-tag::after {
  content: '';
}

.corner-decoration {
  position: absolute;
  bottom: -0.5em;
  right: var(--space-md);
  color: var(--text-dim);
  font-size: 0.8rem;
  background: var(--bg-secondary);
  padding: 0 var(--space-xs);
}

.timeline-end {
  text-align: center;
  color: var(--text-dim);
  margin-top: var(--space-xl);
  font-size: 0.8rem;
}

@media (max-width: 768px) {
  .timeline {
    padding-left: var(--space-md);
  }
  
  .job-header {
    flex-direction: column;
  }
  
  .job-meta {
    align-items: flex-start;
  }
}
</style>
