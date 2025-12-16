<template>
  <div class="about-view">
    <h1>À propos de Prism</h1>
    
    <section class="about-section">
      <h2> Description du projet</h2>
      <p>
        <strong>Prism</strong> est une application de gestion de catalogue de produits développée avec Vue.js 3 
        dans le cadre d'un atelier d'apprentissage. Elle permet de gérer un catalogue complet 
        de produits avec des fonctionnalités de recherche, filtrage, ajout, modification et suppression.
      </p>
    </section>

    <section class="about-section">
      <h2> Notre équipe</h2>
      <div class="team-grid">
        <div class="team-member" v-for="member in team" :key="member.id">
          <div class="member-avatar">
            <div class="avatar-placeholder">{{ member.initials }}</div>
          </div>
          <h3>{{ member.name }}</h3>
          <p class="member-role">{{ member.role }}</p>
          <p class="member-bio">{{ member.bio }}</p>
          <div class="member-contact">
            <span class="contact-item">📧 {{ member.email }}</span>
          </div>
        </div>
      </div>
    </section>

    <section class="about-section">
      <h2>✨ Fonctionnalités</h2>
      <ul class="features-list">
        <li>✅ Affichage dynamique des produits avec v-for</li>
        <li>✅ Recherche et filtrage par catégorie</li>
        <li>✅ Trois modes d'affichage : liste, grille, cartes</li>
        <li>✅ Ajout, modification et suppression de produits</li>
        <li>✅ Modal de détail produit</li>
        <li>✅ Thème clair/sombre avec persistance</li>
        <li>✅ Sauvegarde automatique dans localStorage</li>
        <li>✅ Design responsive et moderne</li>
      </ul>
    </section>

    <section class="about-section">
      <h2>🛠️ Technologies utilisées</h2>
      <div class="tech-grid">
        <div class="tech-card">
          <h3>Vue.js 3</h3>
          <p>Framework JavaScript progressif</p>
        </div>
        <div class="tech-card">
          <h3>Vue Router</h3>
          <p>Gestion de la navigation</p>
        </div>
        <div class="tech-card">
          <h3>CSS Grid & Flexbox</h3>
          <p>Layouts responsive</p>
        </div>
        <div class="tech-card">
          <h3>LocalStorage</h3>
          <p>Persistance des données</p>
        </div>
      </div>
    </section>
  </div>
</template>

<script>
export default {
  name: 'AboutView',
  data() {
    return {
      team: [
        {
          id: 1,
          name: 'Dos Santos Ataide Manuel Pedro',
          role: 'Développeur',
          bio: 'Développeur web, il a réalisé cette application de catalogue de produits afin de mettre en pratique la création d’interfaces dynamiques.',
          email: 'dossantos@prism.com',
          initials: 'AM'
        },
        {
          id: 2,
          name: 'El Gassir Hajar',
          role: 'Développeuse',
          bio: 'Développeuse web, il a réalisé cette application de catalogue de produits afin de mettre en pratique la création d’interfaces dynamiques.',
          email: 'elgassir@prism.com',
          initials: 'SD'
        },
        {
          id: 3,
          name: 'Lachgar Ilyas',
          role: 'Développeur',
          bio: 'Développeur web, il a réalisé cette application de catalogue de produits afin de mettre en pratique la création d’interfaces dynamiques.',
          email: 'lachgar@prism.com',
          initials: 'TB'
        }
      ]
    }
  }
}
</script>

<style scoped>
.about-view {
  max-width: 900px;
  margin: 0 auto;
}

.about-view h1 {
  color: var(--text);
  font-size: 2.5rem;
  margin-bottom: 30px;
  text-align: center;
}

.about-section {
  background: var(--card);
  padding: 25px;
  border-radius: 12px;
  margin-bottom: 25px;
  box-shadow: 0 2px 8px var(--shadow);
}

.about-section h2 {
  color: var(--accent);
  font-size: 1.5rem;
  margin-top: 0;
  margin-bottom: 15px;
}

.about-section p {
  line-height: 1.7;
  color: var(--text);
  margin-bottom: 15px;
}

.features-list {
  list-style: none;
  padding: 0;
}

.features-list li {
  padding: 10px 0;
  color: var(--text);
  font-size: 1.05rem;
  border-bottom: 1px solid var(--border);
}

.features-list li:last-child {
  border-bottom: none;
}

.tech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-top: 20px;
}

.tech-card {
  background: var(--bg);
  padding: 20px;
  border-radius: 8px;
  border: 2px solid var(--border);
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.tech-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px var(--shadow);
}

.tech-card h3 {
  color: var(--accent);
  margin-top: 0;
  font-size: 1.2rem;
}

.tech-card p {
  color: var(--muted);
  margin: 0;
  font-size: 0.9rem;
}

.team-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 25px;
  margin-top: 20px;
}

.team-member {
  background: var(--bg);
  padding: 30px;
  border-radius: 12px;
  border: 2px solid var(--border);
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.team-member:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px var(--shadow);
}

.member-avatar {
  margin-bottom: 20px;
}

.avatar-placeholder {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--accent), #8b5cf6);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  font-weight: 700;
  margin: 0 auto;
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

.team-member h3 {
  color: var(--text);
  margin: 0 0 8px 0;
  font-size: 1.3rem;
}

.member-role {
  color: var(--accent);
  font-weight: 600;
  font-size: 1rem;
  margin: 0 0 15px 0;
}

.member-bio {
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.6;
  margin: 0 0 15px 0;
}

.member-contact {
  padding-top: 15px;
  border-top: 1px solid var(--border);
}

.contact-item {
  color: var(--text);
  font-size: 0.9rem;
}

@media (max-width: 600px) {
  .about-view h1 {
    font-size: 2rem;
  }
  
  .tech-grid {
    grid-template-columns: 1fr;
  }
}
</style>
