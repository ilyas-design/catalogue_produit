<template>
  <div id="app" :class="{ 'dark-theme': isDarkTheme }">
    <header class="site-header">
      <div class="container header-inner">
        <div class="logo-section">
          <img 
            v-if="logoExists" 
            :src="logoPath" 
            alt="Prism Logo" 
            class="logo-img" 
            @error="logoExists = false"
          />
        </div>
        <nav class="main-nav">
          <router-link to="/">Catalogue</router-link>
          <router-link to="/about">À propos</router-link>
          <button class="theme-toggle" @click="toggleTheme" :aria-label="isDarkTheme ? 'Passer au thème clair' : 'Passer au thème sombre'">
            <img 
              v-if="isDarkTheme" 
              :src="sunIcon" 
              alt="Thème clair" 
              class="theme-icon"
            />
            <img 
              v-else 
              :src="moonIcon" 
              alt="Thème sombre" 
              class="theme-icon"
            />
          </button>
        </nav>
      </div>
    </header>

    <main class="container">
      <router-view />
    </main>

    <footer class="site-footer">
      <div class="container">© 2025 Prism — Tous droits réservés</div>
    </footer>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      isDarkTheme: false,
      logoExists: true,
      logoPath: require('./assets/icon_prism.png'),
      sunIcon: require('./assets/sun.png'),
      moonIcon: require('./assets/moon.png')
    }
  },
  mounted() {
    // Charger le thème sauvegardé
    const savedTheme = localStorage.getItem('theme')
    if (savedTheme === 'dark') {
      this.isDarkTheme = true
    }
  },
  watch: {
    isDarkTheme(newVal) {
      localStorage.setItem('theme', newVal ? 'dark' : 'light')
    }
  },
  methods: {
    toggleTheme() {
      this.isDarkTheme = !this.isDarkTheme
    }
  }
}
</script>

<style>
:root {
  --bg: #f7fafc;
  --card: #ffffff;
  --text: #2c3e50;
  --muted: #6b7280;
  --accent: #6366f1;
  --border: #e5e7eb;
  --shadow: rgba(15, 23, 42, 0.06);
}

#app.dark-theme {
  --bg: #1a1a1a;
  --card: #2d2d2d;
  --text: #e5e5e5;
  --muted: #a0a0a0;
  --accent: #6366f1;
  --border: #404040;
  --shadow: rgba(0, 0, 0, 0.3);
}

/* Icônes blanches en mode sombre (sauf le soleil) */
#app.dark-theme .action-icon {
  filter: brightness(0) invert(1);
}

/* Lune blanche */
#app.dark-theme .theme-icon[alt*="Thème sombre"],
#app.dark-theme .theme-icon[alt*="sombre"] {
  filter: brightness(0) invert(1);
}

/* Soleil reste tel quel (pas de filtre) - pas de règle CSS nécessaire */

#app.dark-theme .close-icon,
#app.dark-theme .tag-icon {
  filter: brightness(0) invert(1);
}

#app.dark-theme .view-btn svg {
  filter: brightness(0) invert(1);
}

#app.dark-theme .view-btn.active svg {
  filter: brightness(0) invert(1);
}

* {
  box-sizing: border-box;
}

body, html {
  height: 100%;
  margin: 0;
  transition: background-color 0.3s ease, color 0.3s ease;
}

#app {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: var(--text);
  background: var(--bg);
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

.site-header {
  background: var(--card);
  box-shadow: 0 2px 8px var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
  transition: background-color 0.3s ease;
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 0;
}

.logo-section {
  display: flex;
  align-items: center;
  gap: 12px;
  height: 100%;
}

.logo-img {
  height: 65px;
  width: auto;
  max-width: 150px;
  display: block;
  object-fit: contain;
  margin-top: 80;
}


.main-nav {
  display: flex;
  align-items: center;
  gap: 18px;
}

.main-nav a {
  color: var(--text);
  text-decoration: none;
  font-weight: 600;
  padding: 8px 12px;
  border-radius: 6px;
  transition: all 0.2s ease;
}

.main-nav a:hover {
  background: var(--bg);
}

.main-nav a.router-link-exact-active {
  color: var(--accent);
  background: var(--bg);
}

.theme-toggle {
  background: var(--bg);
  border: 2px solid var(--border);
  border-radius: 8px;
  padding: 8px 12px;
  font-size: 1.2rem;
  cursor: pointer;
  transition: all 0.2s ease;
}

.theme-toggle:hover {
  transform: scale(1.1);
  background: var(--accent);
  border-color: var(--accent);
}

.theme-icon {
  width: 28px;
  height: 28px;
  object-fit: contain;
  transition: filter 0.2s ease;
}

main.container {
  padding: 36px 20px 60px;
  flex: 1;
}

.site-footer {
  padding: 18px 0;
  text-align: center;
  color: var(--muted);
  font-size: 0.9rem;
  background: var(--card);
  border-top: 1px solid var(--border);
  transition: background-color 0.3s ease;
}

@media (max-width: 600px) {
  .header-inner {
    flex-direction: column;
    gap: 12px;
    padding: 15px 0;
  }
  
  .main-nav {
    width: 100%;
    justify-content: center;
  }
  
  .logo-img {
    height: 40px;
  }
}
</style>
