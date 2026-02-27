<template>
  <div class="minimalist-resume">
    <!-- Clean Header -->
    <header class="minimal-header">
      <div class="header-content">
        <h1 class="name">{{ name }}</h1>
        <p class="title">{{ title }}</p>
        
        <div class="contact-row">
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
    </header>

    <!-- About Section -->
    <section class="minimal-section">
      <div class="section-marker">
        <span class="marker-line"></span>
        <span class="marker-dot"></span>
      </div>
      <div class="section-content">
        <p class="about-text">{{ about }}</p>
      </div>
    </section>

    <!-- Experience Section -->
    <section class="minimal-section">
      <div class="section-marker">
        <span class="marker-line"></span>
        <span class="marker-text">Experience</span>
      </div>
      <div class="section-content">
        <div 
          v-for="(job, index) in experience" 
          :key="index"
          class="experience-item"
        >
          <div class="item-header">
            <div class="item-main">
              <h3 class="item-title">{{ job.title }}</h3>
              <span class="item-company">{{ job.company }}</span>
            </div>
            <span class="item-date">{{ job.period }}</span>
          </div>
          <ul class="item-details">
            <li v-for="(detail, dIndex) in job.details" :key="dIndex">
              {{ detail }}
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section class="minimal-section">
      <div class="section-marker">
        <span class="marker-line"></span>
        <span class="marker-text">Projects</span>
      </div>
      <div class="section-content">
        <div 
          v-for="(project, index) in projects" 
          :key="index"
          class="project-item"
        >
          <div class="project-header">
            <h3 class="project-name">{{ project.name }}</h3>
            <div class="project-links">
              <a 
                v-if="project.github" 
                :href="project.github" 
                target="_blank" 
                rel="noopener"
              >
                GitHub
              </a>
              <a 
                v-if="project.demo" 
                :href="project.demo" 
                target="_blank" 
                rel="noopener"
              >
                Demo
              </a>
            </div>
          </div>
          <p class="project-desc">{{ project.description }}</p>
          <div class="project-tech">
            <span v-for="(tech, tIndex) in project.technologies" :key="tIndex" class="tech-tag">
              {{ tech }}
            </span>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section class="minimal-section">
      <div class="section-marker">
        <span class="marker-line"></span>
        <span class="marker-text">Skills</span>
      </div>
      <div class="section-content">
        <div class="skills-grid">
          <div v-for="(category, index) in skills" :key="index" class="skill-category">
            <h4 class="category-name">{{ category.name }}</h4>
            <div class="skill-items">
              <span v-for="(skill, sIndex) in category.items" :key="sIndex" class="skill-item">
                {{ skill }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="minimal-footer">
      <span class="footer-line"></span>
      <p class="footer-text">{{ footerText }}</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  name: string
  title: string
  about: string
  contacts: Array<{ label: string; link: string }>
  experience: Array<{
    title: string
    company: string
    period: string
    details: string[]
  }>
  projects: Array<{
    name: string
    description: string
    technologies: string[]
    github?: string
    demo?: string
  }>
  skills: Array<{
    name: string
    items: string[]
  }>
  footerText: string
}>()
</script>

<style scoped>
/* ============================================
   HYPER-MINIMALIST STYLE
   Vercel/Next.js Ecosystem Aesthetic
   ============================================ */

.minimalist-resume {
  /* Color Palette - Pure Monochrome */
  --bg-primary: #ffffff;
  --bg-secondary: #fafafa;
  --text-primary: #18181b;
  --text-secondary: #71717a;
  --text-muted: #a1a1aa;
  --border-light: #e4e4e7;
  --border-subtle: #f4f4f5;
  
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: var(--bg-primary);
  color: var(--text-primary);
  line-height: 1.6;
  max-width: 680px;
  margin: 0 auto;
  padding: 4rem 1.5rem;
  font-size: 0.875rem;
}

/* ============================================
   HEADER
   ============================================ */
.minimal-header {
  margin-bottom: 4rem;
}

.name {
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 0.25rem;
  color: var(--text-primary);
}

.title {
  font-size: 0.875rem;
  color: var(--text-secondary);
  margin: 0 0 1.5rem;
  font-weight: 400;
}

.contact-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.5rem;
}

.contact-link {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 0.8125rem;
  transition: color 0.2s;
  position: relative;
}

.contact-link::after {
  content: '';
  position: absolute;
  bottom: -1px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--text-primary);
  transition: width 0.2s;
}

.contact-link:hover {
  color: var(--text-primary);
}

.contact-link:hover::after {
  width: 100%;
}

/* ============================================
   SECTIONS
   ============================================ */
.minimal-section {
  display: flex;
  gap: 2rem;
  margin-bottom: 3.5rem;
}

.section-marker {
  flex-shrink: 0;
  width: 80px;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  padding-top: 0.25rem;
}

.marker-line {
  width: 100%;
  height: 1px;
  background: var(--border-light);
  margin-bottom: 0.5rem;
}

.marker-dot {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--text-muted);
}

.marker-text {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  font-weight: 500;
}

.section-content {
  flex: 1;
}

/* ============================================
   ABOUT
   ============================================ */
.about-text {
  margin: 0;
  color: var(--text-secondary);
  line-height: 1.7;
}

/* ============================================
   EXPERIENCE
   ============================================ */
.experience-item {
  margin-bottom: 2rem;
}

.experience-item:last-child {
  margin-bottom: 0;
}

.item-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  margin-bottom: 0.5rem;
  flex-wrap: wrap;
  gap: 0.25rem;
}

.item-main {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.item-title {
  font-size: 0.9375rem;
  font-weight: 500;
  margin: 0;
  color: var(--text-primary);
}

.item-company {
  font-size: 0.8125rem;
  color: var(--text-secondary);
}

.item-company::before {
  content: '@';
  margin-right: 1px;
}

.item-date {
  font-size: 0.75rem;
  color: var(--text-muted);
  font-variant-numeric: tabular-nums;
}

.item-details {
  list-style: none;
  padding: 0;
  margin: 0;
}

.item-details li {
  position: relative;
  padding-left: 1rem;
  margin-bottom: 0.375rem;
  color: var(--text-secondary);
  font-size: 0.8125rem;
  line-height: 1.6;
}

.item-details li::before {
  content: '—';
  position: absolute;
  left: 0;
  color: var(--border-light);
}

/* ============================================
   PROJECTS
   ============================================ */
.project-item {
  margin-bottom: 2rem;
  padding-bottom: 2rem;
  border-bottom: 1px solid var(--border-subtle);
}

.project-item:last-child {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: none;
}

.project-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.375rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.project-name {
  font-size: 0.9375rem;
  font-weight: 500;
  margin: 0;
  color: var(--text-primary);
}

.project-links {
  display: flex;
  gap: 1rem;
}

.project-links a {
  font-size: 0.75rem;
  color: var(--text-muted);
  text-decoration: none;
  transition: color 0.2s;
}

.project-links a:hover {
  color: var(--text-primary);
}

.project-desc {
  margin: 0 0 0.75rem;
  color: var(--text-secondary);
  font-size: 0.8125rem;
  line-height: 1.6;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tech-tag {
  font-size: 0.6875rem;
  color: var(--text-muted);
  background: var(--bg-secondary);
  padding: 0.125rem 0.5rem;
  border-radius: 2px;
  border: 1px solid var(--border-subtle);
}

/* ============================================
   SKILLS
   ============================================ */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 1.5rem;
}

.skill-category {
  border-left: 1px solid var(--border-light);
  padding-left: 1rem;
}

.category-name {
  font-size: 0.6875rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-muted);
  margin: 0 0 0.5rem;
  font-weight: 500;
}

.skill-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.375rem;
}

.skill-item {
  font-size: 0.8125rem;
  color: var(--text-secondary);
}

.skill-item::after {
  content: ',';
  color: var(--border-light);
}

.skill-item:last-child::after {
  content: '';
}

/* ============================================
   FOOTER
   ============================================ */
.minimal-footer {
  margin-top: 5rem;
  padding-top: 2rem;
}

.footer-line {
  display: block;
  width: 100%;
  height: 1px;
  background: var(--border-light);
  margin-bottom: 1rem;
}

.footer-text {
  font-size: 0.75rem;
  color: var(--text-muted);
  margin: 0;
}

/* ============================================
   RESPONSIVE
   ============================================ */
@media (max-width: 640px) {
  .minimalist-resume {
    padding: 2.5rem 1rem;
  }
  
  .minimal-section {
    flex-direction: column;
    gap: 1rem;
  }
  
  .section-marker {
    width: auto;
    flex-direction: row;
    align-items: center;
    gap: 0.75rem;
    padding-top: 0;
  }
  
  .marker-line {
    width: 20px;
    margin-bottom: 0;
  }
  
  .item-header {
    flex-direction: column;
    gap: 0.125rem;
  }
  
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>
