<template>
  <div class="app-container" :class="currentStyle">
    <!-- Dynamic Background Layer -->
    <div class="background-layer" :class="currentStyle"></div>
    
    <!-- Style Switcher -->
    <div class="style-switcher" :class="currentStyle">
      <button 
        class="switch-btn" 
        :class="{ active: currentStyle === 'cyberpunk' }"
        @click="currentStyle = 'cyberpunk'"
      >
        <span class="btn-icon">⌨️</span>
        <span class="btn-label">Terminal</span>
      </button>
      <button 
        class="switch-btn luxury" 
        :class="{ active: currentStyle === 'luxury' }"
        @click="currentStyle = 'luxury'"
      >
        <span class="btn-icon">✦</span>
        <span class="btn-label">Elegant</span>
      </button>
      <button 
        class="switch-btn minimal" 
        :class="{ active: currentStyle === 'minimal' }"
        @click="currentStyle = 'minimal'"
      >
        <span class="btn-icon">◈</span>
        <span class="btn-label">Minimal</span>
      </button>
    </div>
    
    <!-- Resume Views -->
    <div class="resume-wrapper">
      <template v-if="currentStyle === 'cyberpunk'">
        <div class="cyberpunk-resume">
          <AsciiHeader 
            :name="resumeData.name"
            :role="resumeData.role"
            :location="resumeData.location"
            :status="resumeData.status"
            :contact-info="resumeData.contactInfo"
          />
          
          <hr class="divider">
          
          <AboutSection 
            title="ABOUT"
            :content="resumeData.about"
            comment="Initializing personal data..."
          />
          
          <SkillsSection 
            title="SKILLS"
            :skill-categories="resumeData.skillCategories"
            :additional-tags="resumeData.additionalTags"
          />
          
          <ExperienceSection 
            title="EXPERIENCE"
            :experiences="resumeData.experiences"
          />
          
          <ProjectsSection 
            title="PROJECTS"
            :projects="resumeData.projects"
          />
          
          <AsciiFooter 
            :name="resumeData.name"
            :system-info="resumeData.systemInfo"
            :contacts="resumeData.contactInfo"
          />
        </div>
      </template>
      
      <template v-else-if="currentStyle === 'luxury'">
        <SkillResume />
      </template>
      
      <template v-else>
        <MinimalistResume 
          :name="minimalData.name"
          :title="minimalData.title"
          :about="minimalData.about"
          :contacts="minimalData.contacts"
          :experience="minimalData.experience"
          :projects="minimalData.projects"
          :skills="minimalData.skills"
          :footer-text="minimalData.footerText"
        />
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch, onMounted } from 'vue'
import AsciiHeader from './components/AsciiHeader.vue'
import AboutSection from './components/AboutSection.vue'
import SkillsSection from './components/SkillsSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import AsciiFooter from './components/AsciiFooter.vue'
import SkillResume from './SkillResume.vue'
import MinimalistResume from './MinimalistResume.vue'

const currentStyle = ref<'cyberpunk' | 'luxury' | 'minimal'>('cyberpunk')

// Background colors for each style
const bgColors = {
  cyberpunk: '#0a0a0a',
  luxury: '#FDFBF7',
  minimal: '#ffffff'
}

// Update body background when style changes
watch(currentStyle, (newStyle) => {
  document.body.style.backgroundColor = bgColors[newStyle]
}, { immediate: true })

onMounted(() => {
  document.body.style.backgroundColor = bgColors[currentStyle.value]
  document.body.style.transition = 'background-color 0.5s ease'
})

// Data for cyberpunk/luxury style
const resumeData = {
  name: 'YOUR_NAME',
  role: 'Full Stack Developer',
  location: 'Earth, Solar System',
  status: 'AVAILABLE',
  
  contactInfo: [
    { label: 'GitHub', link: 'https://github.com/yourname' },
    { label: 'LinkedIn', link: 'https://linkedin.com/in/yourname' },
    { label: 'Email', link: 'mailto:your.email@example.com' },
    { label: 'Blog', link: 'https://yourblog.com' }
  ],
  
  about: `const developer = {
  passion: "Building things that matter",
  focus: ["Clean Code", "User Experience", "Performance"],
  philosophy: "Code is poetry, architecture is art",
  currently: "Exploring the boundaries of web tech",
  coffee: "Black, no sugar",
  
  init() {
    this.learn();
    this.build();
    this.repeat();
  }
}`,

  skillCategories: [
    {
      name: 'FRONTEND',
      icon: '🎨',
      skills: [
        { name: 'Vue.js', level: 95 },
        { name: 'React', level: 85 },
        { name: 'TypeScript', level: 90 },
        { name: 'CSS/Tailwind', level: 88 }
      ]
    },
    {
      name: 'BACKEND',
      icon: '⚙️',
      skills: [
        { name: 'Node.js', level: 85 },
        { name: 'Python', level: 80 },
        { name: 'PostgreSQL', level: 75 },
        { name: 'Redis', level: 70 }
      ]
    },
    {
      name: 'DEVOPS',
      icon: '🚀',
      skills: [
        { name: 'Docker', level: 80 },
        { name: 'AWS', level: 75 },
        { name: 'CI/CD', level: 78 },
        { name: 'Linux', level: 82 }
      ]
    }
  ],
  
  additionalTags: ['Git', 'REST API', 'GraphQL', 'WebSocket', 'Microservices', 'Agile'],
  
  experiences: [
    {
      title: 'Senior Frontend Engineer',
      company: 'TechCorp Inc.',
      period: '2022 - PRESENT',
      location: 'Remote',
      duties: [
        'Led frontend architecture for 3 major product lines',
        'Reduced bundle size by 40% through code optimization',
        'Mentored 5 junior developers in modern web practices',
        'Implemented design system used across 12 products'
      ],
      technologies: ['Vue 3', 'TypeScript', 'Vite', 'Pinia', 'Tailwind']
    },
    {
      title: 'Full Stack Developer',
      company: 'StartupXYZ',
      period: '2020 - 2022',
      location: 'San Francisco, CA',
      duties: [
        'Built MVP from scratch, scaled to 100K users',
        'Designed and implemented microservices architecture',
        'Set up CI/CD pipelines reducing deploy time by 60%',
        'Collaborated with design team on UX improvements'
      ],
      technologies: ['React', 'Node.js', 'MongoDB', 'Docker', 'AWS']
    },
    {
      title: 'Junior Developer',
      company: 'Digital Agency',
      period: '2018 - 2020',
      location: 'New York, NY',
      duties: [
        'Developed 20+ websites for various clients',
        'Maintained and optimized legacy codebase',
        'Participated in agile development processes'
      ],
      technologies: ['JavaScript', 'PHP', 'MySQL', 'WordPress']
    }
  ],
  
  projects: [
    {
      name: 'Neon Dashboard',
      description: 'A cyberpunk-inspired analytics dashboard with real-time data visualization and dark mode aesthetics.',
      technologies: ['Vue 3', 'D3.js', 'WebSocket', 'Node.js'],
      language: 'TypeScript',
      status: 'active',
      github: 'https://github.com/yourname/neon-dashboard',
      demo: 'https://neon-dashboard.demo'
    },
    {
      name: 'Terminal Chat',
      description: 'A retro terminal-style chat application featuring ASCII art, command-line interface, and websocket messaging.',
      technologies: ['React', 'Socket.io', 'Express', 'MongoDB'],
      language: 'JavaScript',
      status: 'completed',
      github: 'https://github.com/yourname/terminal-chat'
    },
    {
      name: 'Code Forge',
      description: 'An online code editor with collaborative features, syntax highlighting, and cloud-based project management.',
      technologies: ['Vue.js', 'Monaco Editor', 'Firebase', 'Tailwind'],
      language: 'TypeScript',
      status: 'active',
      github: 'https://github.com/yourname/code-forge',
      demo: 'https://code-forge.demo'
    },
    {
      name: 'Glitch Art Generator',
      description: 'A web tool for creating glitch art effects on images with various distortion algorithms and filters.',
      technologies: ['Canvas API', 'WebGL', 'React', 'Vercel'],
      language: 'JavaScript',
      status: 'completed',
      github: 'https://github.com/yourname/glitch-art'
    }
  ],
  
  systemInfo: {
    os: 'Creativity_Linux',
    shell: 'bash'
  }
}

// Data for minimal style
const minimalData = {
  name: 'Your Name',
  title: 'Full Stack Developer',
  about: 'Building digital experiences with clean code and thoughtful design. Focused on creating performant, accessible, and user-centric applications. Passionate about open source and continuous learning.',
  
  contacts: [
    { label: 'github.com/yourname', link: 'https://github.com/yourname' },
    { label: 'linkedin.com/in/yourname', link: 'https://linkedin.com/in/yourname' },
    { label: 'your.email@example.com', link: 'mailto:your.email@example.com' },
    { label: 'yourwebsite.com', link: 'https://yourwebsite.com' }
  ],
  
  experience: [
    {
      title: 'Senior Frontend Engineer',
      company: 'TechCorp Inc.',
      period: '2022 — Present',
      details: [
        'Led frontend architecture for 3 major product lines',
        'Reduced bundle size by 40% through code optimization',
        'Mentored 5 junior developers in modern web practices',
        'Implemented design system used across 12 products'
      ]
    },
    {
      title: 'Full Stack Developer',
      company: 'StartupXYZ',
      period: '2020 — 2022',
      details: [
        'Built MVP from scratch, scaled to 100K users',
        'Designed and implemented microservices architecture',
        'Set up CI/CD pipelines reducing deploy time by 60%'
      ]
    },
    {
      title: 'Junior Developer',
      company: 'Digital Agency',
      period: '2018 — 2020',
      details: [
        'Developed 20+ websites for various clients',
        'Maintained and optimized legacy codebase'
      ]
    }
  ],
  
  projects: [
    {
      name: 'Neon Dashboard',
      description: 'Real-time analytics dashboard with cyberpunk aesthetics',
      technologies: ['Vue 3', 'D3.js', 'WebSocket'],
      github: 'https://github.com/yourname/neon-dashboard',
      demo: 'https://neon-dashboard.demo'
    },
    {
      name: 'Terminal Chat',
      description: 'Retro terminal-style chat application with ASCII art',
      technologies: ['React', 'Socket.io', 'Express'],
      github: 'https://github.com/yourname/terminal-chat'
    },
    {
      name: 'Code Forge',
      description: 'Collaborative online code editor with cloud sync',
      technologies: ['Vue.js', 'Monaco Editor', 'Firebase'],
      github: 'https://github.com/yourname/code-forge',
      demo: 'https://code-forge.demo'
    }
  ],
  
  skills: [
    {
      name: 'Frontend',
      items: ['Vue.js', 'React', 'TypeScript', 'Tailwind CSS', 'Next.js']
    },
    {
      name: 'Backend',
      items: ['Node.js', 'Python', 'PostgreSQL', 'Redis', 'GraphQL']
    },
    {
      name: 'Tools',
      items: ['Docker', 'AWS', 'Git', 'CI/CD', 'Linux']
    }
  ],
  
  footerText: 'Built with Vue.js • Hosted on Vercel'
}
</script>

<style>
/* Global App Styles */
.app-container {
  position: relative;
  min-height: 100vh;
}

/* Background Layer - Full Screen */
.background-layer {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: -1;
  transition: background-color 0.5s ease;
}

.background-layer.cyberpunk {
  background-color: #0a0a0a;
}

.background-layer.luxury {
  background-color: #FDFBF7;
}

.background-layer.minimal {
  background-color: #ffffff;
}

/* Cyberpunk Resume */
.cyberpunk-resume {
  min-height: 100vh;
  padding-bottom: 3rem;
}

/* Style Switcher */
.style-switcher {
  position: fixed;
  top: 2rem;
  right: 2rem;
  display: flex;
  gap: 0.5rem;
  z-index: 1000;
  background: rgba(10, 10, 10, 0.8);
  padding: 0.5rem;
  border-radius: 8px;
  backdrop-filter: blur(10px);
  transition: all 0.3s;
}

.style-switcher.minimal {
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid #e4e4e7;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.switch-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.5rem 1rem;
  background: transparent;
  border: 1px solid #003b00;
  color: #008f11;
  font-family: 'Fira Code', monospace;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.3s;
}

.switch-btn:hover {
  border-color: #00ff41;
  color: #00ff41;
}

.switch-btn.active {
  background: #00ff41;
  color: #0a0a0a;
  border-color: #00ff41;
}

/* Luxury Button Style */
.switch-btn.luxury {
  font-family: 'Cormorant Garamond', serif;
  border-color: #C9A9A6;
  color: #C9A9A6;
}

.switch-btn.luxury:hover {
  border-color: #B8956A;
  color: #B8956A;
}

.switch-btn.luxury.active {
  background: #C9A9A6;
  color: #2C2C2C;
  border-color: #C9A9A6;
}

/* Minimal Button Style */
.switch-btn.minimal {
  font-family: 'Inter', sans-serif;
  border-color: #d4d4d8;
  color: #71717a;
  font-size: 0.75rem;
}

.switch-btn.minimal:hover {
  border-color: #18181b;
  color: #18181b;
}

.switch-btn.minimal.active {
  background: #18181b;
  color: #ffffff;
  border-color: #18181b;
}

.btn-icon {
  font-size: 1rem;
}

/* Responsive */
@media (max-width: 768px) {
  .style-switcher {
    top: 1rem;
    right: 1rem;
  }
  
  .btn-label {
    display: none;
  }
  
  .switch-btn {
    padding: 0.5rem;
  }
}
</style>
