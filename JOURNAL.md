# Journal de Bord - Application Catalogue Produits Vue.js

## Partie 1 : Démarrage et prise en main active

### Structure du projet
- **Outils utilisés** : Vue CLI avec Vue 3, Vue Router, Vuex
- **Structure des dossiers** :
  - `src/components/` : Composants réutilisables (ProductCard, ProductForm)
  - `src/views/` : Vues principales (CatalogueView, AboutView)
  - `src/router/` : Configuration des routes
  - `src/store/` : Store Vuex (préparé pour futures extensions)

### Modifications initiales
- ✅ Modification du titre : "Catalogue Produits"
- ✅ Ajout du logo dans le header (avec vérification d'existence)
- ✅ Styles globaux personnalisés avec variables CSS
- ✅ Système de thème clair/sombre avec localStorage

### Difficultés rencontrées
- Gestion du logo : vérification de l'existence du fichier avant affichage
- **Solution** : Utilisation d'une variable réactive `logoExists` avec vérification au montage

### Alternatives testées
- **Logo** : Test avec et sans logo, gestion gracieuse si absent
- **Thème** : Toggle simple avec localStorage pour persistance

---

## Partie 2 : Affichage dynamique des données

### Implémentation
- ✅ Tableau d'objets produits dans `data()` avec propriétés complètes
- ✅ Affichage avec `v-for` dans le composant CatalogueView
- ✅ Boutons d'action : "Afficher détail", "Supprimer", "Ajouter"
- ✅ Filtre par catégorie avec `<select>` dynamique
- ✅ Coloration CSS conditionnelle : rouge si prix > 100€, vert sinon

### Structure des données produits
```javascript
{
  id: Number,
  name: String,
  category: String,
  price: Number,
  stock: Number,
  description: String,
  promo: Boolean
}
```

### Méthodes utilisées
- `v-for` pour l'affichage itératif
- `v-if` / `v-show` pour l'affichage conditionnel
- Classes CSS dynamiques avec `:class`
- Computed properties pour les filtres

---

## Partie 3 : Recherche active et justification

### Variantes d'affichage implémentées
1. **Vue Liste** (`view-list`) : Affichage vertical, une colonne
2. **Vue Grille** (`view-grid`) : Grille responsive avec `grid-template-columns: repeat(auto-fill, minmax(250px, 1fr))`
3. **Vue Cartes** (`view-card`) : Cartes plus grandes avec `minmax(300px, 1fr)`

### Solution responsive choisie
**CSS Grid avec auto-fill** : 
- Avantages :
  - Responsive automatique
  - Pas de dépendance externe
  - Performant et moderne
  - Facile à maintenir
- Inconvénients :
  - Support navigateurs (mais excellent aujourd'hui)
  - Nécessite une compréhension de Grid

### Alternatives considérées
- **Flexbox** : Plus simple mais moins adapté aux grilles
- **Bootstrap** : Dépendance externe, plus lourd
- **Custom CSS Media Queries** : Plus de code à maintenir

### Liaison de styles CSS dynamiques
Vue.js facilite la manipulation avec :
- `:class` pour classes conditionnelles
- `:style` pour styles inline dynamiques
- Variables CSS réactives avec thème clair/sombre

---

## Partie 4 : Événements et interactions

### Modal de détail produit
- ✅ Utilisation de `v-if` pour afficher/masquer le modal
- ✅ Gestion du clic sur overlay pour fermer (`@click` avec `stopPropagation`)
- ✅ Animation CSS avec `fadeIn` et `slideUp`

### Formulaire d'ajout/édition
- ✅ Utilisation de `v-model` pour la liaison bidirectionnelle
- ✅ Validation avec `@submit.prevent`
- ✅ Gestion des erreurs avec objet `errors` réactif
- ✅ Édition en place avec copie des données produit

### Gestion des événements
- `@click.stop` : Empêche la propagation (actions dans ProductCard)
- `@submit.prevent` : Empêche le rechargement de page
- `$emit` : Communication parent-enfant pour les actions

### Fonctionnalités implémentées
- ✅ Ajouter un produit
- ✅ Modifier un produit
- ✅ Supprimer un produit (avec confirmation)
- ✅ Afficher les détails dans un modal

---

## Partie 5 : Styles CSS et personnalisation

### Classes CSS dynamiques
- **Sélectionné** : `.selected` avec bordure et ombre accentuées
- **Rupture de stock** : `.out-of-stock` avec opacité réduite et bordure rouge
- **Promotion** : `.promo` avec bordure orange et badge

### Système de thème clair/sombre
- ✅ Toggle dans le header
- ✅ Variables CSS avec `:root` et `.dark-theme`
- ✅ Persistance avec `localStorage`
- ✅ Transition douce entre les thèmes (0.3s ease)

### Méthodes documentées
- Variables CSS pour cohérence
- Classes conditionnelles avec `:class`
- Transitions CSS pour animations fluides

---

## Partie 6 : Vers la modularisation

### Analyse des répétitions
- Code de carte produit répété → Composant `ProductCard`
- Formulaire d'ajout/édition → Composant `ProductForm`
- Logique de modal → Intégrée dans CatalogueView

### Composants créés

#### ProductCard.vue
- **Props** : `product` (Object), `selected` (Boolean)
- **Événements émis** : `show-detail`, `delete`, `edit`
- **Fonctionnalités** :
  - Affichage conditionnel selon état (stock, promo)
  - Classes CSS dynamiques pour prix
  - Actions avec boutons

#### ProductForm.vue
- **Props** : `product` (Object, optionnel pour ajout)
- **Événements émis** : `save`, `cancel`
- **Fonctionnalités** :
  - Validation des champs
  - Gestion des erreurs
  - Mode ajout/édition automatique

### Communication inter-composants
- **Props** : Passage de données parent → enfant
- **$emit** : Émission d'événements enfant → parent
- **v-model** : Liaison bidirectionnelle dans formulaires

### Comparaison des solutions
- **Props + $emit** : Solution standard Vue.js, claire et maintenable
- **Provide/Inject** : Non utilisé (pas nécessaire pour cette profondeur)
- **Vuex** : Préparé mais non utilisé (pour futures extensions)

---

## Partie 7 : Fonctionnalités supplémentaires

### Persistance des données
- ✅ Sauvegarde dans `localStorage`
- ✅ Chargement au démarrage de l'application
- ✅ Watch sur `products` pour sauvegarde automatique

### Recherche avancée
- ✅ Recherche par nom, description, catégorie
- ✅ Filtre par catégorie combinable avec recherche
- ✅ Computed property `filteredProducts` pour performance

### Améliorations UX
- ✅ Animations CSS pour modals et transitions
- ✅ États visuels (hover, selected, disabled)
- ✅ Messages d'erreur dans le formulaire
- ✅ Confirmation avant suppression

---

## Compétences acquises

### Vue.js
- ✅ Composants et props
- ✅ Événements et $emit
- ✅ Directives (v-for, v-if, v-model, v-show)
- ✅ Computed properties
- ✅ Watchers
- ✅ Lifecycle hooks (mounted)

### CSS
- ✅ CSS Grid pour layouts responsive
- ✅ Variables CSS pour thèmes
- ✅ Animations et transitions
- ✅ Media queries pour mobile

### JavaScript
- ✅ Manipulation d'objets et tableaux
- ✅ localStorage API
- ✅ Gestion d'événements
- ✅ Validation de formulaires

---

## Problèmes rencontrés et solutions

### Problème 1 : Logo manquant
**Solution** : Vérification avec Image() et variable réactive

### Problème 2 : Persistance des données
**Solution** : localStorage avec watch sur products

### Problème 3 : Propagation d'événements dans les cartes
**Solution** : Utilisation de `@click.stop` sur les boutons d'action

### Problème 4 : Validation de formulaire
**Solution** : Objet `errors` réactif avec méthode `validateForm()`

---

## Améliorations possibles

### Court terme
- [ ] Ajout d'images pour les produits
- [ ] Système de favoris
- [ ] Tri des produits (par prix, nom, stock)
- [ ] Pagination pour grands catalogues

### Moyen terme
- [ ] Intégration Vuex pour gestion d'état globale
- [ ] Routing pour pages dédiées (détail produit)
- [ ] API backend pour persistance serveur
- [ ] Authentification utilisateur

### Long terme
- [ ] Panier d'achat
- [ ] Système de commandes
- [ ] Gestion des utilisateurs
- [ ] Dashboard administrateur

---

## Ressources utilisées

- Vue.js Documentation Officielle
- Vue Router Documentation
- MDN Web Docs (CSS Grid, localStorage)
- Stack Overflow (solutions spécifiques)

---

## Notes finales

Ce projet a permis d'explorer Vue.js de manière pratique et progressive. L'approche modulaire facilite la maintenance et l'évolution future. Le système de thème et la persistance des données ajoutent une dimension professionnelle à l'application.

**Date de création** : 2025
**Dernière mise à jour** : 2025

