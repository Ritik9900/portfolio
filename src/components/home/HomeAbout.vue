<template>
  <section id="skills" class="section" aria-labelledby="skills-title">
    <div class="container section-grid">
      <h2 id="skills-title" class="section-label">Skills</h2>
      <dl class="skills">
        <div v-for="s in skills" :key="s.area" class="skill">
          <dt>{{ s.area }}</dt>
          <dd>{{ s.items }}</dd>
        </div>
      </dl>
    </div>
  </section>

  <section id="education" class="section" aria-labelledby="education-title">
    <div class="container section-grid">
      <h2 id="education-title" class="section-label">Education</h2>
      <div>
        <div class="edu">
          <div class="edu-text">
            <h3>{{ education.degree }}</h3>
            <p class="school">{{ education.school }}</p>
            <p class="period mono">{{ education.period }}</p>
            <p class="detail"><span class="k">{{ education.minors.length > 1 ? 'Minors' : 'Minor' }}</span> {{ education.minors.join(' · ') }}</p>
            <p class="detail"><span class="k">Coursework</span> {{ education.coursework }}</p>
            <p class="detail"><span class="k">Leadership</span> {{ education.activities }}</p>
          </div>
          <img :src="photo" alt="Ritik at the IIT Madras entrance sign" class="photo" width="1400" height="1050" loading="lazy" />
        </div>

        <div class="sub sub-row">
          <h3>Certifications <span class="count mono">{{ certifications.length }}</span></h3>
          <p class="hint">Select a badge to verify it</p>
        </div>
        <div class="cert-wall">
          <section v-for="g in certGroups" :key="g.name" class="cert-group" :aria-label="g.name">
            <h4 class="k">{{ g.name }}</h4>
            <ul class="certs">
              <li v-for="c in g.items" :key="c.name">
                <a
                  :href="c.url"
                  target="_blank"
                  rel="noopener"
                  class="cert"
                  :title="`${c.name} · ${c.issuer}`"
                  :aria-label="`${c.name}, ${c.issuer} — verify credential (opens in a new tab)`"
                >
                  <Icon name="arrow-up-right" :size="14" class="cert-go" />
                  <img :src="asset(c.badge)" alt="" width="84" height="84" loading="lazy" class="cert-badge" />
                  <span class="cert-name">{{ c.label[0] }}</span>
                  <span class="cert-level">{{ c.label[1] }}</span>
                </a>
              </li>
            </ul>
          </section>
        </div>

        <h3 class="sub">Courses &amp; programs</h3>
        <ul class="courses">
          <li v-for="c in courses" :key="c.name">
            <component
              :is="c.url ? 'a' : 'div'"
              class="course"
              v-bind="c.url ? { href: c.url, target: '_blank', rel: 'noopener', 'aria-label': `${c.name}, ${c.issuer} — view certificate (opens in a new tab)` } : {}"
            >
              <span class="course-logo" aria-hidden="true">
                <Icon v-if="c.logo" :name="c.logo" :size="18" />
                <span v-else class="mono">{{ c.initials }}</span>
              </span>
              <span class="course-text">
                <span class="course-name">{{ c.name }}</span>
                <span class="course-issuer">{{ c.issuer }}</span>
              </span>
              <Icon v-if="c.url" name="arrow-up-right" :size="16" class="course-go" />
            </component>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script setup>
import Icon from '../Icon.vue'
import { certifications, courses, education, skills } from '../../data/profile.js'

const photo = `${import.meta.env.BASE_URL}${education.photo}`
const asset = (path) => `${import.meta.env.BASE_URL}${path}`

// Groups in order of first appearance, keeping the data order inside each group.
const certGroups = Object.values(
  certifications.reduce((acc, c) => {
    ;(acc[c.group] ??= { name: c.group, items: [] }).items.push(c)
    return acc
  }, {})
)
</script>

<style scoped>
.skill {
  display: grid;
  grid-template-columns: 180px minmax(0, 1fr);
  gap: 24px;
  padding: 14px 0;
  border-bottom: 1px solid var(--border);
}

.skill:first-child {
  padding-top: 0;
}

.skill:last-child {
  border-bottom: 0;
}

dt {
  font-weight: 600;
  font-size: 0.9375rem;
}

dd {
  color: var(--text-2);
  font-size: 0.9375rem;
}

.edu {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 280px;
  gap: 32px;
  align-items: start;
}

h3 {
  font-size: 1.125rem;
}

.school {
  color: var(--text-2);
}

.period {
  font-size: 0.8125rem;
  color: var(--text-3);
  margin-top: 2px;
}

.detail {
  margin-top: 14px;
  color: var(--text-2);
  font-size: 0.9375rem;
}

.k {
  display: block;
  font-family: var(--font-mono);
  font-size: 0.6875rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: var(--text-3);
  margin-bottom: 2px;
}

.photo {
  width: 100%;
  height: auto;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  border-radius: var(--radius);
  box-shadow: 0 0 0 1px var(--border);
}

.sub {
  margin: 48px 0 12px;
  font-size: 1rem;
}

.sub-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 16px;
}

.sub-row h3 {
  font-size: 1rem;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.count {
  font-size: 0.6875rem;
  font-weight: 500;
  line-height: 1;
  padding: 3px 7px;
  border-radius: 999px;
  color: var(--text-2);
  background: var(--surface);
  box-shadow: inset 0 0 0 1px var(--border);
}

.hint {
  font-size: 0.8125rem;
  color: var(--text-3);
}

.cert-wall {
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--surface);
}

.cert-group {
  padding: 18px 20px 14px;
}

.cert-group + .cert-group {
  border-top: 1px solid var(--border);
}

.cert-group .k {
  font-weight: 500;
  margin-bottom: 10px;
}

.certs {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  gap: 8px;
}

.cert {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 100%;
  padding: 14px 8px 12px;
  border-radius: calc(var(--radius) - 2px);
  text-align: center;
  transition: background-color 0.15s ease, box-shadow 0.15s ease;
}

.cert:hover,
.cert:focus-visible {
  background: var(--bg);
  box-shadow: inset 0 0 0 1px var(--border);
}

.cert-badge {
  width: 84px;
  height: 84px;
  object-fit: contain;
  margin-bottom: 10px;
  transition: transform 0.2s ease;
}

.cert:hover .cert-badge {
  transform: translateY(-2px);
}

.cert-name {
  font-size: 0.875rem;
  font-weight: 600;
  line-height: 1.3;
}

.cert-level {
  font-size: 0.75rem;
  color: var(--text-3);
  line-height: 1.4;
}

.cert-go {
  position: absolute;
  top: 8px;
  right: 8px;
  color: var(--text-3);
  opacity: 0;
  transition: opacity 0.15s ease;
}

.cert:hover .cert-go,
.cert:focus-visible .cert-go {
  opacity: 1;
  color: var(--accent);
}

.cert:hover .cert-name {
  color: var(--accent);
}

@media (prefers-reduced-motion: reduce) {
  .cert-badge {
    transition: none;
  }

  .cert:hover .cert-badge {
    transform: none;
  }
}

.courses {
  list-style: none;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  column-gap: 32px;
}

.courses li {
  border-bottom: 1px solid var(--border);
}

.course {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 12px 0;
  font-size: 0.9375rem;
}

.course-logo {
  flex-shrink: 0;
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background: var(--surface);
  box-shadow: inset 0 0 0 1px var(--border);
  color: var(--text-2);
  font-size: 0.6875rem;
  font-weight: 600;
}

.course-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
  margin-right: auto;
}

.course-name {
  font-weight: 550;
}

.course-issuer {
  font-size: 0.8125rem;
  color: var(--text-3);
}

.course-go {
  flex-shrink: 0;
  color: var(--text-3);
}

a.course:hover .course-name,
a.course:hover .course-go {
  color: var(--accent);
}

@media (max-width: 960px) {
  .certs {
    grid-template-columns: repeat(4, minmax(0, 1fr));
  }
}

@media (max-width: 760px) {
  .courses {
    grid-template-columns: 1fr;
  }

  .certs {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }

  .cert-group {
    padding: 16px 12px 10px;
  }

  .hint {
    display: none;
  }

  .skill {
    grid-template-columns: 1fr;
    gap: 2px;
  }

  .edu {
    grid-template-columns: 1fr;
  }

  .photo {
    max-width: 420px;
  }
}

@media (max-width: 480px) {
  .certs {
    gap: 4px;
  }

  .cert {
    padding: 12px 4px 10px;
  }

  .cert-badge {
    width: 68px;
    height: 68px;
  }

  .cert-name {
    font-size: 0.8125rem;
  }
}
</style>
