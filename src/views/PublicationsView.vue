<script setup>
import { ref } from 'vue'

const publications = [
  {
    type: 'paper',
    title: 'A natural-based fusion strategy for underwater image enhancement',
    venue: 'Multimedia Tools and Applications',
    year: 2022,
    doi: '10.1007/s11042-022-12267-7',
    url: 'https://doi.org/10.1007/s11042-022-12267-7',
    authors: 'Xiaohong Yan, Guangxin Wang, Guangqi Jiang, Yafei Wang, Zetian Mi, Xianping Fu',
    abstract:
      'Underwater images generally are characterized by color cast and low contrast due to selective ' +
      'absorption and light scattering in water medium. Such degraded images reveal some limitations ' +
      'when used for further analysis. To overcome underwater image degradation, various enhancement ' +
      'techniques are developed. Especially, the fusion-based methods have made remarkable success in ' +
      'this filed. However, there are still some defects in the fusion of input images and weight maps, ' +
      'which cause their results to be unnatural. In this paper, we propose a novel and effective ' +
      'natural-based fusion method for underwater image enhancement that applies several image ' +
      'processing algorithms. First, we design an adaptive underwater image white balance method ' +
      'motivated by our statistical prior to mitigate the impact of color deviation of underwater ' +
      'scenes. We then derive two inputs that represent local detail-improved and global ' +
      'contrast-enhanced versions of the color corrected image. Instead of explicitly estimating weight ' +
      'map, like most existing algorithms, we propose a naturalness-preserving weight map estimation ' +
      '(NP-WME) method, which models the weight map estimation as an optimization problem. Particle ' +
      'swarm optimization (PSO) is used to solve it. Benefiting a proper weighting, the proposed method ' +
      'can achieve a trade-off between detail enhancement and contrast improvement, resulting a natural ' +
      'appearance of the fused image. Through this synthesis, we merge the advantages of different ' +
      'algorithms to obtain the output image. Experimental results show that the proposed method ' +
      'outperforms the several related methods based on quantitative and qualitative evaluations.',
    bibtex: `@Article{Yan2022,
  author  = {Yan, Xiaohong and Wang, Guangxin and Jiang, Guangqi and Wang, Yafei and Mi, Zetian and Fu, Xianping},
  title   = {A natural-based fusion strategy for underwater image enhancement},
  journal = {Multimedia Tools and Applications},
  year    = {2022},
  month   = {Sep},
  day     = {01},
  volume  = {81},
  number  = {21},
  pages   = {30051-30068},
  issn    = {1573-7721},
  doi     = {10.1007/s11042-022-12267-7},
  url     = {https://doi.org/10.1007/s11042-022-12267-7}
}`,
  },
  {
    type: 'paper',
    title: 'A novel biologically-inspired method for underwater image enhancement',
    venue: 'Signal Processing: Image Communication',
    year: 2022,
    doi: '10.1016/j.image.2022.116670',
    url: 'https://doi.org/10.1016/j.image.2022.116670',
    authors: 'Xiaohong Yan, Guangxin Wang, Guangyuan Wang, Yafei Wang, Xianping Fu',
    abstract:
      'Underwater images are usually characterized by color distortion, blurry, and severe noise, ' +
      'because light is severely scattered and absorbed when traveling in the water. In this paper, we ' +
      'propose a novel method motivated by the astonishing capability of the biological vision to ' +
      'address the low visibility of the real-world underwater images. Firstly, we simply imitate the ' +
      'color constancy mechanism in photoreceptors and horizontal cells (HCs) to correct the color ' +
      'distortion. In particular, HCs modulation provides a global color correction with gain control, ' +
      'in which light wavelength-dependent absorption is taken into account. Then, to solve the ' +
      'problems of blurry and noise, we introduce a straightforward and effective two-pathway dehazing ' +
      'method. The core idea is to decompose the color corrected image into structure-pathway and ' +
      'texture-pathway, corresponding to the Magnocellular (M-) and Parvocellular (P-) pathway in the ' +
      'early visual system. In the structure-pathway, we design an innovative biological normalization ' +
      'model to adjust the dynamic range of luminance by integrating the bright and dark regions. By ' +
      'using this approach, the proposed method leads to significant improvement in the contrast ' +
      'degradation of underwater images. Additionally, the detail preservation and noise suppression ' +
      'are implemented on the textural information. Finally, we merge the outputs of structure and ' +
      'texture pathways to reconstruct the enhanced underwater image. Both qualitative and quantitative ' +
      'evaluations show that the proposed biologically-inspired method achieves better visual quality, ' +
      'when compared with several related methods.',
    bibtex: `@article{YAN2022116670,
  title   = {A novel biologically-inspired method for underwater image enhancement},
  journal = {Signal Processing: Image Communication},
  volume  = {104},
  pages   = {116670},
  year    = {2022},
  issn    = {0923-5965},
  doi     = {10.1016/j.image.2022.116670},
  url     = {https://www.sciencedirect.com/science/article/pii/S0923596522000248},
  author  = {Xiaohong Yan and Guangxin Wang and Guangyuan Wang and Yafei Wang and Xianping Fu}
}`,
  },
  {
    type: 'patent',
    title: 'Underwater Image Enhancement Method Based on Contrast Perception Loss',
    venue: 'Chinese Patent CN116402721A',
    year: 2023,
    url: 'https://kns.cnki.net/kcms2/article/abstract?v=eoCTaIZmBONhPM4L1JEn4QMh6JvGVb7InF89IykMmLzvZSBK86mVG-GuL-2eoF4yN3gCttr-UptZ7eV4JoWiIS83MjEaXwbtypAOisB_vI-pjxwpfSHVf-4uegffKNx3j9j_yibN9RA=&uniplatform=NZKPT&language=CHS',
    authors: '付先平, 曹楠, 汪广鑫, 闫小红, 王亚飞',
    abstract:
      '本发明公开了一种基于对比感知损失的水下图像增强方法，包括以下步骤：建立图像训练集与测试集；从训练集中获取待优化水下目标图像和参考图像；构建用于对待优化目标图像进行图像增强的端到端的水下图像增强网络；基于损失函数，对端到端的水下图像增强网络进行训练，得到训练好的端到端的水下图像增强网络；将测试集中图片输入到训练好的端到端的水下图像增强网络中，测试训练结果，实现水下图像的增强，本发明可以有效提高水下图像的可视性，使其具有更丰富的细节信息和更自然的色彩表现。',
    bibtex: `@manual{CN116402721A,
  author  = {付先平 and 曹楠 and 汪广鑫 and 闫小红 and 王亚飞},
  title   = {基于对比感知损失的水下图像增强方法},
  edition = {CN116402721A},
  year    = {2023},
  pages   = {18},
  address = {116026 辽宁省大连市高新园区凌海路1号}
}`,
  },
]

const papers = publications.filter(p => p.type === 'paper')
const patents = publications.filter(p => p.type === 'patent')

const openBib = ref({})
const copied = ref({})
const openAbstract = ref({})

function toggleBib(key) {
  openBib.value[key] = !openBib.value[key]
}

function toggleAbstract(key) {
  openAbstract.value[key] = !openAbstract.value[key]
}

async function copyBib(text, key) {
  try {
    await navigator.clipboard.writeText(text)
    copied.value[key] = true
    setTimeout(() => {
      copied.value[key] = false
    }, 1500)
  } catch (e) {
    // 非安全上下文（如 file://）中剪贴板不可用，静默忽略
  }
}
</script>

<template>
  <div class="publications-view">
    <h1 class="page-title">Publications</h1>

    <section class="pub-section">
      <h2 class="section-title">Papers</h2>
      <div class="pub-list">
        <article v-for="(pub, i) in papers" :key="pub.title" class="card pub-card">
          <div class="card-body">
            <div class="card-head">
              <span class="icon-tile pub-icon" aria-hidden="true">📄</span>
              <h3 class="card-title">
                <a :href="pub.url" target="_blank" rel="noopener">{{ pub.title }}</a>
              </h3>
              <span class="card-meta">
                {{ pub.year }}
                <svg class="card-arrow" xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M7 17L17 7"></path><path d="M8 7h9v9"></path></svg>
              </span>
            </div>
            <p class="pub-authors">{{ pub.authors }}</p>
            <p class="pub-venue">{{ pub.venue }}</p>
            <p class="pub-abstract" :class="{ 'is-open': openAbstract['paper' + i] }">{{ pub.abstract }}</p>
            <button class="abstract-toggle" @click="toggleAbstract('paper' + i)">
              {{ openAbstract['paper' + i] ? 'Show less' : 'Read abstract' }}
            </button>
            <pre v-if="openBib['paper' + i]" class="bibtex"><code>{{ pub.bibtex }}</code></pre>
          </div>

          <div class="card-footer">
            <span class="chip chip-accent badge">Paper</span>
            <div class="card-actions">
              <a class="btn btn-sm btn-primary" :href="pub.url" target="_blank" rel="noopener">DOI</a>
              <button class="btn btn-sm btn-outline" @click="toggleBib('paper' + i)">
                {{ openBib['paper' + i] ? 'Hide BibTeX' : 'BibTeX' }}
              </button>
              <button class="btn btn-sm btn-outline" @click="copyBib(pub.bibtex, 'paper' + i)">
                {{ copied['paper' + i] ? 'Copied!' : 'Copy' }}
              </button>
            </div>
          </div>
        </article>
      </div>
    </section>

    <section class="pub-section">
      <h2 class="section-title">Patents</h2>
      <div class="pub-list">
        <article v-for="(pub, i) in patents" :key="pub.title" class="card pub-card">
          <div class="card-body">
            <div class="card-head">
              <span class="icon-tile pub-icon pub-icon-patent" aria-hidden="true">📜</span>
              <h3 class="card-title">
                <a :href="pub.url" target="_blank" rel="noopener">{{ pub.title }}</a>
              </h3>
              <span class="card-meta">
                {{ pub.year }}
                <svg class="card-arrow" xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" focusable="false"><path d="M7 17L17 7"></path><path d="M8 7h9v9"></path></svg>
              </span>
            </div>
            <p class="pub-authors">{{ pub.authors }}</p>
            <p class="pub-venue">{{ pub.venue }}</p>
            <p class="pub-abstract" :class="{ 'is-open': openAbstract['patent' + i] }">{{ pub.abstract }}</p>
            <button class="abstract-toggle" @click="toggleAbstract('patent' + i)">
              {{ openAbstract['patent' + i] ? 'Show less' : 'Read abstract' }}
            </button>
            <pre v-if="openBib['patent' + i]" class="bibtex"><code>{{ pub.bibtex }}</code></pre>
          </div>

          <div class="card-footer">
            <span class="chip chip-accent badge badge-warning">Patent</span>
            <div class="card-actions">
              <a class="btn btn-sm btn-primary" :href="pub.url" target="_blank" rel="noopener">Link</a>
              <button class="btn btn-sm btn-outline" @click="toggleBib('patent' + i)">
                {{ openBib['patent' + i] ? 'Hide BibTeX' : 'BibTeX' }}
              </button>
              <button class="btn btn-sm btn-outline" @click="copyBib(pub.bibtex, 'patent' + i)">
                {{ copied['patent' + i] ? 'Copied!' : 'Copy' }}
              </button>
            </div>
          </div>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.publications-view {
  display: flex;
  flex-direction: column;
  gap: 32px;
}

.pub-list {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.pub-card .card-title a {
  display: inline;
}

.pub-card .card-arrow {
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.pub-card:hover .card-arrow {
  opacity: 1;
  transform: translate(2px, -2px);
}

.pub-icon {
  background: var(--accent-soft);
  font-size: 20px;
  line-height: 1;
}

.pub-icon-patent {
  background: color-mix(in srgb, var(--warning) 12%, transparent);
}

.pub-authors {
  color: var(--text-secondary);
  font-size: 0.85rem;
}

.pub-venue {
  color: var(--text-muted);
  font-size: 0.8rem;
  font-style: italic;
}

.pub-abstract {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  color: var(--text-secondary);
  font-size: 0.85rem;
  line-height: 1.65;
}

.pub-abstract.is-open {
  display: block;
  overflow: visible;
}

.abstract-toggle {
  align-self: flex-start;
  padding: 0;
  border: 0;
  background: none;
  font-family: inherit;
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent);
  cursor: pointer;
}

.abstract-toggle:hover {
  color: var(--accent-hover);
  text-decoration: underline;
}

.pub-card .card-footer {
  flex-wrap: wrap;
}

.pub-card .card-actions {
  flex-wrap: wrap;
  justify-content: flex-end;
}

.bibtex {
  padding: 12px 14px;
  background: var(--bg-hover);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  line-height: 1.5;
  overflow-x: auto;
  color: var(--text-secondary);
  white-space: pre-wrap;
  word-break: break-word;
}
</style>
