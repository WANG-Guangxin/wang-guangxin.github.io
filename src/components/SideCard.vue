<script setup>
import { ref } from 'vue'

const socialLinks = [
  { icon: 'blog', url: 'https://wgxls.site', label: 'Blog' },
  { icon: 'github', url: 'https://github.com/WANG-Guangxin', label: 'GitHub' },
  { icon: 'mail', url: 'mailto:wgxls@foxmail.com', label: 'Email' },
]

const icons = {
  blog: 'M15 3H6a2 2 0 00-2 2v14a2 2 0 002 2h12a2 2 0 002-2V8l-5-5zM15 3v5h5M9 13h6M9 16h5',
  github: 'M12 2C6.48 2 2 6.58 2 12.25c0 4.53 2.87 8.37 6.84 9.73.5.09.68-.22.68-.49 0-.24-.01-.87-.01-1.7-2.78.62-3.37-1.37-3.37-1.37-.45-1.18-1.11-1.5-1.11-1.5-.91-.63.07-.62.07-.62 1 .07 1.53 1.06 1.53 1.06.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.07 0-1.12.39-2.03 1.03-2.75-.1-.26-.45-1.3.1-2.7 0 0 .84-.28 2.75 1.05a9.36 9.36 0 015 0c1.91-1.33 2.75-1.05 2.75-1.05.55 1.4.2 2.44.1 2.7.64.72 1.03 1.63 1.03 2.75 0 3.94-2.34 4.8-4.57 5.06.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.81 0 .27.18.59.69.49A10.25 10.25 0 0022 12.25C22 6.58 17.52 2 12 2z',
  mail: 'M3 7l9 6 9-6M19 19H5a2 2 0 01-2-2V7a2 2 0 012-2h14a2 2 0 012 2v10a2 2 0 01-2 2z',
}

// 描边图标用线性渲染，品牌标记（GitHub）保持实心
const strokeIcons = new Set(['blog', 'mail'])
</script>

<template>
  <aside class="side-card">
    <div class="card profile-card">
      <div class="card-body profile-body">
        <img class="avatar" src="/img/avatar_rmbg.png" alt="Guangxin Wang avatar" />
        <p class="profile-name">Guangxin Wang</p>
        <p class="profile-bio">Embedded System Engineer</p>
      </div>
      <div class="card-footer profile-footer">
        <a
          v-for="link in socialLinks"
          :key="link.label"
          :href="link.url"
          :title="link.label"
          :aria-label="link.label"
          target="_blank"
          rel="noopener"
          class="icon-btn"
        >
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="18"
            height="18"
            viewBox="0 0 24 24"
            :fill="strokeIcons.has(link.icon) ? 'none' : 'currentColor'"
            :stroke="strokeIcons.has(link.icon) ? 'currentColor' : undefined"
            stroke-width="1.8"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
            focusable="false"
          >
            <path :d="icons[link.icon]" />
          </svg>
        </a>
      </div>
    </div>
  </aside>
</template>

<style scoped>
.side-card {
  position: sticky;
  top: 92px;
  align-self: start;
}

.profile-body {
  align-items: center;
  gap: 6px;
  padding: 24px 20px;
  text-align: center;
}

.avatar {
  width: 104px;
  height: 104px;
  margin-bottom: 8px;
  border-radius: 50%;
  border: 3px solid var(--accent-soft);
  box-shadow: var(--shadow-md);
  object-fit: cover;
  display: block;
}

.profile-name {
  font-size: 1.15rem;
  font-weight: 700;
  letter-spacing: -0.02em;
}

.profile-bio {
  color: var(--text-secondary);
  font-size: 0.85rem;
}

.profile-footer {
  justify-content: center;
  gap: 8px;
  padding: 10px;
}

@media (max-width: 768px) {
  .side-card {
    position: static;
  }
}
</style>
