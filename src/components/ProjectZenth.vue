<template>
  <div class="wrapper">

    <!-- ── Navbar ─────────────────────────────────────────── -->
    <nav :class="['navbar', { scrolled: navScrolled }]">
      <div class="nav-inner">
        <div class="brand">
          <svg class="brand-icon" fill="none" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <text
              fill="currentColor"
              font-family="Arial Black, sans-serif"
              font-size="20"
              font-weight="900"
              x="2"
              y="20"
            >Z</text>
          </svg>
          <span class="brand-name">ZENITH</span>
        </div>

        <div class="nav-links">
          <a class="nav-link" href="#hero">Início</a>
          <a class="nav-link" href="#features">Benefícios</a>
          <a class="nav-link" href="#pricing">Planos</a>
          <a class="nav-cta" href="#contact">Matricule-se</a>
        </div>

        <button class="hamburger" :class="{ active: mobileMenuOpen }" @click="toggleMobileMenu">
          <span /><span /><span />
        </button>
      </div>

      <div class="mobile-menu" :class="{ open: mobileMenuOpen }">
        <a href="#hero" @click="mobileMenuOpen = false">Início</a>
        <a href="#features" @click="mobileMenuOpen = false">Benefícios</a>
        <a href="#pricing" @click="mobileMenuOpen = false">Planos</a>
        <a href="#contact" @click="mobileMenuOpen = false">Matricule-se</a>
      </div>
    </nav>

    <main>

      <!-- ── Hero ──────────────────────────────────────────── -->
      <section id="hero" class="hero">
        <!-- bg image com parallax -->
        <div class="hero-bg" :style="{ transform: `translateY(${parallaxY}px)` }">
          <img
            alt="Academia IronElite — sala de musculação com equipamentos profissionais"
            class="hero-img"
            src="https://images.unsplash.com/photo-1534438327276-14e5300c3a48?auto=format&fit=crop&w=1920&q=80"
          >
          <div class="hero-overlay" />
        </div>

        <!-- conteúdo -->
        <div class="hero-content">
          <div class="hero-badge reveal-up" style="--delay: 0s">
            <span class="badge-dot" /> Academia aberta 24 horas
          </div>

          <h1 class="hero-title reveal-up" style="--delay: 0.1s">
            Alcance o seu<br>
            <span class="accent">próximo nível</span>.
          </h1>

          <p class="hero-sub reveal-up" style="--delay: 0.2s">
            Equipamentos de elite, consultoria especializada e um ambiente projetado para resultados reais.
            Sua jornada começa aqui.
          </p>

          <div class="hero-actions reveal-up" style="--delay: 0.3s">
            <a class="hero-btn-primary" href="#pricing">Começar Agora</a>
            <a class="hero-btn-ghost" href="#features">
              Ver benefícios
              <svg
                fill="none"
                stroke="currentColor"
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                class="arrow-icon"
                viewBox="0 0 24 24"
              >
                <line x1="5" x2="19" y1="12" y2="12" />
                <polyline points="12 5 19 12 12 19" />
              </svg>
            </a>
          </div>

          <!-- stats -->
          <div class="hero-stats reveal-up" style="--delay: 0.4s">
            <div v-for="s in stats" :key="s.label" class="stat-item">
              <span class="stat-value">{{ s.value }}</span>
              <span class="stat-label">{{ s.label }}</span>
            </div>
          </div>
        </div>

        <!-- scroll indicator -->
        <div class="scroll-indicator">
          <div class="scroll-line" />
        </div>
      </section>

      <!-- ── Features ──────────────────────────────────────── -->
      <section id="features" ref="featuresSection" class="features">
        <div class="features-inner">
          <div class="section-header reveal-up" :class="{ visible: featuresVisible }">
            <p class="section-eyebrow">Por que escolher a IronElite</p>
            <h2 class="section-title">Tudo o que você precisa<br>para evoluir</h2>
          </div>

          <div class="features-grid">
            <div
              v-for="(f, i) in features"
              :key="f.title"
              class="feature-card reveal-up"
              :class="{ visible: featuresVisible }"
              :style="{ '--delay': `${0.1 + i * 0.12}s` }"
            >
              <div class="feature-icon-wrap">
                <component :is="f.icon" />
              </div>
              <h3 class="feature-title">{{ f.title }}</h3>
              <p class="feature-desc">{{ f.description }}</p>
              <div class="feature-line" />
            </div>
          </div>
        </div>
      </section>

      <!-- ── Pricing ───────────────────────────────────────── -->
      <section id="pricing" ref="pricingSection" class="pricing">
        <div class="pricing-inner">
          <div class="section-header reveal-up" :class="{ visible: pricingVisible }">
            <p class="section-eyebrow">Investimento no seu corpo</p>
            <h2 class="section-title">Planos que se encaixam<br>na sua vida</h2>
          </div>

          <div class="plans-grid">
            <div
              v-for="(plan, i) in plans"
              :key="plan.name"
              class="plan-card reveal-up"
              :class="{ 'plan-card--highlight': plan.highlighted, visible: pricingVisible }"
              :style="{ '--delay': `${0.1 + i * 0.12}s` }"
            >
              <div v-if="plan.highlighted" class="plan-badge">Mais popular</div>
              <h4 :class="['plan-name', { 'plan-name--highlight': plan.highlighted }]">{{ plan.name }}</h4>
              <div class="plan-price">
                R$ {{ plan.price }}<span class="plan-period">/mês</span>
              </div>
              <ul class="plan-features">
                <li v-for="item in plan.features" :key="item" class="plan-feature-item">
                  <CheckIcon />
                  {{ item }}
                </li>
              </ul>
              <a :class="['plan-btn', { 'plan-btn--highlight': plan.highlighted }]" href="#contact">
                Escolher plano
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- ── Contact ───────────────────────────────────────── -->
      <section id="contact" ref="contactSection" class="contact">
        <div class="contact-inner">
          <div class="reveal-up" :class="{ visible: contactVisible }">
            <p class="section-eyebrow">Dê o primeiro passo</p>
            <h2 class="section-title left">Vamos começar?</h2>
          </div>

          <form
            class="contact-form reveal-up"
            :class="{ visible: contactVisible }"
            style="--delay: 0.15s"
            @submit.prevent="handleSubmit"
          >
            <div class="field-group">
              <label class="field-label">Nome completo</label>
              <input v-model="form.nome" class="field" placeholder="Ex: João Silva" type="text">
            </div>
            <div class="field-group">
              <label class="field-label">E-mail</label>
              <input v-model="form.email" class="field" placeholder="seu@email.com" type="email">
            </div>
            <div class="field-group">
              <label class="field-label">Plano de interesse</label>
              <select v-model="form.plano" class="field">
                <option value="essencial">Plano Essencial — R$ 99/mês</option>
                <option value="premium">Plano Premium — R$ 149/mês</option>
                <option value="elite">Plano Elite — R$ 299/mês</option>
              </select>
            </div>
            <button class="submit-btn" :class="{ sent: formSent }" type="submit">
              <span v-if="!formSent">Enviar Solicitação</span>
              <span v-else class="sent-msg">
                <svg
                  fill="none"
                  stroke="currentColor"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2.5"
                  style="width:1.1rem;height:1.1rem"
                  viewBox="0 0 24 24"
                ><polyline points="20 6 9 17 4 12" /></svg>
                Solicitação enviada!
              </span>
            </button>
          </form>
        </div>
      </section>

    </main>

    <!-- ── Footer ────────────────────────────────────────────── -->
    <footer class="footer">
      <div class="footer-inner">
        <div class="brand" style="justify-content:center">
          <svg class="brand-icon" fill="none" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
            <text
              fill="currentColor"
              font-family="Arial Black, sans-serif"
              font-size="20"
              font-weight="900"
              x="2"
              y="20"
            >Z</text>
          </svg>
          <span class="brand-name">ZENITH</span>
        </div>
        <p class="footer-copy">
          &nbsp;&nbsp; &copy; Zenith Academy.
        </p>
      </div>
    </footer>

  </div>
</template>

<script setup>
  import { h, onMounted, onUnmounted, reactive, ref } from 'vue'

  /* ── Navbar scroll ───────────────────────────────────────────── */
  const navScrolled = ref(false)
  const parallaxY = ref(0)

  const mobileMenuOpen = ref(false)
  function toggleMobileMenu () {
    mobileMenuOpen.value = !mobileMenuOpen.value
  }

  /* ── Parallax + nav shade on scroll ─────────────────────────── */
  function onScroll () {
    navScrolled.value = window.scrollY > 40
    parallaxY.value = Math.round(window.scrollY * 0.35)
  }
  onMounted (() => window.addEventListener('scroll', onScroll, { passive: true }))
  onUnmounted(() => window.removeEventListener('scroll', onScroll))

  /* ── Intersection Observer (reveal-up) ──────────────────────── */
  const featuresSection = ref(null)
  const pricingSection = ref(null)
  const contactSection = ref(null)
  const featuresVisible = ref(false)
  const pricingVisible = ref(false)
  const contactVisible = ref(false)

  onMounted(() => {
    const io = new IntersectionObserver(
      entries => {
        for (const e of entries) {
          if (!e.isIntersecting) continue
          if (e.target === featuresSection.value) featuresVisible.value = true
          if (e.target === pricingSection.value) pricingVisible.value = true
          if (e.target === contactSection.value) contactVisible.value = true
        }
      },
      { threshold: 0.12 },
    )
    for (const r of [featuresSection, pricingSection, contactSection]) r.value && io.observe(r.value)
  })

  /* ── Stats ───────────────────────────────────────────────────── */
  const stats = [
    { value: '2.400+', label: 'Alunos ativos' },
    { value: '15 anos', label: 'No mercado' },
    { value: '98%', label: 'Satisfação' },
  ]

  /* ── SVG Icon components ─────────────────────────────────────── */
  const ZapIcon = {
    render: () => h('svg', { 'viewBox': '0 0 24 24', 'fill': 'none', 'stroke': 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
      h('polygon', { points: '13 2 3 14 12 14 11 22 21 10 12 10 13 2' }),
    ]),
  }
  const UsersIcon = {
    render: () => h('svg', { 'viewBox': '0 0 24 24', 'fill': 'none', 'stroke': 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
      h('path', { d: 'M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2' }),
      h('circle', { cx: '9', cy: '7', r: '4' }),
      h('path', { d: 'M23 21v-2a4 4 0 0 0-3-3.87' }),
      h('path', { d: 'M16 3.13a4 4 0 0 1 0 7.75' }),
    ]),
  }
  const ShieldIcon = {
    render: () => h('svg', { 'viewBox': '0 0 24 24', 'fill': 'none', 'stroke': 'currentColor', 'stroke-width': '2', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
      h('path', { d: 'M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z' }),
    ]),
  }
  const CheckIcon = {
    render: () => h('svg', { 'class': 'check-icon', 'viewBox': '0 0 24 24', 'fill': 'none', 'stroke': 'currentColor', 'stroke-width': '2.5', 'stroke-linecap': 'round', 'stroke-linejoin': 'round' }, [
      h('polyline', { points: '20 6 9 17 4 12' }),
    ]),
  }

  /* ── Features data ───────────────────────────────────────────── */
  const features = [
    { icon: ZapIcon, title: 'Tecnologia de Ponta', description: 'Equipamentos de última geração para isolamento muscular e cardio de alta performance.' },
    { icon: UsersIcon, title: 'Suporte Personalizado', description: 'Treinadores dedicados para criar planos de treino que se adaptam perfeitamente ao seu corpo.' },
    { icon: ShieldIcon, title: 'Ambiente Seguro', description: 'Espaço higienizado, monitorado 24/7 e com estrutura para segurança total do seu treino.' },
  ]

  /* ── Plans data ──────────────────────────────────────────────── */
  const plans = [
    { name: 'Essencial', price: 99, highlighted: false, features: ['Acesso livre à musculação', 'Vestiários completos'] },
    { name: 'Premium', price: 149, highlighted: true, features: ['Tudo do Essencial', 'Aulas coletivas liberadas', 'Consultoria nutricional'] },
    { name: 'Elite', price: 299, highlighted: false, features: ['Acesso 24/7 total', 'Personal Trainer individual', 'Avaliação biométrica mensal'] },
  ]

  /* ── Form ────────────────────────────────────────────────────── */
  const form = reactive({ nome: '', email: '', plano: 'premium' })
  const formSent = ref(false)
  function handleSubmit () {
    formSent.value = true
    setTimeout(() => {
      formSent.value = false; form.nome = ''; form.email = ''
    }, 3500)
  }
</script>

<style scoped>
/* ── Reset ───────────────────────────────────────────────────── */
*, *::before, *::after { box-sizing:border-box; margin:0; padding:0; }
a { text-decoration:none; color:inherit; }

.wrapper {
  font-family: -apple-system, 'Segoe UI', sans-serif;
  background: #09090b;
  color: #f4f4f5;
  min-height: 100vh;
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}

/* ── Reveal animation ────────────────────────────────────────── */
.reveal-up {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.65s ease, transform 0.65s ease;
  transition-delay: var(--delay, 0s);
}
.reveal-up.visible,
.hero-content .reveal-up { opacity: 1; transform: none; }

/* auto-reveal for hero (always visible) */
.hero-content .reveal-up { animation: fadeInUp 0.7s ease both; animation-delay: var(--delay, 0s); }

@keyframes fadeInUp {
  from { opacity:0; transform:translateY(24px); }
  to   { opacity:1; transform:none; }
}

/* ── Navbar ──────────────────────────────────────────────────── */
.navbar {
  position: sticky;
  top: 0;
  z-index: 50;
  border-bottom: 1px solid transparent;
  background: transparent;
  transition: background 0.4s, border-color 0.4s, backdrop-filter 0.4s;
}
.navbar.scrolled {
  background: rgba(9,9,11,0.88);
  border-bottom-color: #27272a;
  backdrop-filter: blur(14px);
}

.nav-inner {
  max-width: 1280px;
  margin: 0 auto;
  padding: 1.1rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.brand { display:flex; align-items:center; gap:0.5rem; }
.brand-icon { width:2rem; height:2rem; color:#7c3aed; }
.brand-name  { font-size:1.25rem; font-weight:700; letter-spacing:-0.05em; }

.nav-links { display:flex; align-items:center; gap:2rem; font-size:0.875rem; font-weight:500; }
.nav-link { transition:color 0.2s; }
.nav-link:hover { color:#a78bfa; }

.nav-cta {
  background: #7c3aed;
  padding: 0.5rem 1.1rem;
  border-radius: 9999px;
  transition: background 0.2s, transform 0.15s;
}
.nav-cta:hover { background:#6d28d9; transform:scale(1.04); }

/* Hamburger */
.hamburger { display:none; flex-direction:column; gap:5px; background:none; border:none; cursor:pointer; padding:4px; }
.hamburger span { display:block; width:22px; height:2px; background:#f4f4f5; border-radius:2px; transition:transform 0.3s, opacity 0.3s; }
.hamburger.active span:nth-child(1) { transform:translateY(7px) rotate(45deg); }
.hamburger.active span:nth-child(2) { opacity:0; }
.hamburger.active span:nth-child(3) { transform:translateY(-7px) rotate(-45deg); }

.mobile-menu { display:none; flex-direction:column; gap:1rem; padding:1rem 1.5rem; background:#18181b; }
.mobile-menu.open { display:flex; }
.mobile-menu a { font-size:0.95rem; transition:color 0.2s; padding:0.25rem 0; }
.mobile-menu a:hover { color:#a78bfa; }

@media (max-width:768px) { .nav-links{display:none;} .hamburger{display:flex;} }

/* ── Hero ────────────────────────────────────────────────────── */
.hero {
  position: relative;
  min-height: 100svh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.hero-bg {
  position: absolute;
  inset: -15% 0 -15%;
  will-change: transform;
}

.hero-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 30%;
}

.hero-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to bottom,
    rgba(9,9,11,0.35) 0%,
    rgba(9,9,11,0.55) 40%,
    rgba(9,9,11,0.92) 100%
  );
}

.hero-content {
  position: relative;
  z-index: 2;
  text-align: center;
  padding: 8rem 1.5rem 6rem;
  max-width: 860px;
  margin: 0 auto;
  width: 100%;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  background: rgba(124,58,237,0.18);
  border: 1px solid rgba(124,58,237,0.45);
  color: #c4b5fd;
  font-size: 0.8125rem;
  font-weight: 500;
  padding: 0.35rem 0.85rem;
  border-radius: 9999px;
  margin-bottom: 1.75rem;
  letter-spacing: 0.02em;
}
.badge-dot {
  width: 7px; height: 7px;
  border-radius: 50%;
  background: #7c3aed;
  animation: pulse 2s ease infinite;
}
@keyframes pulse {
  0%,100% { box-shadow:0 0 0 0 rgba(124,58,237,0.6); }
  50%      { box-shadow:0 0 0 6px rgba(124,58,237,0); }
}

.hero-title {
  font-size: clamp(3rem, 9vw, 5.5rem);
  font-weight: 800;
  letter-spacing: -0.04em;
  line-height: 1.05;
  margin-bottom: 1.5rem;
}
.accent { color:#7c3aed; }

.hero-sub {
  color: #a1a1aa;
  font-size: clamp(1rem, 2vw, 1.2rem);
  line-height: 1.7;
  max-width: 40rem;
  margin: 0 auto 2.25rem;
}

.hero-actions { display:flex; align-items:center; justify-content:center; gap:1rem; flex-wrap:wrap; margin-bottom:3.5rem; }

.hero-btn-primary {
  background: #7c3aed;
  color: #fff;
  padding: 0.9rem 2rem;
  border-radius: 9999px;
  font-weight: 700;
  font-size: 1rem;
  transition: background 0.2s, transform 0.15s, box-shadow 0.2s;
  box-shadow: 0 0 0 0 rgba(124,58,237,0.4);
}
.hero-btn-primary:hover {
  background: #6d28d9;
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(124,58,237,0.4);
}

.hero-btn-ghost {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  color: #d4d4d8;
  font-weight: 500;
  font-size: 1rem;
  padding: 0.9rem 1.5rem;
  border-radius: 9999px;
  border: 1px solid rgba(255,255,255,0.15);
  transition: color 0.2s, border-color 0.2s, transform 0.15s;
}
.hero-btn-ghost:hover { color:#fff; border-color:rgba(255,255,255,0.4); transform:translateY(-2px); }
.arrow-icon { width:1rem; height:1rem; transition:transform 0.2s; }
.hero-btn-ghost:hover .arrow-icon { transform:translateX(3px); }

.hero-stats {
  display: flex;
  justify-content: center;
  gap: clamp(1.5rem, 5vw, 4rem);
  padding-top: 2rem;
  border-top: 1px solid rgba(255,255,255,0.1);
}
.stat-item { display:flex; flex-direction:column; align-items:center; gap:0.25rem; }
.stat-value { font-size:clamp(1.4rem, 3vw, 1.75rem); font-weight:700; letter-spacing:-0.03em; }
.stat-label { font-size:0.8125rem; color:#71717a; }

/* scroll indicator */
.scroll-indicator {
  position: absolute;
  bottom: 2rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.4rem;
  z-index: 3;
}
.scroll-line {
  width: 1px;
  height: 48px;
  background: linear-gradient(to bottom, rgba(124,58,237,0.8), transparent);
  animation: scrollPulse 2s ease infinite;
}
@keyframes scrollPulse {
  0%,100% { opacity:1; transform:scaleY(1) translateY(0); }
  50%      { opacity:0.4; transform:scaleY(0.6) translateY(8px); }
}

/* ── Features ────────────────────────────────────────────────── */
.features { padding:7rem 1.5rem; background:rgba(24,24,27,0.5); }
.features-inner { max-width:1280px; margin:0 auto; }

.section-header { margin-bottom:3.5rem; text-align:center; }
.section-eyebrow {
  font-size:0.75rem;
  font-weight:600;
  text-transform:uppercase;
  letter-spacing:0.12em;
  color:#7c3aed;
  margin-bottom:0.75rem;
}
.section-title {
  font-size:clamp(1.75rem, 4vw, 2.75rem);
  font-weight:700;
  letter-spacing:-0.03em;
  line-height:1.15;
}
.section-title.left { text-align:left; }

.features-grid {
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(270px,1fr));
  gap:2rem;
}

.feature-card {
  position:relative;
  padding:2.25rem;
  border:1px solid #27272a;
  border-radius:1.25rem;
  background:#18181b;
  overflow:hidden;
  transition:border-color 0.3s, transform 0.3s, box-shadow 0.3s;
}
.feature-card::before {
  content:'';
  position:absolute;
  inset:0;
  background:radial-gradient(circle at 30% 0%, rgba(124,58,237,0.08), transparent 60%);
  opacity:0;
  transition:opacity 0.4s;
}
.feature-card:hover { border-color:rgba(124,58,237,0.55); transform:translateY(-4px); box-shadow:0 16px 40px rgba(0,0,0,0.35); }
.feature-card:hover::before { opacity:1; }

.feature-icon-wrap {
  width:2.75rem; height:2.75rem;
  display:flex; align-items:center; justify-content:center;
  background:rgba(124,58,237,0.15);
  border-radius:0.75rem;
  color:#7c3aed;
  margin-bottom:1.5rem;
  transition:background 0.3s;
}
.feature-card:hover .feature-icon-wrap { background:rgba(124,58,237,0.25); }
.feature-icon-wrap svg { width:1.4rem; height:1.4rem; }

.feature-title { font-size:1.125rem; font-weight:700; margin-bottom:0.75rem; }
.feature-desc  { color:#a1a1aa; line-height:1.65; font-size:0.9375rem; }
.feature-line  { margin-top:1.5rem; height:2px; width:2.5rem; background:linear-gradient(to right,#7c3aed,transparent); border-radius:9999px; }

/* ── Pricing ─────────────────────────────────────────────────── */
.pricing       { padding:7rem 1.5rem; }
.pricing-inner { max-width:1280px; margin:0 auto; }

.plans-grid {
  display:grid;
  grid-template-columns:repeat(auto-fit, minmax(270px,1fr));
  gap:2rem;
  margin-top:0;
}

.plan-card {
  position:relative;
  padding:2.25rem;
  border:1px solid #27272a;
  border-radius:1.75rem;
  background:#18181b;
  display:flex;
  flex-direction:column;
  transition:transform 0.3s, box-shadow 0.3s;
}
.plan-card:hover { transform:translateY(-4px); box-shadow:0 16px 40px rgba(0,0,0,0.35); }
.plan-card--highlight { border:2px solid #7c3aed; background:rgba(109,40,217,0.08); }
.plan-card--highlight:hover { box-shadow:0 16px 50px rgba(124,58,237,0.25); }

.plan-badge {
  position:absolute; top:-1px; right:1.5rem;
  background:#7c3aed;
  color:#fff;
  font-size:0.7rem;
  font-weight:700;
  text-transform:uppercase;
  letter-spacing:0.08em;
  padding:0.3rem 0.75rem;
  border-radius:0 0 0.65rem 0.65rem;
}

.plan-name            { color:#a1a1aa; font-size:0.875rem; margin-bottom:0.5rem; }
.plan-name--highlight { color:#a78bfa; font-weight:700; }

.plan-price  { font-size:2.5rem; font-weight:700; letter-spacing:-0.03em; margin-bottom:1.5rem; }
.plan-period { font-size:1rem; color:#71717a; }

.plan-features {
  list-style:none;
  display:flex;
  flex-direction:column;
  gap:0.85rem;
  margin-bottom:2rem;
  flex:1;
}
.plan-feature-item { display:flex; align-items:center; gap:0.6rem; font-size:0.9375rem; }
.check-icon { width:1.1rem; height:1.1rem; color:#7c3aed; flex-shrink:0; }

.plan-btn {
  display:block; text-align:center; width:100%;
  padding:0.85rem;
  border-radius:9999px;
  border:1px solid #3f3f46;
  font-weight:600; font-size:0.9375rem;
  color:#f4f4f5;
  transition:background 0.2s, transform 0.15s;
  cursor:pointer;
}
.plan-btn:hover          { background:#27272a; transform:scale(1.02); }
.plan-btn--highlight     { background:#7c3aed; border-color:#7c3aed; }
.plan-btn--highlight:hover { background:#6d28d9; }

/* ── Contact ─────────────────────────────────────────────────── */
.contact       { padding:7rem 1.5rem; background:#09090b; border-top:1px solid #27272a; }
.contact-inner { max-width:36rem; margin:0 auto; }

.contact-form  { display:flex; flex-direction:column; gap:1.25rem; margin-top:2.5rem; }

.field-group { display:flex; flex-direction:column; gap:0.4rem; }
.field-label { font-size:0.8125rem; font-weight:500; color:#a1a1aa; }

.field {
  width:100%;
  background:#18181b;
  border:1px solid #27272a;
  color:#f4f4f5;
  padding:0.9rem 1rem;
  border-radius:0.75rem;
  outline:none;
  font-size:1rem;
  font-family:inherit;
  transition:border-color 0.2s, box-shadow 0.2s;
}
.field:focus { border-color:#7c3aed; box-shadow:0 0 0 3px rgba(124,58,237,0.18); }
.field::placeholder { color:#52525b; }

.submit-btn {
  width:100%;
  background:#7c3aed;
  color:#fff;
  border:none;
  padding:1rem;
  border-radius:0.75rem;
  font-weight:700; font-size:1rem; font-family:inherit;
  cursor:pointer;
  transition:background 0.2s, transform 0.15s, box-shadow 0.2s;
  margin-top:0.25rem;
}
.submit-btn:hover { background:#6d28d9; transform:translateY(-2px); box-shadow:0 8px 24px rgba(124,58,237,0.35); }
.submit-btn.sent  { background:#16a34a; }
.sent-msg { display:flex; align-items:center; justify-content:center; gap:0.5rem; }

/* ── Footer ──────────────────────────────────────────────────── */
.footer       { padding:2.5rem 1.5rem; border-top:1px solid #27272a; }
.footer-inner { display:flex; flex-direction:column; align-items:center; gap:0.75rem; }
.footer-copy  { color:#52525b; font-size:0.8rem; text-align:center; }
.footer-link  { color:#71717a; transition:color 0.2s; }
.footer-link:hover { color:#a78bfa; }
</style>
