<template>
  <div class="luxury-resume">
    <!-- Elegant Header -->
    <header class="luxury-header">
      <div class="header-decoration">
        <span class="deco-line"></span>
        <span class="deco-ornament">◆</span>
        <span class="deco-line"></span>
      </div>
      
      <div class="header-content">
        <p class="subtitle">The Art of Professional Presentation</p>
        <h1 class="main-title">
          <span class="title-line">Resume</span>
          <span class="title-line accent">Formatter</span>
        </h1>
        <p class="tagline">
          An Agent Skill for Crafting Exceptional Professional Narratives
        </p>
      </div>
      
      <div class="header-decoration bottom">
        <span class="deco-line short"></span>
        <span class="deco-ornament small">❦</span>
        <span class="deco-line short"></span>
      </div>
    </header>

    <!-- Introduction -->
    <section class="intro-section">
      <div class="section-header">
        <span class="section-number">I</span>
        <h2>Philosophy</h2>
      </div>
      
      <div class="intro-content">
        <p class="lead-text">
          In the realm of professional self-presentation, the <em>Resume Formatter</em> 
          stands as a distinguished artisan—transforming raw career data into 
          <span class="highlight">visually captivating narratives</span> that command attention 
          and convey excellence.
        </p>
        
        <blockquote class="elegant-quote">
          "First impressions are engraved in memory; we ensure yours is a masterpiece."
          <cite>— The Skill Manifesto</cite>
        </blockquote>
      </div>
    </section>

    <!-- Core Capabilities -->
    <section class="capabilities-section">
      <div class="section-header">
        <span class="section-number">II</span>
        <h2>Artisan Capabilities</h2>
      </div>
      
      <div class="capabilities-grid">
        <div class="capability-card" v-for="(cap, index) in capabilities" :key="index">
          <div class="card-icon">{{ cap.icon }}</div>
          <h3>{{ cap.title }}</h3>
          <p>{{ cap.description }}</p>
          <div class="card-footer">
            <span class="elegance-score">Elegance: {{ cap.elegance }}/10</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Style Collection -->
    <section class="collection-section">
      <div class="section-header">
        <span class="section-number">III</span>
        <h2>Curated Style Collection</h2>
      </div>
      
      <div class="styles-showcase">
        <div 
          class="style-item" 
          v-for="(style, index) in styleCollection" 
          :key="index"
          :class="{ 'featured': style.featured }"
        >
          <div class="style-swatch" :style="{ background: style.color }"></div>
          <div class="style-info">
            <h3>{{ style.name }}</h3>
            <p class="style-desc">{{ style.description }}</p>
            <div class="style-tags">
              <span v-for="(tag, tIndex) in style.tags" :key="tIndex" class="style-tag">
                {{ tag }}
              </span>
            </div>
          </div>
          <div v-if="style.featured" class="featured-badge">Signature</div>
        </div>
      </div>
    </section>

    <!-- Technical Specifications -->
    <section class="specs-section">
      <div class="section-header">
        <span class="section-number">IV</span>
        <h2>Technical Specifications</h2>
      </div>
      
      <div class="specs-content">
        <div class="spec-column">
          <h3>Typography Partners</h3>
          <ul class="elegant-list">
            <li v-for="(font, index) in typographyPartners" :key="index">
              <span class="font-name">{{ font.name }}</span>
              <span class="font-role">{{ font.role }}</span>
            </li>
          </ul>
        </div>
        
        <div class="spec-column">
          <h3>Animation Ateliers</h3>
          <ul class="elegant-list">
            <li v-for="(anim, index) in animationAteliers" :key="index">
              <span class="atelier-name">{{ anim.name }}</span>
              <span class="atelier-specialty">{{ anim.specialty }}</span>
            </li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Usage Ceremony -->
    <section class="ceremony-section">
      <div class="section-header">
        <span class="section-number">V</span>
        <h2>The Usage Ceremony</h2>
      </div>
      
      <div class="ceremony-steps">
        <div class="ceremony-step" v-for="(step, index) in ceremonySteps" :key="index">
          <div class="step-number">{{ romanize(index + 1) }}</div>
          <div class="step-content">
            <h3>{{ step.title }}</h3>
            <p>{{ step.description }}</p>
          </div>
          <div class="step-connector" v-if="index < ceremonySteps.length - 1"></div>
        </div>
      </div>
    </section>

    <!-- Signature Footer -->
    <footer class="luxury-footer">
      <div class="footer-ornament">
        <span class="ornament-line"></span>
        <span class="ornament-symbol">❖</span>
        <span class="ornament-line"></span>
      </div>
      
      <div class="footer-content">
        <p class="craftsmanship-note">
          Crafted with precision. Designed for distinction.
        </p>
        <p class="collection-meta">
          <span class="meta-item">Est. 2024</span>
          <span class="meta-separator">•</span>
          <span class="meta-item">Skill Collection</span>
          <span class="meta-separator">•</span>
          <span class="meta-item">AI Artisan Series</span>
        </p>
      </div>
      
      <div class="footer-seal">
        <div class="seal-circle">
          <span class="seal-text">RF</span>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
const capabilities = [
  {
    icon: '✦',
    title: 'Intelligent Tag Extraction',
    description: 'Automatically distills key technologies and methodologies from project narratives, presenting them as refined visual badges.',
    elegance: 9
  },
  {
    icon: '⚜',
    title: 'Bespoke Typography',
    description: 'Curates sophisticated font pairings from Google Fonts, tailored to each profession\'s unique character and tone.',
    elegance: 10
  },
  {
    icon: '◈',
    title: 'Dynamic Interactions',
    description: 'Integrates premium animation libraries for fluid, purposeful micro-interactions that delight without distracting.',
    elegance: 8
  },
  {
    icon: '❋',
    title: 'Profession Adaptation',
    description: 'Dynamically adjusts layouts, color palettes, and spacing to match industry expectations and personal brand.',
    elegance: 9
  }
]

const styleCollection = [
  {
    name: 'Hyper-Minimalist',
    description: 'The signature Vercel-inspired aesthetic. Monochrome sophistication with surgical precision in spacing and typography.',
    color: '#18181B',
    tags: ['Default', 'Tech', 'Modern'],
    featured: true
  },
  {
    name: 'Cyberpunk Bold',
    description: 'Dark mode luxury with neon accents. For those who command attention in the digital frontier.',
    color: '#0A0A0A',
    tags: ['Dark', 'Neon', 'Bold']
  },
  {
    name: 'Elegant Serif',
    description: 'Warm ivory canvases with refined serif typography. Traditional sophistication meets contemporary clarity.',
    color: '#FDFBF7',
    tags: ['Classic', 'Editorial', 'Warm']
  },
  {
    name: 'Creative Playful',
    description: 'Morandi-inspired pastels with generous whitespace. For the imaginative professional.',
    color: '#E5989B',
    tags: ['Colorful', 'Friendly', 'Artistic']
  },
  {
    name: 'Corporate Crisp',
    description: 'Impeccable white space with authoritative navy accents. Boardroom-ready presentation.',
    color: '#1D3557',
    tags: ['Professional', 'Clean', 'Trust']
  }
]

const typographyPartners = [
  { name: 'Playfair Display', role: 'Editorial Headers' },
  { name: 'Inter', role: 'Modern Interface' },
  { name: 'Cormorant Garamond', role: 'Literary Elegance' },
  { name: 'JetBrains Mono', role: 'Technical Precision' },
  { name: 'Outfit', role: 'Geometric Display' }
]

const animationAteliers = [
  { name: 'react-bits', specialty: 'Text Reveal Artistry' },
  { name: 'Framer Motion', specialty: 'Fluid Transitions' },
  { name: 'GSAP', specialty: 'Timeline Choreography' },
  { name: 'vue-bits', specialty: 'Vue-Native Elegance' }
]

const ceremonySteps = [
  {
    title: 'Consultation',
    description: 'Agent reviews profession type, style preferences, and available reference materials.'
  },
  {
    title: 'Curation',
    description: 'Selection of appropriate typography, color palette, and layout structure from curated archives.'
  },
  {
    title: 'Extraction',
    description: 'Intelligent parsing of content to identify and tag key technologies and achievements.'
  },
  {
    title: 'Composition',
    description: 'Assembly of all elements with precise attention to spacing, hierarchy, and flow.'
  },
  {
    title: 'Refinement',
    description: 'Final accessibility checks and micro-interaction polishing for flawless delivery.'
  }
]

const romanize = (num: number): string => {
  const romans = ['I', 'II', 'III', 'IV', 'V', 'VI', 'VII', 'VIII', 'IX', 'X']
  return romans[num - 1] || String(num)
}
</script>

<style scoped>
/* ============================================
   LUXURY ELEGANT STYLE
   ============================================ */

.luxury-resume {
  --bg-ivory: #FDFBF7;
  --bg-warm: #FFFCF9;
  --text-charcoal: #2C2C2C;
  --text-brown: #4A4A4A;
  --accent-rose: #C9A9A6;
  --accent-sage: #8FA395;
  --accent-terracotta: #B8956A;
  --accent-gold: #C9A227;
  --border-subtle: rgba(44, 44, 44, 0.1);
  
  font-family: 'Cormorant Garamond', 'Georgia', serif;
  background: var(--bg-ivory);
  color: var(--text-charcoal);
  line-height: 1.8;
  max-width: 900px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

/* Typography */
h1, h2, h3 {
  font-family: 'Playfair Display', 'Times New Roman', serif;
  font-weight: 400;
  letter-spacing: 0.02em;
}

/* ============================================
   HEADER
   ============================================ */
.luxury-header {
  text-align: center;
  padding: 3rem 0 4rem;
  margin-bottom: 3rem;
}

.header-decoration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.header-decoration.bottom {
  margin-top: 2rem;
  margin-bottom: 0;
}

.deco-line {
  display: block;
  width: 100px;
  height: 1px;
  background: linear-gradient(
    90deg,
    transparent,
    var(--accent-rose),
    transparent
  );
}

.deco-line.short {
  width: 60px;
}

.deco-ornament {
  color: var(--accent-rose);
  font-size: 1.2rem;
}

.deco-ornament.small {
  font-size: 0.9rem;
}

.subtitle {
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.3em;
  color: var(--accent-terracotta);
  margin-bottom: 1.5rem;
}

.main-title {
  font-size: 4rem;
  line-height: 1.1;
  margin: 0;
}

.title-line {
  display: block;
}

.title-line.accent {
  font-style: italic;
  color: var(--accent-rose);
}

.tagline {
  font-size: 1.1rem;
  color: var(--text-brown);
  font-style: italic;
  margin-top: 1.5rem;
  max-width: 500px;
  margin-left: auto;
  margin-right: auto;
}

/* ============================================
   SECTIONS
   ============================================ */
section {
  margin-bottom: 5rem;
}

.section-header {
  display: flex;
  align-items: baseline;
  gap: 1rem;
  margin-bottom: 2.5rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid var(--border-subtle);
}

.section-number {
  font-family: 'Playfair Display', serif;
  font-size: 2.5rem;
  color: var(--accent-rose);
  font-style: italic;
  line-height: 1;
}

.section-header h2 {
  font-size: 1.8rem;
  margin: 0;
  color: var(--text-charcoal);
}

/* ============================================
   INTRO SECTION
   ============================================ */
.lead-text {
  font-size: 1.25rem;
  line-height: 1.9;
  color: var(--text-charcoal);
  margin-bottom: 2.5rem;
}

.highlight {
  color: var(--accent-terracotta);
  font-style: italic;
}

.elegant-quote {
  border-left: 2px solid var(--accent-rose);
  padding-left: 2rem;
  margin: 0;
  font-style: italic;
  font-size: 1.1rem;
  color: var(--text-brown);
}

.elegant-quote cite {
  display: block;
  margin-top: 1rem;
  font-size: 0.9rem;
  color: var(--accent-rose);
  font-style: normal;
}

/* ============================================
   CAPABILITIES
   ============================================ */
.capabilities-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
}

.capability-card {
  background: var(--bg-warm);
  padding: 2rem;
  border: 1px solid var(--border-subtle);
  position: relative;
  transition: all 0.4s ease;
}

.capability-card:hover {
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.05);
  transform: translateY(-4px);
}

.card-icon {
  font-size: 2rem;
  color: var(--accent-rose);
  margin-bottom: 1rem;
}

.capability-card h3 {
  font-size: 1.2rem;
  margin: 0 0 1rem;
  color: var(--text-charcoal);
}

.capability-card p {
  font-size: 0.95rem;
  color: var(--text-brown);
  line-height: 1.7;
  margin-bottom: 1.5rem;
}

.card-footer {
  border-top: 1px solid var(--border-subtle);
  padding-top: 1rem;
}

.elegance-score {
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--accent-terracotta);
}

/* ============================================
   STYLE COLLECTION
   ============================================ */
.styles-showcase {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.style-item {
  display: flex;
  align-items: center;
  gap: 1.5rem;
  padding: 1.5rem;
  background: var(--bg-warm);
  border: 1px solid var(--border-subtle);
  position: relative;
  transition: all 0.3s ease;
}

.style-item:hover {
  border-color: var(--accent-rose);
}

.style-item.featured {
  background: var(--text-charcoal);
  color: var(--bg-ivory);
}

.style-swatch {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  flex-shrink: 0;
  border: 3px solid var(--bg-ivory);
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.style-info {
  flex: 1;
}

.style-info h3 {
  font-size: 1.3rem;
  margin: 0 0 0.5rem;
}

.style-item.featured .style-info h3 {
  color: var(--bg-ivory);
}

.style-desc {
  font-size: 0.95rem;
  color: var(--text-brown);
  margin: 0 0 0.75rem;
  line-height: 1.6;
}

.style-item.featured .style-desc {
  color: rgba(253, 251, 247, 0.8);
}

.style-tags {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.style-tag {
  font-family: 'Inter', sans-serif;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  padding: 0.25rem 0.75rem;
  background: var(--bg-ivory);
  color: var(--text-charcoal);
  border: 1px solid var(--border-subtle);
}

.style-item.featured .style-tag {
  background: transparent;
  border-color: rgba(253, 251, 247, 0.3);
  color: var(--bg-ivory);
}

.featured-badge {
  position: absolute;
  top: -10px;
  right: 1.5rem;
  font-family: 'Inter', sans-serif;
  font-size: 0.65rem;
  text-transform: uppercase;
  letter-spacing: 0.15em;
  padding: 0.35rem 1rem;
  background: var(--accent-gold);
  color: var(--text-charcoal);
}

/* ============================================
   SPECIFICATIONS
   ============================================ */
.specs-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 3rem;
}

.spec-column h3 {
  font-size: 1.1rem;
  margin: 0 0 1.5rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--accent-terracotta);
}

.elegant-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.elegant-list li {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  padding: 0.75rem 0;
  border-bottom: 1px solid var(--border-subtle);
}

.font-name, .atelier-name {
  font-weight: 500;
  color: var(--text-charcoal);
}

.font-role, .atelier-specialty {
  font-size: 0.85rem;
  color: var(--text-brown);
  font-style: italic;
}

/* ============================================
   CEREMONY
   ============================================ */
.ceremony-steps {
  position: relative;
}

.ceremony-step {
  display: flex;
  gap: 2rem;
  margin-bottom: 2.5rem;
  position: relative;
}

.step-number {
  font-family: 'Playfair Display', serif;
  font-size: 2rem;
  color: var(--accent-rose);
  font-style: italic;
  width: 60px;
  flex-shrink: 0;
  text-align: right;
}

.step-content {
  flex: 1;
  padding-bottom: 2rem;
  border-bottom: 1px solid var(--border-subtle);
}

.ceremony-step:last-child .step-content {
  border-bottom: none;
  padding-bottom: 0;
}

.step-content h3 {
  font-size: 1.2rem;
  margin: 0 0 0.75rem;
  color: var(--text-charcoal);
}

.step-content p {
  font-size: 0.95rem;
  color: var(--text-brown);
  line-height: 1.7;
  margin: 0;
}

/* ============================================
   FOOTER
   ============================================ */
.luxury-footer {
  text-align: center;
  padding-top: 4rem;
  margin-top: 4rem;
  border-top: 1px solid var(--border-subtle);
}

.footer-ornament {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-bottom: 2rem;
}

.ornament-line {
  width: 80px;
  height: 1px;
  background: var(--accent-rose);
}

.ornament-symbol {
  color: var(--accent-rose);
  font-size: 1.2rem;
}

.craftsmanship-note {
  font-size: 1.1rem;
  font-style: italic;
  color: var(--text-charcoal);
  margin-bottom: 1rem;
}

.collection-meta {
  font-family: 'Inter', sans-serif;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: var(--text-brown);
}

.meta-separator {
  margin: 0 0.75rem;
  color: var(--accent-rose);
}

.footer-seal {
  margin-top: 3rem;
}

.seal-circle {
  width: 60px;
  height: 60px;
  border: 2px solid var(--accent-rose);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
}

.seal-text {
  font-family: 'Playfair Display', serif;
  font-size: 1.5rem;
  color: var(--accent-rose);
  letter-spacing: 0.1em;
}

/* ============================================
   RESPONSIVE
   ============================================ */
@media (max-width: 768px) {
  .luxury-resume {
    padding: 2rem 1.5rem;
  }
  
  .main-title {
    font-size: 2.5rem;
  }
  
  .capabilities-grid {
    grid-template-columns: 1fr;
  }
  
  .style-item {
    flex-direction: column;
    text-align: center;
  }
  
  .ceremony-step {
    flex-direction: column;
    gap: 1rem;
  }
  
  .step-number {
    text-align: left;
    width: auto;
  }
  
  .specs-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }
}
</style>
