<script setup>
const langColors = {
  Python: '#3572a5',
  JavaScript: '#f1e05a',
  'C++': '#f34b7d',
}

// 描述里的 `反引号` 片段渲染成行内代码，避免使用 v-html
function parts(text) {
  return text
    .split(/(`[^`]+`)/)
    .filter(Boolean)
    .map(chunk => ({ code: chunk.startsWith('`'), text: chunk.replace(/`/g, '') }))
}

const projects = [
  {
    name: 'DockerPull',
    lang: 'Python',
    emoji: '🐳',
    accent: { light: '#2496ed', dark: '#7cc4ff' },
    description:
      'An issue-driven download bot — open an issue titled `docker pull`, `curl` or `wget` and a GitHub Actions runner fetches it, uploads it and replies with a link.',
  },
  {
    name: 'Hitokoto-ESA',
    lang: 'JavaScript',
    emoji: '💬',
    accent: { light: '#7c3aed', dark: '#b9a3ff' },
    description:
      'A hitokoto (one-line quote) API on Alibaba Cloud ESA edge functions. Sentences ship inside the bundle, so replies come from the nearest edge node with no origin or database.',
  },
  {
    name: 'FakeHTTP-Windows',
    lang: 'C++',
    emoji: '🎭',
    accent: { light: '#e11d48', dark: '#ff9db0' },
    description:
      'Windows port of the FakeHTTP packet-obfuscation engine: a portable core plus a WinDivert adapter that rewrites, drops and reinjects traffic on Windows 10/11.',
  },
  {
    name: 'hexo-img-onerror',
    lang: 'JavaScript',
    emoji: '🖼️',
    accent: { light: '#d97706', dark: '#fbbf24' },
    description:
      'A Hexo plugin that gives every `<img>` an `onerror` fallback, so a broken image quietly switches to a backup URL. Supports prefix rewriting and a path-to-URL map.',
  },
]

const repoOf = project => `WANG-Guangxin/${project.name}`
const urlOf = project => `https://github.com/${repoOf(project)}`
</script>

<template>
  <div class="projects-view">
    <h1 class="page-title">Projects</h1>

    <p class="projects-intro">
      Open-source tools I build and keep running — around containers, edge functions and
      packet-level networking. Everything lives on
      <a href="https://github.com/WANG-Guangxin" target="_blank" rel="noopener">GitHub</a>.
    </p>

    <div class="projects-grid">
      <article
        v-for="project in projects"
        :key="project.name"
        class="project-card"
        :style="{ '--p-light': project.accent.light, '--p-dark': project.accent.dark }"
      >
        <div class="project-body">
          <div class="project-head">
            <span class="project-emoji" aria-hidden="true">{{ project.emoji }}</span>
            <h2 class="project-title">
              <a :href="urlOf(project)" target="_blank" rel="noopener">
                <span class="project-name">{{ project.name }}</span>
                <svg class="project-arrow" xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M7 17L17 7"></path><path d="M8 7h9v9"></path></svg>
              </a>
            </h2>
            <span class="project-lang">
              <span class="lang-dot" :style="{ background: langColors[project.lang] }"></span>
              {{ project.lang }}
            </span>
          </div>

          <p class="project-desc">
            <template v-for="(part, i) in parts(project.description)" :key="i">
              <code v-if="part.code">{{ part.text }}</code>
              <template v-else>{{ part.text }}</template>
            </template>
          </p>
        </div>

        <footer class="project-footer">
          <span class="project-repo" :title="repoOf(project)">{{ repoOf(project) }}</span>
          <a
            class="project-link"
            :href="urlOf(project)"
            target="_blank"
            rel="noopener"
            :aria-label="'Open ' + project.name + ' on GitHub'"
            title="GitHub repository"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" focusable="false"><path d="M12 2C6.48 2 2 6.58 2 12.25c0 4.53 2.87 8.37 6.84 9.73.5.09.68-.22.68-.49 0-.24-.01-.87-.01-1.7-2.78.62-3.37-1.37-3.37-1.37-.45-1.18-1.11-1.5-1.11-1.5-.91-.63.07-.62.07-.62 1 .07 1.53 1.06 1.53 1.06.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.07 0-1.12.39-2.03 1.03-2.75-.1-.26-.45-1.3.1-2.7 0 0 .84-.28 2.75 1.05a9.36 9.36 0 015 0c1.91-1.33 2.75-1.05 2.75-1.05.55 1.4.2 2.44.1 2.7.64.72 1.03 1.63 1.03 2.75 0 3.94-2.34 4.8-4.57 5.06.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.81 0 .27.18.59.69.49A10.25 10.25 0 0022 12.25C22 6.58 17.52 2 12 2z"></path></svg>
          </a>
        </footer>
      </article>
    </div>
  </div>
</template>

<style scoped>
.projects-view {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.projects-intro {
  color: var(--text-secondary);
  max-width: 620px;
  margin-top: -8px;
}

.projects-intro a {
  font-weight: 600;
}

.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
  gap: 16px;
}

/* 每张卡自带品牌色：图标磁贴、左上角微光、悬停描边都从这里取色 */
.project-card {
  --p: light-dark(var(--p-light), var(--p-dark));
  display: flex;
  flex-direction: column;
  background:
    radial-gradient(240px at 0% 0%, color-mix(in srgb, var(--p) 9%, transparent), transparent 72%),
    var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  overflow: hidden;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.project-card:hover {
  border-color: color-mix(in srgb, var(--p) 40%, var(--border));
  box-shadow: var(--shadow-md);
}

.project-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 12px;
  padding: 20px;
}

.project-head {
  display: flex;
  align-items: center;
  gap: 12px;
}

.project-emoji {
  flex: 0 0 auto;
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
  line-height: 1;
  background: color-mix(in srgb, var(--p) 11%, transparent);
  border: 1px solid color-mix(in srgb, var(--p) 18%, transparent);
}

.project-title {
  flex: 1;
  min-width: 0;
  font-size: 1.05rem;
  font-weight: 700;
  letter-spacing: -0.01em;
  line-height: 1.3;
}

.project-title a {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  max-width: 100%;
  color: var(--text);
}

.project-name {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.project-title a:hover {
  color: var(--p);
}

.project-arrow {
  flex: 0 0 auto;
  opacity: 0.5;
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.project-card:hover .project-arrow,
.project-title a:hover .project-arrow {
  opacity: 1;
  transform: translate(2px, -2px);
}

.project-lang {
  flex: 0 0 auto;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-size: 0.72rem;
  color: var(--text-muted);
  white-space: nowrap;
}

.lang-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
}

.project-desc {
  color: var(--text-secondary);
  font-size: 0.9rem;
  line-height: 1.6;
}

.project-desc :deep(code) {
  font-family: var(--font-mono);
  font-size: 0.82em;
  padding: 1px 5px;
  border-radius: 4px;
  background: var(--bg-hover);
  color: var(--text);
  word-break: break-word;
}

.project-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  padding: 8px 10px 8px 20px;
  border-top: 1px solid var(--border);
}

.project-repo {
  min-width: 0;
  font-family: var(--font-mono);
  font-size: 0.71rem;
  color: var(--text-muted);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.project-link {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 8px;
  color: var(--text-muted);
  transition: color 0.18s ease, background-color 0.18s ease;
}

.project-link:hover {
  color: var(--p);
  background: var(--bg-hover);
}

@media (max-width: 420px) {
  .project-lang {
    display: none;
  }
}
</style>
