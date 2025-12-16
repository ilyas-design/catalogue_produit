<template>
  <section class="hero">
    <div class="container hero-inner">
      <h2>Bienvenue sur Mon Projet</h2>
      <p class="lead">Une page d'accueil simple, propre et responsive faite avec Vue.js.</p>
      <router-link class="btn-primary" to="/about">En savoir plus</router-link>
    </div>
  </section>

  <section class="features container">
    <div class="feature-card">
      <h3>Rapide</h3>
      <p>Léger et optimisé pour la performance.</p>
    </div>
    <div class="feature-card">
      <h3>Responsive</h3>
      <p>S'adapte automatiquement à toutes les tailles d'écran.</p>
    </div>
    <div class="feature-card">
      <h3>Extensible</h3>
      <p>Architecture claire et facile à maintenir.</p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HomeView'
}
</script>

<style scoped>
.hero{background:linear-gradient(180deg, rgba(66,185,131,0.08), transparent);padding:48px 0;border-radius:6px;margin-bottom:28px}
.hero-inner{text-align:center;padding:32px}
.hero h2{margin:0;font-size:1.8rem;color:var(--text)}
.lead{margin:12px 0 20px;color:#4b5563}
.btn-primary{display:inline-block;background:var(--accent);color:#fff;padding:10px 16px;border-radius:6px;text-decoration:none;font-weight:600}
.features{display:flex;gap:16px;align-items:stretch}
.feature-card{flex:1;background:var(--card);padding:20px;border-radius:8px;box-shadow:0 1px 3px rgba(15,23,42,0.04);text-align:center}
.feature-card h3{margin-top:0}

@media (max-width:800px){
  .features{flex-direction:column}
}
</style>
