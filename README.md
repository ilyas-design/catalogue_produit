# 📦 Prism - Application de Gestion de Catalogue Produits

## 📋 Table des matières

1. [Vue d'ensemble](#vue-densemble)
2. [Fonctionnalités détaillées](#fonctionnalités-détaillées)
3. [Documentation technique](#documentation-technique)
4. [Journal d'expériences](#journal-dexpériences)
5. [Bilan des compétences acquises](#bilan-des-compétences-acquises)
6. [Fiche technique - Méthodes responsive](#fiche-technique---méthodes-responsive)
7. [Installation et utilisation](#installation-et-utilisation)
8. [Structure du projet](#structure-du-projet)

---

## 🎯 Vue d'ensemble

**Prism** est une application web de gestion de catalogue de produits développée avec Vue.js 3. Elle permet de gérer un catalogue complet de produits avec des fonctionnalités avancées de recherche, filtrage, ajout, modification et suppression.

### Technologies principales
- **Vue.js 3** (Composition API)
- **Vue Router** (Navigation)
- **Vuex** (Préparé pour la gestion d'état)
- **CSS3** (Variables CSS, Flexbox, Grid)
- **LocalStorage** (Persistance des données)

---

## ✨ Fonctionnalités détaillées

### 1. Affichage dynamique des produits

#### 1.1 Liste des produits avec `v-for`
- **Implémentation** : Utilisation de `v-for` pour itérer sur le tableau `products`
- **Composant** : `ProductCard.vue` réutilisable
- **Rendu** : Affichage dynamique basé sur les données du composant parent

```vue
<ProductCard
  v-for="product in filteredProducts"
  :key="product.id"
  :product="product"
  @show-detail="showProductDetail"
  @delete="deleteProduct"
  @edit="editProduct"
/>
```

#### 1.2 Trois modes d'affichage
- **Vue Liste** : Affichage vertical en une colonne
- **Vue Grille** : Grille responsive avec colonnes adaptatives
- **Vue Cartes** : Cartes avec images en vedette

**Implémentation** :
```css
.view-list {
  grid-template-columns: 1fr;
}

.view-grid {
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
}

.view-card {
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
}
```

### 2. Recherche et filtrage

#### 2.1 Recherche textuelle
- **Champ** : Input de recherche en temps réel
- **Portée** : Recherche dans le nom, la description et la catégorie
- **Sensibilité** : Insensible à la casse

```javascript
if (this.searchQuery) {
  const query = this.searchQuery.toLowerCase()
  filtered = filtered.filter(p => 
    p.name.toLowerCase().includes(query) ||
    p.description?.toLowerCase().includes(query) ||
    p.category.toLowerCase().includes(query)
  )
}
```

#### 2.2 Filtrage par catégorie
- **Sélecteur** : Dropdown dynamique généré depuis les catégories existantes
- **Option** : "Toutes les catégories" pour réinitialiser le filtre
- **Computed** : Liste des catégories unique extraite automatiquement

```javascript
categories() {
  return [...new Set(this.products.map(p => p.category))]
}
```

### 3. Gestion des produits (CRUD)

#### 3.1 Ajout de produit
- **Formulaire** : Modal avec validation
- **Champs** : Nom, catégorie, prix, stock, description, image (URL), promotion
- **Validation** : Vérification côté client avant soumission
- **ID** : Génération automatique incrémentale

#### 3.2 Modification de produit
- **Édition** : Formulaire pré-rempli avec les données existantes
- **Mise à jour** : Modification en place dans le tableau
- **Persistance** : Sauvegarde automatique dans localStorage

#### 3.3 Suppression de produit
- **Confirmation** : Dialog de confirmation avant suppression
- **Action** : Filtrage du tableau pour retirer le produit

```javascript
deleteProduct(productId) {
  if (confirm('Êtes-vous sûr de vouloir supprimer ce produit ?')) {
    this.products = this.products.filter(p => p.id !== productId)
  }
}
```

### 4. Modal de détail produit

- **Affichage** : Modal centré avec overlay
- **Contenu** : Image, nom, catégorie, prix, stock, description, badge promotion
- **Fermeture** : Clic sur overlay ou bouton fermer
- **Animations** : Fade in et slide up

### 5. Thème clair/sombre

#### 5.1 Toggle de thème
- **Bouton** : Icône soleil/lune dans le header
- **Persistance** : Sauvegarde dans localStorage
- **Chargement** : Restauration au chargement de la page

#### 5.2 Variables CSS
- **Implémentation** : Variables CSS (`:root` et `.dark-theme`)
- **Propriétés** : Couleurs de fond, texte, bordures, ombres
- **Transition** : Animation fluide entre les thèmes

```css
:root {
  --bg: #f7fafc;
  --card: #ffffff;
  --text: #2c3e50;
  --accent: #6366f1;
}

#app.dark-theme {
  --bg: #1a1a1a;
  --card: #2d2d2d;
  --text: #e5e5e5;
}
```

### 6. Styling dynamique

#### 6.1 Coloration par prix
- **Prix > 100€** : Rouge (`#ef4444`)
- **Prix ≤ 100€** : Vert (`#10b981`)
- **Classe dynamique** : `:class` avec méthode computed

```javascript
getPriceClass(price) {
  return price > 100 ? 'price-high' : 'price-low'
}
```

#### 6.2 États visuels
- **Sélectionné** : Bordure accent et ombre
- **Rupture de stock** : Opacité réduite, bordure rouge
- **Promotion** : Bordure orange, badge "PROMO"

```vue
:class="['product-card', { 
  'selected': isSelected,
  'out-of-stock': product.stock === 0,
  'promo': product.promo
}]"
```

### 7. Gestion des images

- **Affichage** : Images depuis URLs (Unsplash)
- **Fallback** : Image par défaut en cas d'erreur
- **Gestion d'erreur** : Handler `@error` sur les balises `<img>`
- **Modal détail** : Image agrandie dans le modal

### 8. Persistance des données

- **LocalStorage** : Sauvegarde automatique des produits
- **Watch** : Surveillance profonde du tableau `products`
- **Chargement** : Restauration au montage du composant
- **Migration** : Ajout automatique d'images manquantes

```javascript
watch: {
  products: {
    handler(newProducts) {
      localStorage.setItem('products', JSON.stringify(newProducts))
    },
    deep: true
  }
}
```

### 9. Gestion des événements

#### 9.1 Propagation
- **stopPropagation** : Empêche la propagation sur les boutons d'action
- **preventDefault** : Empêche le comportement par défaut sur les formulaires

```javascript
handleDelete(event) {
  event.stopPropagation()
  this.$emit('delete', this.product.id)
}
```

#### 9.2 Communication inter-composants
- **Props** : Passage de données parent → enfant
- **Events** : Émission d'événements enfant → parent (`$emit`)
- **v-model** : Liaison bidirectionnelle pour les formulaires

---

## 📚 Documentation technique

### Architecture de l'application

```
src/
├── App.vue                 # Composant racine (layout, thème, navigation)
├── main.js                 # Point d'entrée
├── router/
│   └── index.js           # Configuration Vue Router
├── store/
│   └── index.js           # Configuration Vuex (préparé)
├── views/
│   ├── CatalogueView.vue  # Vue principale du catalogue
│   ├── AboutView.vue       # Page à propos
│   └── HomeView.vue       # Page d'accueil
└── components/
    ├── ProductCard.vue    # Carte produit réutilisable
    └── ProductForm.vue    # Formulaire d'ajout/édition
```

### Structure des données

#### Objet Produit
```javascript
{
  id: Number,              // Identifiant unique
  name: String,            // Nom du produit
  category: String,        // Catégorie
  price: Number,           // Prix en euros
  stock: Number,           // Quantité en stock
  description: String,     // Description détaillée
  image: String,           // URL de l'image
  promo: Boolean          // En promotion ou non
}
```

### Composants principaux

#### `App.vue`
- **Rôle** : Layout global, gestion du thème, navigation
- **Fonctionnalités** :
  - Header avec logo et navigation
  - Toggle thème clair/sombre
  - Footer
  - Variables CSS globales

#### `CatalogueView.vue`
- **Rôle** : Vue principale du catalogue
- **État** :
  - `products` : Tableau des produits
  - `searchQuery` : Terme de recherche
  - `selectedCategory` : Catégorie filtrée
  - `currentView` : Mode d'affichage (list/grid/card)
  - `selectedProduct` : Produit sélectionné pour le modal
- **Computed** :
  - `categories` : Liste unique des catégories
  - `filteredProducts` : Produits filtrés selon recherche et catégorie
- **Méthodes** :
  - `showProductDetail()` : Affiche le modal de détail
  - `deleteProduct()` : Supprime un produit
  - `editProduct()` : Ouvre le formulaire d'édition
  - `saveProduct()` : Sauvegarde un produit (ajout/modification)

#### `ProductCard.vue`
- **Props** :
  - `product` : Objet produit à afficher
  - `selected` : État de sélection (optionnel)
- **Events** :
  - `@show-detail` : Émission pour afficher les détails
  - `@delete` : Émission pour supprimer
  - `@edit` : Émission pour éditer
- **Fonctionnalités** :
  - Affichage de l'image avec fallback
  - Truncation de la description
  - Classes CSS dynamiques selon l'état

#### `ProductForm.vue`
- **Props** :
  - `product` : Produit à éditer (null pour ajout)
- **Events** :
  - `@save` : Émission avec les données du formulaire
  - `@cancel` : Émission pour annuler
- **Validation** :
  - Nom : minimum 2 caractères
  - Catégorie : obligatoire
  - Prix : positif
  - Stock : positif

### Routing

```javascript
const routes = [
  { path: '/', component: CatalogueView },
  { path: '/about', component: AboutView }
]
```

### Gestion d'état

**Actuellement** : État local dans `CatalogueView.vue`
**Préparé pour** : Vuex (store configuré mais non utilisé)

---

## 📖 Journal d'expériences

### Phase 1 : Démarrage et prise en main

#### Difficultés rencontrées
1. **Configuration Vue CLI** : Compréhension de la structure des dossiers
   - **Solution** : Exploration de la documentation officielle
   - **Résultat** : Compréhension de `src/`, `public/`, `node_modules/`

2. **Intégration du logo** : Chargement d'images dans Vue CLI
   - **Problème** : Utilisation directe de chemins relatifs ne fonctionnait pas
   - **Solution** : Utilisation de `require()` pour le bundling Webpack
   ```javascript
   logoPath: require('./assets/icon_prism.png')
   ```

#### Réussites
- ✅ Création du projet avec Vue CLI
- ✅ Modification du titre et du style global
- ✅ Intégration du logo Prism

### Phase 2 : Affichage dynamique

#### Difficultés
1. **Rendu conditionnel** : Choix entre `v-if`, `v-show`, `v-else`
   - **Test** : `v-if` pour le modal (non rendu si fermé)
   - **Test** : `v-show` pour les éléments fréquemment toggle
   - **Choix** : `v-if` pour optimiser les performances

2. **Coloration dynamique** : Implémentation des classes conditionnelles
   - **Méthode 1** : `:class="price > 100 ? 'price-high' : 'price-low'"`
   - **Méthode 2** : Méthode computed `getPriceClass()`
   - **Choix** : Méthode computed pour la réutilisabilité

#### Réussites
- ✅ Liste dynamique avec `v-for`
- ✅ Filtrage par catégorie avec `computed`
- ✅ Coloration conditionnelle des prix

### Phase 3 : Recherche et affichage responsive

#### Expérimentations

**Méthode 1 : Flexbox**
```css
.products-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
```
- **Avantage** : Simple, bon support navigateur
- **Inconvénient** : Contrôle limité sur le nombre de colonnes

**Méthode 2 : CSS Grid** (choisie)
```css
.products-container {
  display: grid;
  gap: 20px;
}

.view-grid {
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
}
```
- **Avantage** : Contrôle précis, responsive automatique
- **Inconvénient** : Support navigateur légèrement plus récent

**Méthode 3 : Bootstrap** (non utilisée)
- **Raison** : Pas de dépendance externe souhaitée
- **Alternative** : CSS Grid natif

#### Réussites
- ✅ Trois modes d'affichage fonctionnels
- ✅ Responsive avec media queries
- ✅ Recherche en temps réel

### Phase 4 : Événements et interactions

#### Difficultés
1. **Propagation d'événements** : Clic sur carte vs boutons
   - **Problème** : Clic sur bouton déclenchait aussi le clic sur la carte
   - **Solution** : `event.stopPropagation()` sur les boutons

2. **Modal** : Gestion de l'overlay
   - **Problème** : Clic sur le contenu fermait le modal
   - **Solution** : `@click.stop` sur le contenu du modal

#### Réussites
- ✅ Modal fonctionnel avec fermeture
- ✅ Formulaire avec validation
- ✅ Gestion correcte de la propagation

### Phase 5 : Styles CSS et personnalisation

#### Expérimentations

**Thème clair/sombre**
- **Méthode 1** : Classes CSS séparées
  ```css
  .light-theme { ... }
  .dark-theme { ... }
  ```
- **Méthode 2** : Variables CSS (choisie)
  ```css
  :root { --bg: #f7fafc; }
  .dark-theme { --bg: #1a1a1a; }
  ```
  - **Avantage** : Maintenance facile, transition fluide
  - **Résultat** : Implémentation réussie avec localStorage

#### Difficultés
1. **Icônes en mode sombre** : Besoin de rendre les icônes blanches
   - **Solution** : `filter: brightness(0) invert(1)`
   - **Exception** : Soleil reste jaune en mode sombre

2. **Background jusqu'au footer** : Problème de hauteur
   - **Problème** : Background s'arrêtait avant le footer
   - **Solution** : Flexbox sur `#app` avec `flex: 1` sur `main`

#### Réussites
- ✅ Thème clair/sombre fonctionnel
- ✅ Persistance du thème
- ✅ Variables CSS pour la cohérence

### Phase 6 : Modularisation

#### Difficultés
1. **Communication inter-composants** : Props vs Events
   - **Apprentissage** : Props pour données descendantes, Events pour actions ascendantes
   - **Résultat** : Architecture claire et maintenable

2. **Réutilisabilité** : Création de `ProductCard` et `ProductForm`
   - **Avantage** : Code DRY (Don't Repeat Yourself)
   - **Résultat** : Composants réutilisables et testables

#### Réussites
- ✅ Composants modulaires
- ✅ Communication parent-enfant fonctionnelle
- ✅ Code organisé et maintenable

### Phase 7 : Améliorations et finitions

#### Difficultés
1. **Images par défaut** : Tous les produits utilisaient l'image par défaut
   - **Cause** : localStorage avec produits sans images
   - **Solution** : Migration automatique avec images par catégorie

2. **Responsive** : Adaptation mobile
   - **Solution** : Media queries avec breakpoints
   - **Résultat** : Interface utilisable sur tous les écrans

#### Réussites
- ✅ Images uniques par produit
- ✅ Design responsive complet
- ✅ Expérience utilisateur optimisée

---

## 🎓 Bilan des compétences acquises

### Compétences techniques

#### Vue.js 3
- ✅ **Directives** : `v-for`, `v-if`, `v-show`, `v-model`, `:class`, `:src`
- ✅ **Composants** : Création, props, events, slots
- ✅ **Computed properties** : Calculs réactifs
- ✅ **Watchers** : Surveillance des changements
- ✅ **Lifecycle hooks** : `mounted()`, utilisation de `watch`
- ✅ **Event handling** : `@click`, `@submit`, `@error`
- ✅ **Two-way binding** : `v-model` pour les formulaires

#### CSS avancé
- ✅ **Variables CSS** : `:root`, `--variable-name`
- ✅ **Flexbox** : Layout flexible
- ✅ **CSS Grid** : Grilles responsive
- ✅ **Media queries** : Design responsive
- ✅ **Animations** : `@keyframes`, transitions
- ✅ **Pseudo-classes** : `:hover`, `:focus`

#### JavaScript ES6+
- ✅ **Arrow functions** : Syntaxe concise
- ✅ **Destructuring** : Extraction de propriétés
- ✅ **Spread operator** : `...` pour copier/étendre
- ✅ **Template literals** : Chaînes avec interpolation
- ✅ **Array methods** : `map()`, `filter()`, `findIndex()`

#### Gestion d'état
- ✅ **LocalStorage** : Persistance côté client
- ✅ **JSON** : Sérialisation/désérialisation
- ✅ **State management** : Préparation pour Vuex

#### Architecture
- ✅ **Component-based** : Structure modulaire
- ✅ **Separation of concerns** : Séparation des responsabilités
- ✅ **Reusability** : Composants réutilisables

### Compétences méthodologiques

#### Résolution de problèmes
- ✅ **Debugging** : Utilisation de `console.log()`
- ✅ **Recherche** : Documentation officielle, Stack Overflow
- ✅ **Expérimentation** : Test de différentes approches

#### Bonnes pratiques
- ✅ **Code clean** : Code lisible et commenté
- ✅ **Naming conventions** : Noms explicites
- ✅ **Error handling** : Gestion des erreurs (images, localStorage)

#### UX/UI
- ✅ **Design responsive** : Adaptation à tous les écrans
- ✅ **Accessibility** : Labels, aria-labels
- ✅ **Feedback visuel** : Animations, transitions
- ✅ **Thème clair/sombre** : Préférence utilisateur

---

## 🔧 Fiche technique - Méthodes responsive

### Vue d'ensemble

L'application utilise plusieurs méthodes pour rendre l'affichage responsive. Chaque méthode a été testée et évaluée selon ses avantages et inconvénients.

---

### Méthode 1 : CSS Grid (Méthode principale)

#### Code implémenté

```css
.products-container {
  display: grid;
  gap: 20px;
}

.view-list {
  grid-template-columns: 1fr;
}

.view-grid {
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
}

.view-card {
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
}

@media (max-width: 768px) {
  .view-grid,
  .view-card {
    grid-template-columns: 1fr;
  }
}
```

#### Avantages
- ✅ **Contrôle précis** : Nombre exact de colonnes souhaité
- ✅ **Responsive automatique** : `auto-fill` et `minmax()` adaptent automatiquement
- ✅ **Gap uniforme** : Espacement cohérent entre les éléments
- ✅ **Alignement facile** : Contrôle sur l'alignement vertical et horizontal
- ✅ **Performance** : Rendu optimisé par le navigateur

#### Inconvénients
- ⚠️ **Support navigateur** : Nécessite des navigateurs modernes (IE11 partiel)
- ⚠️ **Courbe d'apprentissage** : Syntaxe plus complexe que Flexbox
- ⚠️ **Debugging** : Peut être plus difficile à déboguer

#### Cas d'usage
- Grilles de produits avec nombre variable de colonnes
- Layouts complexes nécessitant un contrôle précis
- Applications modernes ciblant des navigateurs récents

---

### Méthode 2 : Flexbox (Utilisée pour le header et les contrôles)

#### Code implémenté

```css
.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 0;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  align-items: center;
}

@media (max-width: 600px) {
  .header-inner {
    flex-direction: column;
    gap: 12px;
  }
  
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
}
```

#### Avantages
- ✅ **Support excellent** : Compatible avec tous les navigateurs modernes
- ✅ **Simple** : Syntaxe intuitive et facile à apprendre
- ✅ **Flexible** : Parfait pour les layouts unidimensionnels
- ✅ **Wrap automatique** : `flex-wrap` gère le retour à la ligne
- ✅ **Alignement facile** : `align-items` et `justify-content` simples

#### Inconvénients
- ⚠️ **Unidimensionnel** : Moins adapté pour les grilles 2D
- ⚠️ **Contrôle limité** : Moins de contrôle sur le nombre de colonnes
- ⚠️ **Gap** : Propriété `gap` nécessite un support récent

#### Cas d'usage
- Navigation horizontale
- Groupes de contrôles
- Layouts en ligne ou colonne
- Alignement d'éléments dans un conteneur

---

### Méthode 3 : Media Queries (Utilisée partout)

#### Code implémenté

```css
/* Mobile */
@media (max-width: 600px) {
  .product-card {
    padding: 15px;
  }
  
  .product-name {
    font-size: 1.1rem;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
}

/* Tablet */
@media (max-width: 768px) {
  .view-grid,
  .view-card {
    grid-template-columns: 1fr;
  }
  
  .search-filter-group {
    flex-direction: column;
  }
}
```

#### Avantages
- ✅ **Contrôle total** : Adaptation précise selon la taille d'écran
- ✅ **Support universel** : Compatible avec tous les navigateurs
- ✅ **Flexible** : Permet des changements majeurs de layout
- ✅ **Standard** : Méthode recommandée et éprouvée

#### Inconvénients
- ⚠️ **Maintenance** : Nécessite plusieurs breakpoints
- ⚠️ **Code répétitif** : Peut nécessiter beaucoup de règles CSS
- ⚠️ **Breakpoints** : Choix des breakpoints peut être arbitraire

#### Cas d'usage
- Adaptation de la typographie
- Changement de layout selon l'écran
- Masquage/affichage d'éléments
- Ajustement des espacements

---

### Méthode 4 : Variables CSS (Pour le thème responsive)

#### Code implémenté

```css
:root {
  --bg: #f7fafc;
  --card: #ffffff;
  --text: #2c3e50;
  --accent: #6366f1;
  --border: #e5e7eb;
}

#app.dark-theme {
  --bg: #1a1a1a;
  --card: #2d2d2d;
  --text: #e5e5e5;
}

@media (prefers-color-scheme: dark) {
  /* Adaptation automatique selon les préférences système */
}
```

#### Avantages
- ✅ **Maintenance facile** : Changement centralisé des couleurs
- ✅ **Cohérence** : Utilisation uniforme dans toute l'application
- ✅ **Thème dynamique** : Changement de thème sans rechargement
- ✅ **Accessibilité** : Support de `prefers-color-scheme`

#### Inconvénients
- ⚠️ **Support navigateur** : Variables CSS nécessitent des navigateurs récents
- ⚠️ **Cascade** : Peut être complexe avec beaucoup de variables

#### Cas d'usage
- Systèmes de thème
- Design tokens
- Personnalisation utilisateur
- Adaptation aux préférences système

---

### Méthode 5 : Object-fit et Object-position (Pour les images)

#### Code implémenté

```css
.product-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
}

.detail-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

#### Avantages
- ✅ **Aspect ratio** : Maintient les proportions
- ✅ **Remplissage** : `cover` remplit le conteneur
- ✅ **Centrage** : `object-position` contrôle la position
- ✅ **Performance** : Pas besoin de JavaScript

#### Inconvénients
- ⚠️ **Support** : Nécessite des navigateurs modernes
- ⚠️ **Recadrage** : Peut couper des parties de l'image

#### Cas d'usage
- Galeries d'images
- Avatars
- Images de produits
- Bannières

---

### Comparaison des méthodes

| Méthode | Complexité | Support | Performance | Flexibilité | Utilisation dans Prism |
|---------|-----------|---------|-------------|-------------|----------------------|
| **CSS Grid** | Moyenne | Moderne | Excellente | Très élevée | ✅ Grille de produits |
| **Flexbox** | Faible | Excellent | Excellente | Élevée | ✅ Header, contrôles |
| **Media Queries** | Faible | Excellent | Excellente | Très élevée | ✅ Partout |
| **Variables CSS** | Faible | Moderne | Excellente | Moyenne | ✅ Thème |
| **Object-fit** | Faible | Moderne | Excellente | Faible | ✅ Images |

---

### Recommandations

#### Pour une nouvelle application similaire

1. **Layout principal** : CSS Grid pour les grilles de contenu
2. **Navigation/Contrôles** : Flexbox pour les éléments en ligne
3. **Breakpoints** : Media queries pour l'adaptation mobile
4. **Thème** : Variables CSS pour la cohérence
5. **Images** : Object-fit pour le responsive des images

#### Combinaison optimale

```css
/* Exemple de combinaison */
.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 20px;
}

@media (max-width: 768px) {
  .container {
    grid-template-columns: 1fr;
  }
}

.item {
  display: flex;
  flex-direction: column;
}

.item img {
  width: 100%;
  object-fit: cover;
}
```

---

## 🚀 Installation et utilisation

### Prérequis
- Node.js (version 14 ou supérieure)
- npm ou yarn

### Installation

```bash
# Cloner le projet (si applicable)
git clone <repository-url>

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run serve

# Build pour la production
npm run build
```

### Utilisation

1. **Accéder à l'application** : Ouvrir `http://localhost:8080` dans le navigateur
2. **Naviguer** : Utiliser le menu pour accéder au catalogue ou à la page "À propos"
3. **Rechercher** : Utiliser la barre de recherche pour filtrer les produits
4. **Filtrer** : Sélectionner une catégorie dans le dropdown
5. **Changer la vue** : Utiliser les boutons de vue (liste, grille, cartes)
6. **Ajouter un produit** : Cliquer sur "Ajouter un produit"
7. **Modifier/Supprimer** : Utiliser les boutons sur chaque carte produit
8. **Changer le thème** : Cliquer sur l'icône soleil/lune dans le header

---

## 📁 Structure du projet

```
mon-projet/
├── public/
│   └── index.html
├── src/
│   ├── assets/           # Images, logos, icônes
│   │   ├── eye.png
│   │   ├── icon_prism.png
│   │   ├── moon.png
│   │   ├── pen.png
│   │   ├── sun.png
│   │   └── trash-can.png
│   ├── components/       # Composants réutilisables
│   │   ├── ProductCard.vue
│   │   └── ProductForm.vue
│   ├── router/           # Configuration du routing
│   │   └── index.js
│   ├── store/            # Vuex store (préparé)
│   │   └── index.js
│   ├── views/            # Vues principales
│   │   ├── CatalogueView.vue
│   │   ├── AboutView.vue
│   │   └── HomeView.vue
│   ├── App.vue           # Composant racine
│   └── main.js           # Point d'entrée
├── package.json
└── README.md
```

---

## 👥 Équipe

- **Dos Santos Ataide Manuel Pedro** - Développeur
- **El Gassir Hajar** - Développeuse
- **Lachgar Ilyas** - Développeur

---

## 📝 Notes

- Les données sont persistées dans le localStorage du navigateur
- Les images utilisent des URLs Unsplash (nécessite une connexion internet)
- Le thème est sauvegardé automatiquement
- L'application est entièrement responsive

---

## 🔮 Améliorations possibles

- [ ] Intégration d'une API backend
- [ ] Utilisation de Vuex pour la gestion d'état globale
- [ ] Ajout d'un système de favoris
- [ ] Panier d'achat
- [ ] Authentification utilisateur
- [ ] Upload d'images (au lieu d'URLs)
- [ ] Pagination pour les grandes listes
- [ ] Tri des produits (par prix, nom, etc.)
- [ ] Export des données (CSV, JSON)
- [ ] Tests unitaires et d'intégration

---

**Développé avec ❤️ en Vue.js 3**
