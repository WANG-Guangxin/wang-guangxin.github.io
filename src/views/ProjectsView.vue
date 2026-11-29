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
    url: 'https://github.com/WANG-Guangxin/DockerPull',
    icon: ['M21 15v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4', 'M7 10l5 5 5-5', 'M12 15V3'],
    description:
      'An issue-driven download bot. Open an issue titled `docker pull`, `curl` or `wget` and a GitHub Actions runner fetches the image or file, uploads it, and replies with a link.',
    language: 'Python',
    stars: 19,
    tags: ['GitHub Actions', 'Docker', 'CLI tooling'],
  },
  {
    name: 'Hitokoto-ESA',
    url: 'https://github.com/WANG-Guangxin/Hitokoto-ESA',
    icon: ['M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z'],
    description:
      'A hitokoto (one-line quote) API running on Alibaba Cloud ESA edge functions. Sentence data is compiled into the bundle, so replies come straight from the nearest edge node — no origin, database or sub-request needed.',
    language: 'JavaScript',
    license: 'AGPL-3.0',
    tags: ['Edge Functions', 'Serverless', 'REST API'],
  },
  {
    name: 'FakeHTTP-Windows',
    url: 'https://github.com/WANG-Guangxin/FakeHTTP-Windows',
    icon: ['M16 3h5v5', 'M4 20L21 3', 'M21 16v5h-5', 'M15 15l6 6', 'M4 4l5 5'],
    description:
      'Windows implementation of the FakeHTTP packet-obfuscation engine. A portable core parses packets and builds payloads, while a WinDivert adapter captures, rewrites, drops and reinjects traffic on Windows 10/11.',
    language: 'C++',
    license: 'GPL-3.0',
    tags: ['WinDivert', 'TCP/IP', 'Windows'],
  },
  {
    name: 'hexo-img-onerror',
    url: 'https://github.com/WANG-Guangxin/hexo-img-onerror',
    icon: ['M3 5a2 2 0 012-2h14a2 2 0 012 2v14a2 2 0 01-2 2H5a2 2 0 01-2-2z', 'M21 15l-5-5L5 21'],
    description:
      'A Hexo plugin that gives every `<img>` an `onerror` fallback, so a broken image quietly switches to a backup URL. Supports prefix rewriting and an optional path-to-URL map.',
    language: 'JavaScript',
    license: 'MIT',
    tags: ['Hexo', 'Plugin', 'npm'],
  },
]
</script>

<template>
  <div class="projects-view">
    <h1 class="page-title">Projects</h1>

    <p class="projects-intro">
      A few open-source tools I build and keep running — around containers, edge functions and
      packet-level networking. More on
      <a href="https://github.com/WANG-Guangxin" target="_blank" rel="noopener">GitHub</a>.
    </p>

    <div class="projects-grid">
      <article v-for="project in projects" :key="project.name" class="card project-card">
        <div class="project-head">
          <span class="project-icon" aria-hidden="true">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="20"
              height="20"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
              focusable="false"
            >
              <path v-for="(d, i) in project.icon" :key="i" :d="d" />
            </svg>
          </span>
          <h2 class="project-name">
            <a :href="project.url" target="_blank" rel="noopener">{{ project.name }}</a>
          </h2>
          <a
            class="project-arrow"
            :href="project.url"
            target="_blank"
            rel="noopener"
            :aria-label="'Open ' + project.name + ' on GitHub'"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M7 17L17 7"></path><path d="M8 7h9v9"></path></svg>
          </a>
        </div>

        <p class="project-desc">
          <template v-for="(part, i) in parts(project.description)" :key="i">
            <code v-if="part.code">{{ part.text }}</code>
            <template v-else>{{ part.text }}</template>
          </template>
        </p>

        <div class="project-tags">
          <span v-for="tag in project.tags" :key="tag" class="project-tag">{{ tag }}</span>
        </div>

        <div class="project-meta">
          <span class="meta-item">
            <span class="lang-dot" :style="{ background: langColors[project.language] }"></span>
            {{ project.language }}
          </span>
          <span v-if="project.license" class="meta-item">{{ project.license }}</span>
          <span v-if="project.stars" class="meta-item">
            <svg xmlns="http://www.w3.org/2000/svg" width="13" height="13" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" focusable="false"><path d="M12 2.5l2.9 5.88 6.49.94-4.7 4.58 1.11 6.46L12 17.3l-5.8 3.06 1.1-6.46-4.69-4.58 6.49-.94z"></path></svg>
            {{ project.stars }}
          </span>
        </div>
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

.project-card {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 22px;
}

.project-card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
  border-color: var(--accent);
}

.project-head {
  display: flex;
  align-items: center;
  gap: 12px;
}

.project-icon {
  flex: 0 0 auto;
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: var(--accent-soft);
  color: var(--accent);
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-name {
  font-size: 1.05rem;
  font-weight: 700;
  letter-spacing: -0.01em;
  min-width: 0;
  word-break: break-word;
}

.project-name a {
  color: var(--text);
}

.project-name a:hover {
  color: var(--accent);
}

.project-arrow {
  margin-left: auto;
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  color: var(--text-muted);
  border: 1px solid transparent;
  transition: color 0.2s ease, border-color 0.2s ease, background-color 0.2s ease;
}

.project-arrow:hover {
  color: var(--accent);
  border-color: var(--accent);
  background: var(--accent-soft);
}

.project-desc {
  color: var(--text-secondary);
  font-size: 0.9rem;
  flex: 1;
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

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.project-tag {
  font-size: 0.72rem;
  padding: 3px 10px;
  border-radius: 999px;
  background: var(--bg-hover);
  border: 1px solid var(--border);
  color: var(--text-secondary);
}

.project-meta {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 14px;
  padding-top: 12px;
  border-top: 1px solid var(--border);
  color: var(--text-muted);
  font-size: 0.78rem;
}

.meta-item {
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.lang-dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
}
</style>
