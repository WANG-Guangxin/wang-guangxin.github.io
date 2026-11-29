<script setup>
import { ref, onMounted } from 'vue'

const data = ref(null)
const loading = ref(true)
const error = ref(false)

function sslColor(days) {
  if (days === null || days === undefined) return 'muted'
  if (days <= 0) return 'danger'
  if (days <= 15) return 'warning'
  if (days >= 60) return 'success'
  return 'info'
}

function sslLabel(days) {
  if (days === null || days === undefined) return 'N/A'
  return `${days} days`
}

function uptimeColor(pct) {
  if (pct === null || pct === undefined) return 'muted'
  if (pct >= 90) return 'success'
  if (pct >= 70) return 'info'
  if (pct >= 50) return 'warning'
  return 'danger'
}

function siteIcon(site) {
  return site.icon || '🌐'
}

onMounted(async () => {
  try {
    const res = await fetch('./sites-data.json')
    if (!res.ok) throw new Error('not found')
    data.value = await res.json()
  } catch (e) {
    error.value = true
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <div class="sites-view">
    <h1 class="page-title">My Sites</h1>

    <div v-if="loading" class="card loading-card">
      <div class="spinner"></div>
      <p>Checking site status...</p>
    </div>

    <div v-else-if="error" class="card error-card">
      <p>⚠️ Status data not available. Run <code>python3 uptime.py</code> to generate it.</p>
    </div>

    <template v-else>
      <div class="update-info">
        <span class="chip chip-accent badge">Last updated</span>
        <span>{{ data.updated_at_cst }} (CST)</span>
      </div>

      <div class="sites-grid">
        <a
          v-for="site in data.sites"
          :key="site.url"
          :href="site.url"
          target="_blank"
          rel="noopener"
          class="card card--interactive site-card"
        >
          <div class="card-body">
            <div class="card-head">
              <span class="icon-tile site-icon" aria-hidden="true">{{ siteIcon(site) }}</span>
              <h2 class="card-title">{{ site.name }}</h2>
              <span class="card-meta">
                <span class="status-dot" :class="site.up ? 'up' : 'down'"></span>
                {{ site.up ? 'Online' : 'Offline' }}
              </span>
            </div>

            <div class="card-tags">
              <span v-for="b in site.badges" :key="b" class="chip">{{ b }}</span>
            </div>

            <div class="site-stats">
              <div class="stat">
                <span class="stat-label">Uptime 7d</span>
                <span class="stat-value" :class="uptimeColor(site.uptime_7d)">
                  {{ site.uptime_7d !== null ? site.uptime_7d + '%' : 'N/A' }}
                </span>
              </div>
              <div class="stat">
                <span class="stat-label">Uptime 24h</span>
                <span class="stat-value" :class="uptimeColor(site.uptime_24h)">
                  {{ site.uptime_24h !== null ? site.uptime_24h + '%' : 'N/A' }}
                </span>
              </div>
              <div class="stat">
                <span class="stat-label">SSL</span>
                <span class="stat-value" :class="sslColor(site.ssl_days)">
                  {{ sslLabel(site.ssl_days) }}
                </span>
              </div>
            </div>
          </div>

          <div class="card-footer">
            <span class="card-id">{{ site.url.replace(/^https?:\/\//, '') }}</span>
            <span class="card-actions" aria-hidden="true">
              <span class="icon-btn">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" focusable="false"><path d="M7 17L17 7"></path><path d="M8 7h9v9"></path></svg>
              </span>
            </span>
          </div>
        </a>
      </div>
    </template>
  </div>
</template>

<style scoped>
.sites-view {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.update-info {
  display: flex;
  align-items: center;
  gap: 10px;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.sites-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 16px;
}

.site-card {
  color: var(--text);
}

.site-icon {
  background: var(--accent-soft);
  font-size: 20px;
  line-height: 1;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  flex-shrink: 0;
}

.status-dot.up {
  background: var(--success);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--success) 20%, transparent);
}

.status-dot.down {
  background: var(--danger);
  box-shadow: 0 0 0 3px color-mix(in srgb, var(--danger) 20%, transparent);
}

.site-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.stat-label {
  font-size: 0.68rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.03em;
}

.stat-value {
  font-size: 0.95rem;
  font-weight: 700;
}

.stat-value.success { color: var(--success-on); }
.stat-value.warning { color: var(--warning-on); }
.stat-value.danger { color: var(--danger-on); }
.stat-value.info { color: var(--accent); }
.stat-value.muted { color: var(--text-muted); }

.loading-card,
.error-card {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 32px;
  color: var(--text-secondary);
}

.spinner {
  width: 20px;
  height: 20px;
  border: 3px solid var(--border);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

code {
  font-family: var(--font-mono);
  background: var(--bg-hover);
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 0.85em;
}
</style>
