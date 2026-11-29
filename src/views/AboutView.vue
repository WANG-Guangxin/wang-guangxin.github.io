<script setup>
const education = [
  {
    school: 'Northeast Petroleum University',
    period: 'September 2015 ~ June 2019',
    degree: 'Electronic Information Science and Technology',
    majors: ['Data Structures', 'Computer Networks', 'Operating Systems', 'Digital Image Processing'],
  },
  {
    school: 'Dalian Maritime University',
    period: 'September 2020 ~ June 2023',
    degree: 'Computer Science and Technology',
    majors: ['Underwater image enhancement', 'Deep learning'],
  },
]

const work = [
  {
    company: 'Hikvision',
    period: 'June 2022 ~ September 2022',
    position: 'Video Surveillance Software Client Development Engineer',
    language: 'CPP, Qt',
    description: 'Responsible for video surveillance client customization project. The customization requirements involve modules such as monitoring point resource tree, key personnel identification event linkage, video playback calendar, real-time preview window, etc.',
  },
  {
    company: 'Neusoft',
    period: 'June 2023 ~ Now',
    position: 'Mobile Wireless Module Development Engineer',
    language: 'CPP, C',
    description: 'Responsible for Android cell phone wireless module driver development and maintenance.',
    current: true,
  },
]
</script>

<template>
  <div class="about-view">
    <h1 class="page-title">About Me</h1>

    <section class="about-section">
      <h2 class="section-title">Education</h2>
      <div class="timeline">
        <div v-for="item in education" :key="item.school" class="timeline-item">
          <div class="timeline-marker"></div>
          <div class="card">
            <div class="card-body">
              <div class="card-head">
                <span class="icon-tile timeline-icon" aria-hidden="true">🎓</span>
                <h3 class="card-title">{{ item.school }}</h3>
                <span class="card-meta">{{ item.period }}</span>
              </div>
              <p class="timeline-role">{{ item.degree }}</p>
              <div class="card-tags">
                <span v-for="m in item.majors" :key="m" class="chip chip-accent">{{ m }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="about-section">
      <h2 class="section-title">Work Experience</h2>
      <div class="timeline">
        <div v-for="item in work" :key="item.company" class="timeline-item">
          <div class="timeline-marker" :class="{ current: item.current }"></div>
          <div class="card">
            <div class="card-body">
              <div class="card-head">
                <span class="icon-tile timeline-icon" aria-hidden="true">💼</span>
                <h3 class="card-title">
                  {{ item.company }}
                  <span v-if="item.current" class="chip chip-success badge">Current</span>
                </h3>
                <span class="card-meta">{{ item.period }}</span>
              </div>
              <p class="timeline-role">{{ item.position }}</p>
              <p class="timeline-lang">Language: {{ item.language }}</p>
              <p class="card-text">{{ item.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.about-view {
  display: flex;
  flex-direction: column;
  gap: 40px;
}

.timeline {
  position: relative;
  padding-left: 24px;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 6px;
  top: 4px;
  bottom: 4px;
  width: 2px;
  background: var(--border);
}

.timeline-item {
  position: relative;
  margin-bottom: 20px;
}

.timeline-marker {
  position: absolute;
  left: -24px;
  top: 20px;
  width: 14px;
  height: 14px;
  border-radius: 50%;
  background: var(--accent);
  border: 3px solid var(--bg-card);
  box-shadow: 0 0 0 2px var(--accent);
}

.timeline-marker.current {
  background: var(--success);
  box-shadow: 0 0 0 2px var(--success);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { box-shadow: 0 0 0 2px var(--success); }
  50% { box-shadow: 0 0 0 6px color-mix(in srgb, var(--success) 20%, transparent); }
}


.card-title .chip {
  vertical-align: middle;
  margin-left: 6px;
}

.timeline-icon {
  background: var(--accent-soft);
  font-size: 20px;
  line-height: 1;
}

.timeline-role {
  color: var(--text-secondary);
  font-size: 0.9rem;
  font-weight: 600;
}

.timeline-lang {
  color: var(--text-muted);
  font-size: 0.8rem;
}

</style>
