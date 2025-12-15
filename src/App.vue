<script setup lang="ts">
import { computed, ref } from 'vue'

// Application state
const appName = ref('Catalogue Produit')
const appDescription = ref('Gestion et affichage de produits - Atelier Vue.js')

// Products data
type Category = 'Informatique' | 'Maison' | 'Sport' | 'Autre'

type Product = {
  id: number
  name: string
  price: number
  category: Category
}

const products = ref<Product[]>([
  { id: 1, name: 'Écran 27"', price: 189, category: 'Informatique' },
  { id: 2, name: 'Clavier mécanique', price: 75, category: 'Informatique' },
  { id: 3, name: 'Lampe de bureau', price: 35, category: 'Maison' },
  { id: 4, name: 'Chaise ergonomique', price: 220, category: 'Maison' },
  { id: 5, name: 'Ballon de football', price: 29, category: 'Sport' }
])

// Filter by category
const selectedCategory = ref<'Toutes' | Category>('Toutes')

const categories = computed<Category[]>(() => {
  const set = new Set<Category>()
  products.value.forEach((p) => set.add(p.category))
  return Array.from(set)
})

const filteredProducts = computed(() => {
  if (selectedCategory.value === 'Toutes') {
    return products.value
  }
  return products.value.filter((p) => p.category === selectedCategory.value)
})

// Detail view
const selectedProduct = ref<Product | null>(null)

const showDetails = (product: Product) => {
  selectedProduct.value = product
}

const clearDetails = () => {
  selectedProduct.value = null
}

// Delete product
const deleteProduct = (productId: number) => {
  products.value = products.value.filter((p) => p.id !== productId)

  if (selectedProduct.value && selectedProduct.value.id === productId) {
    selectedProduct.value = null
  }
}

// Add product form
const nextId = ref(products.value.length + 1)

const newProduct = ref<Product>({
  id: nextId.value,
  name: '',
  price: 0,
  category: 'Autre'
})

const addProduct = () => {
  if (!newProduct.value.name || newProduct.value.price <= 0) {
    return
  }

  products.value.push({ ...newProduct.value, id: nextId.value })
  nextId.value += 1

  newProduct.value = {
    id: nextId.value,
    name: '',
    price: 0,
    category: 'Autre'
  }
}
</script>

<template>
  <div class="app-container">
    <!-- Header -->
    <header class="app-header">
      <img alt="Logo Catalogue" class="logo-catalogue" src="@/assets/logo.svg" />
      <h1>{{ appName }}</h1>
      <p>{{ appDescription }}</p>
    </header>

    <!-- Main content -->
    <main class="app-content">
      <!-- Filters and actions -->
      <section class="toolbar">
        <div class="filter-group">
          <label for="category">Filtrer par catégorie :</label>
          <select id="category" v-model="selectedCategory">
            <option value="Toutes">Toutes</option>
            <option v-for="category in categories" :key="category" :value="category">
              {{ category }}
            </option>
          </select>
        </div>
      </section>

      <!-- Products list -->
      <section class="products-section">
        <h2>Produits</h2>

        <p v-if="filteredProducts.length === 0" class="empty-message">
          Aucun produit pour cette catégorie.
        </p>

        <div v-else class="products-grid">
          <article
            v-for="product in filteredProducts"
            :key="product.id"
            class="product-card"
          >
            <h3>{{ product.name }}</h3>

            <p class="product-category">{{ product.category }}</p>

            <p class="product-price" :class="product.price > 100 ? 'price-high' : 'price-low'">
              {{ product.price.toFixed(2) }} €
            </p>

            <div class="product-actions">
              <button type="button" @click="showDetails(product)">Afficher détail</button>
              <button type="button" class="danger" @click="deleteProduct(product.id)">
                Supprimer
              </button>
            </div>
          </article>
        </div>
      </section>

      <!-- Details -->
      <section v-if="selectedProduct" class="details-section">
        <h2>Détail du produit</h2>
        <p><strong>Nom :</strong> {{ selectedProduct.name }}</p>
        <p><strong>Catégorie :</strong> {{ selectedProduct.category }}</p>
        <p>
          <strong>Prix :</strong>
          <span
            class="product-price"
            :class="selectedProduct.price > 100 ? 'price-high' : 'price-low'"
          >
            {{ selectedProduct.price.toFixed(2) }} €
          </span>
        </p>
        <button type="button" @click="clearDetails">Fermer</button>
      </section>

      <!-- Add product -->
      <section class="form-section">
        <h2>Ajouter un produit</h2>
        <form
          class="product-form"
          @submit.prevent="addProduct"
        >
          <div class="form-row">
            <label for="name">Nom</label>
            <input
              id="name"
              v-model="newProduct.name"
              type="text"
              placeholder="Nom du produit"
            />
          </div>

          <div class="form-row">
            <label for="price">Prix (€)</label>
            <input
              id="price"
              v-model.number="newProduct.price"
              type="number"
              min="0"
              step="0.01"
            />
          </div>

          <div class="form-row">
            <label for="new-category">Catégorie</label>
            <select
              id="new-category"
              v-model="newProduct.category"
            >
              <option value="Informatique">Informatique</option>
              <option value="Maison">Maison</option>
              <option value="Sport">Sport</option>
              <option value="Autre">Autre</option>
            </select>
          </div>

          <button type="submit">Ajouter un produit</button>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="app-footer">
      <p>Atelier Vue.js - Développé avec ❤️ et Vue 3 + Vite</p>
    </footer>
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.app-content {
  flex: 1;
  padding: 2rem;
}

.toolbar {
  display: flex;
  justify-content: flex-start;
  margin-bottom: 1.5rem;
  gap: 1rem;
}

.filter-group {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.filter-group select {
  padding: 0.4rem 0.6rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}

.products-section {
  margin-bottom: 2rem;
}

.products-section h2 {
  margin-bottom: 1rem;
  color: #333;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.product-card {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.product-card h3 {
  margin: 0;
  font-size: 1.1rem;
}

.product-category {
  margin: 0;
  font-size: 0.9rem;
  color: #666;
}

.product-price {
  font-weight: bold;
  margin: 0.5rem 0;
}

.price-high {
  color: #e53e3e;
}

.price-low {
  color: #38a169;
}

.product-actions {
  margin-top: 0.5rem;
  display: flex;
  gap: 0.5rem;
}

.product-actions .danger {
  background-color: #e53e3e;
}

.product-actions .danger:hover {
  background-color: #c53030;
}

.details-section {
  margin-top: 2rem;
  padding: 1.5rem;
  background-color: #f8fafc;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
}

.details-section h2 {
  margin-top: 0;
}

.details-section p {
  margin: 0.25rem 0;
}

.form-section {
  margin-top: 2.5rem;
  padding: 1.5rem;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  max-width: 600px;
}

.form-section h2 {
  margin-top: 0;
}

.product-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-row {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.form-row input,
.form-row select {
  padding: 0.5rem 0.75rem;
  border-radius: 4px;
  border: 1px solid #cbd5e0;
}

.empty-message {
  margin: 0;
  color: #666;
}

.app-footer {
  text-align: center;
  padding: 1.5rem;
  background-color: #f5f5f5;
  color: #666;
  margin-top: 3rem;
}

.app-footer p {
  margin: 0;
}
</style>
