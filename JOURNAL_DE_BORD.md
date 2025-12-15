# 📔 Journal de Bord - Catalogue Produit

## Partie 1 : Démarrage et prise en main

### ✅ Ce qui a été fait

1. **Création du projet**
   - Utilisé : `npm create vue@latest`
   - Choix : Vue 3 + Vite (plus rapide que Vue CLI)
   - Résultat : Projet créé en quelques secondes

2. **Structure du projet**
   ```
   catalogue-produit/
   ├── src/
   │   ├── assets/     # CSS et images
   │   ├── App.vue     # Composant principal
   │   └── main.ts     # Point d'entrée
   ├── index.html      # Page HTML
   └── package.json    # Dépendances
   ```

3. **Modifications effectuées**
   - ✅ Titre changé dans `index.html` : "Catalogue Produit"
   - ✅ Styles personnalisés dans `main.css` : dégradé violet, boutons stylisés
   - ✅ Composant `App.vue` simplifié : en-tête, contenu, pied de page
   - ✅ Logo Vue.js affiché dans l'en-tête

### 🔧 Choix techniques

**Pourquoi Vite ?**
- Plus rapide que Vue CLI (1-2s vs 10-15s)
- Hot reload instantané
- Configuration simple
- Recommandé officiellement

**Organisation CSS**
- Styles globaux dans `main.css` pour les éléments communs
- Styles scoped dans `App.vue` pour les styles spécifiques

### 🚧 Difficultés

1. **TypeScript activé par défaut**
   - Solution : Accepté, pas de problème
   - Avantage : Meilleure autocomplétion

2. **Router et Pinia inclus**
   - Solution : Supprimés de `main.ts` (pas nécessaires pour Partie 1)
   - Note : Peuvent être réutilisés plus tard

### 💡 Apprentissages

**Structure d'un composant Vue :**
```vue
<script setup>
  // JavaScript
</script>

<template>
  <!-- HTML -->
</template>

<style scoped>
  /* CSS */
</style>
```

**Réactivité avec ref() :**
```javascript
import { ref } from 'vue'
const appName = ref('Catalogue Produit')
// Dans le template : {{ appName }}
```

## Partie 2 : Affichage dynamique des données

### ✅ Ce qui a été fait

- [x] Création d'un tableau de produits (nom, prix, catégorie)
- [x] Affichage de la liste avec `v-for`
- [x] Boutons « Afficher détail » et « Supprimer » sur chaque produit
- [x] Formulaire « Ajouter un produit » avec `v-model`
- [x] Filtre par catégorie avec un `<select>` lié à `v-model`
- [x] Couleur du prix dynamique : rouge si prix > 100 €, vert sinon

### 🔜 Suite de la partie 2 / début partie 3

- [ ] Améliorer la mise en page des cartes produits (responsive avancé)
- [ ] Ajouter éventuellement des images de produits

