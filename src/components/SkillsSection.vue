<template>
  <section class="skills-section">
    <h2 class="glitch" :data-text="title">{{ title }}</h2>
    
    <div class="skills-grid">
      <div v-for="(category, index) in skillCategories" :key="index" class="skill-category">
        <div class="category-header">
          <span class="category-icon">{{ category.icon }}</span>
          <h3>{{ category.name }}</h3>
        </div>
        
        <div class="skill-bars">
          <div v-for="skill in category.skills" :key="skill.name" class="skill-item">
            <div class="skill-info">
              <span class="skill-name">{{ skill.name }}</span>
              <span class="skill-level">{{ skill.level }}%</span>
            </div>
            <div class="skill-bar-container">
              <div 
                class="skill-bar" 
                :style="{ width: skill.level + '%' }"
                :data-level="getLevelLabel(skill.level)"
              >
                <span class="bar-glitch"></span>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Decorative ASCII -->
        <pre class="category-footer">+{{ '-'.repeat(category.name.length + 2) }}+</pre>
      </div>
    </div>
    
    <!-- Tech Tags Cloud -->
    <div class="tech-cloud">
      <h3>TECH_STACK</h3>
      <div class="tags-container">
        <span 
          v-for="(tag, index) in allTags" 
          :key="index" 
          class="tech-tag"
          :style="getTagStyle(index)"
        >
          {{ tag }}
        </span>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue'

interface Skill {
  name: string
  level: number
}

interface SkillCategory {
  name: string
  icon: string
  skills: Skill[]
}

const props = defineProps<{
  title: string
  skillCategories: SkillCategory[]
  additionalTags?: string[]
}>()

const allTags = computed(() => {
  const tags = new Set<string>()
  props.skillCategories.forEach(cat => {
    cat.skills.forEach(skill => tags.add(skill.name))
  })
  props.additionalTags?.forEach(tag => tags.add(tag))
  return Array.from(tags)
})

const getLevelLabel = (level: number): string => {
  if (level >= 90) return 'EXPERT'
  if (level >= 80) return 'ADVANCED'
  if (level >= 60) return 'INTERMEDIATE'
  return 'BEGINNER'
}

const getTagStyle = (index: number) => {
  const hues = [120, 180, 300, 60, 0] // Green, Cyan, Magenta, Yellow, Red
  const hue = hues[index % hues.length]
  const delay = index * 0.1
  return {
    animationDelay: `${delay}s`,
    color: `hsl(${hue}, 100%, 50%)`,
    borderColor: `hsl(${hue}, 100%, 30%)`
  }
}
</script>

<style scoped>
.skills-section {
  margin: var(--space-xxl) 0;
}

.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: var(--space-xl);
  margin-top: var(--space-lg);
}

.skill-category {
  border: 1px solid var(--border-color);
  background: var(--bg-secondary);
  padding: var(--space-lg);
}

.category-header {
  display: flex;
  align-items: center;
  gap: var(--space-sm);
  margin-bottom: var(--space-lg);
  border-bottom: 1px dashed var(--border-color);
  padding-bottom: var(--space-sm);
}

.category-header h3::before {
  content: '';
}

.category-icon {
  font-size: 1.5rem;
}

.skill-item {
  margin-bottom: var(--space-md);
}

.skill-info {
  display: flex;
  justify-content: space-between;
  margin-bottom: var(--space-xs);
  font-size: 0.85rem;
}

.skill-name {
  color: var(--text-secondary);
}

.skill-level {
  color: var(--text-dim);
  font-size: 0.8rem;
}

.skill-bar-container {
  height: 8px;
  background: var(--bg-terminal);
  border: 1px solid var(--border-color);
  position: relative;
  overflow: hidden;
}

.skill-bar {
  height: 100%;
  background: linear-gradient(90deg, var(--text-dim) 0%, var(--text-primary) 100%);
  position: relative;
  transition: width 1s ease-out;
}

.skill-bar::after {
  content: attr(data-level);
  position: absolute;
  right: 4px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.6rem;
  color: var(--bg-primary);
  opacity: 0.8;
}

.bar-glitch {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(0, 255, 65, 0.3) 50%,
    transparent 100%
  );
  animation: bar-shine 2s infinite;
}

@keyframes bar-shine {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(200%); }
}

.category-footer {
  text-align: center;
  color: var(--text-dim);
  margin-top: var(--space-md);
  font-size: 0.8rem;
}

/* Tech Cloud */
.tech-cloud {
  margin-top: var(--space-xxl);
  text-align: center;
}

.tech-cloud h3::before {
  content: '<< ';
}

.tech-cloud h3::after {
  content: ' >>';
}

.tags-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--space-sm);
  margin-top: var(--space-lg);
}

.tech-tag {
  border: 1px solid var(--border-color);
  padding: var(--space-xs) var(--space-sm);
  font-size: 0.85rem;
  background: var(--bg-secondary);
  animation: tag-pulse 3s ease-in-out infinite;
  transition: all 0.3s;
}

.tech-tag:hover {
  transform: scale(1.1);
  box-shadow: 0 0 15px currentColor;
}

.tech-tag::before,
.tech-tag::after {
  content: '';
}

@keyframes tag-pulse {
  0%, 100% { opacity: 0.7; }
  50% { opacity: 1; }
}

@media (max-width: 768px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
