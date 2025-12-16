<template>
  <div class="catalogue-view">
    <!-- En-tête avec contrôles -->
    <div class="catalogue-header">
      <h2>Notre Catalogue Prism</h2>
      <div class="controls">
        <div class="search-filter-group">
          <input 
            type="text" 
            v-model="searchQuery" 
            placeholder="Rechercher un produit..." 
            class="search-input"
          />
          <select v-model="selectedCategory" class="category-select">
            <option value="">Toutes les catégories</option>
            <option v-for="cat in categories" :key="cat" :value="cat">{{ cat }}</option>
          </select>
        </div>
        <div class="view-toggle">
          <button 
            v-for="view in viewTypes" 
            :key="view.value"
            @click="currentView = view.value"
            :class="['view-btn', { active: currentView === view.value }]"
            :title="view.label"
          >
            <span v-html="view.icon"></span>
          </button>
        </div>
        <button @click="showAddForm = true" class="btn-add">
           Ajouter un produit
        </button>
      </div>
    </div>

    <!-- Liste des produits -->
    <div 
      :class="['products-container', `view-${currentView}`]"
      v-if="filteredProducts.length > 0"
    >
      <ProductCard
        v-for="product in filteredProducts"
        :key="product.id"
        :product="product"
        @show-detail="showProductDetail"
        @delete="deleteProduct"
        @edit="editProduct"
      />
    </div>
    <div v-else class="no-products">
      <p>Aucun produit ne correspond à votre recherche.</p>
    </div>

    <!-- Modal de détail -->
    <div v-if="selectedProduct" class="modal-overlay" @click="closeModal">
      <div class="modal-content" @click.stop>
        <button class="modal-close" @click="closeModal">
          <svg class="close-icon" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 4L4 12M4 4L12 12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
        <div class="product-detail">
          <div class="detail-image-container" v-if="selectedProduct.image">
            <img 
              :src="selectedProduct.image" 
              :alt="selectedProduct.name" 
              class="detail-image"
              @error="handleDetailImageError"
            />
          </div>
          <h3>{{ selectedProduct.name }}</h3>
          <div class="detail-info">
            <p><strong>Catégorie:</strong> {{ selectedProduct.category }}</p>
            <p><strong>Prix:</strong> 
              <span :class="['price', getPriceClass(selectedProduct.price)]">
                {{ selectedProduct.price }}€
              </span>
            </p>
            <p><strong>Stock:</strong> 
              <span :class="{ 'out-of-stock': selectedProduct.stock === 0 }">
                {{ selectedProduct.stock }} unités
              </span>
            </p>
            <p v-if="selectedProduct.promo" class="promo-badge">
              <svg class="tag-icon" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
                <path d="M3 2H7L13 8L9 12L3 6V2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                <circle cx="10" cy="6" r="1" fill="currentColor"/>
              </svg>
              En promotion
            </p>
            <p><strong>Description:</strong> {{ selectedProduct.description || 'Aucune description' }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Formulaire d'ajout/édition -->
    <ProductForm
      v-if="showAddForm || editingProduct"
      :product="editingProduct"
      @save="saveProduct"
      @cancel="cancelForm"
    />
  </div>
</template>

<script>
import ProductCard from '../components/ProductCard.vue'
import ProductForm from '../components/ProductForm.vue'

export default {
  name: 'CatalogueView',
  components: {
    ProductCard,
    ProductForm
  },
  data() {
    return {
      products: [
        {
          id: 1,
          name: 'Ordinateur Portable',
          category: 'Électronique',
          price: 899,
          stock: 15,
          description: 'Ordinateur portable haute performance avec écran 15 pouces',
          promo: false,
          image: 'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=800&h=600&fit=crop'
        },
        {
          id: 2,
          name: 'Téléphone Smartphone',
          category: 'Électronique',
          price: 599,
          stock: 30,
          description: 'Smartphone dernière génération avec appareil photo 48MP',
          promo: true,
          image: 'https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=800&h=600&fit=crop'
        },
        {
          id: 3,
          name: 'Chaise de Bureau',
          category: 'Mobilier',
          price: 149,
          stock: 25,
          description: 'Chaise ergonomique confortable pour le bureau',
          promo: false,
          image: 'https://images.unsplash.com/photo-1506439773649-6e0eb8cfb237?w=800&h=600&fit=crop'
        },
        {
          id: 4,
          name: 'Bureau en Bois',
          category: 'Mobilier',
          price: 299,
          stock: 10,
          description: 'Bureau moderne en bois massif',
          promo: false,
          image: 'https://images.unsplash.com/photo-1586023492125-27b2c045efd7?w=800&h=600&fit=crop'
        },
        {
          id: 5,
          name: 'Livre Vue.js',
          category: 'Livres',
          price: 35,
          stock: 50,
          description: 'Guide complet pour apprendre Vue.js',
          promo: true,
          image: 'https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=800&h=600&fit=crop'
        },
        {
          id: 6,
          name: 'Cafetière Expresso',
          category: 'Électroménager',
          price: 89,
          stock: 0,
          description: 'Machine à café automatique',
          promo: false,
          image: 'https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?w=800&h=600&fit=crop'
        }
      ],
      searchQuery: '',
      selectedCategory: '',
      selectedProduct: null,
      showAddForm: false,
      editingProduct: null,
      currentView: 'grid' // 'list', 'grid', 'card'
    }
  },
  computed: {
    categories() {
      return [...new Set(this.products.map(p => p.category))]
    },
    filteredProducts() {
      let filtered = this.products

      // Filtre par catégorie
      if (this.selectedCategory) {
        filtered = filtered.filter(p => p.category === this.selectedCategory)
      }

      // Filtre par recherche
      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase()
        filtered = filtered.filter(p => 
          p.name.toLowerCase().includes(query) ||
          p.description?.toLowerCase().includes(query) ||
          p.category.toLowerCase().includes(query)
        )
      }

      return filtered
    },
    viewTypes() {
      return [
        { 
          value: 'list', 
          icon: '<svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="3" width="12" height="1.5" fill="currentColor"/><rect x="2" y="7.25" width="12" height="1.5" fill="currentColor"/><rect x="2" y="11.5" width="12" height="1.5" fill="currentColor"/></svg>', 
          label: 'Vue liste' 
        },
        { 
          value: 'grid', 
          icon: '<svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="2" width="5" height="5" stroke="currentColor" stroke-width="1.5"/><rect x="9" y="2" width="5" height="5" stroke="currentColor" stroke-width="1.5"/><rect x="2" y="9" width="5" height="5" stroke="currentColor" stroke-width="1.5"/><rect x="9" y="9" width="5" height="5" stroke="currentColor" stroke-width="1.5"/></svg>', 
          label: 'Vue grille' 
        },
        { 
          value: 'card', 
          icon: '<svg width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><rect x="2" y="3" width="12" height="10" rx="1" stroke="currentColor" stroke-width="1.5"/><rect x="4" y="5" width="8" height="1.5" fill="currentColor"/><rect x="4" y="7.5" width="6" height="1" fill="currentColor"/><rect x="4" y="9.5" width="7" height="1" fill="currentColor"/></svg>', 
          label: 'Vue cartes' 
        }
      ]
    }
  },
  mounted() {
    // Charger les produits depuis localStorage si disponibles
    const savedProducts = localStorage.getItem('products')
    if (savedProducts) {
      try {
        const parsed = JSON.parse(savedProducts)
        // S'assurer que tous les produits ont une image
        this.products = parsed.map(product => {
          if (!product.image) {
            // Assigner une image par défaut basée sur la catégorie ou le nom
            const defaultImages = {
              'Électronique': 'https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=800&h=600&fit=crop',
              'Mobilier': 'https://images.unsplash.com/photo-1506439773649-6e0eb8cfb237?w=800&h=600&fit=crop',
              'Livres': 'https://images.unsplash.com/photo-1544947950-fa07a98d237f?w=800&h=600&fit=crop',
              'Électroménager': 'https://images.unsplash.com/photo-1517487881594-2787fef5ebf7?w=800&h=600&fit=crop'
            }
            product.image = defaultImages[product.category] || 'https://images.unsplash.com/photo-1560472354-b33ff0c44a43?w=800&h=600&fit=crop'
          }
          return product
        })
      } catch (e) {
        console.error('Erreur lors du chargement des produits:', e)
      }
    }
  },
  watch: {
    products: {
      handler(newProducts) {
        // Sauvegarder dans localStorage
        localStorage.setItem('products', JSON.stringify(newProducts))
      },
      deep: true
    }
  },
  methods: {
    showProductDetail(product) {
      this.selectedProduct = product
    },
    closeModal() {
      this.selectedProduct = null
    },
    deleteProduct(productId) {
      if (confirm('Êtes-vous sûr de vouloir supprimer ce produit ?')) {
        this.products = this.products.filter(p => p.id !== productId)
      }
    },
    editProduct(product) {
      this.editingProduct = { ...product }
      this.showAddForm = false
    },
    saveProduct(productData) {
      if (productData.id) {
        // Modification
        const index = this.products.findIndex(p => p.id === productData.id)
        if (index !== -1) {
          this.products[index] = productData
        }
      } else {
        // Ajout
        const newId = Math.max(...this.products.map(p => p.id), 0) + 1
        this.products.push({ ...productData, id: newId })
      }
      this.cancelForm()
    },
    cancelForm() {
      this.showAddForm = false
      this.editingProduct = null
    },
    getPriceClass(price) {
      return price > 100 ? 'price-high' : 'price-low'
    },
    handleDetailImageError(event) {
      event.target.src = 'https://picsum.photos/seed/default/800/600'
    }
  }
}
</script>

<style scoped>
.catalogue-view {
  padding: 20px 0;
}

.catalogue-header {
  margin-bottom: 30px;
}

.catalogue-header h2 {
  margin: 0 0 20px 0;
  color: var(--text);
  font-size: 2rem;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 15px;
  align-items: center;
}

.search-filter-group {
  display: flex;
  gap: 10px;
  flex: 1;
  min-width: 250px;
}

.search-input {
  flex: 1;
  padding: 10px 15px;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
  background: var(--card);
  color: var(--text);
  transition: border-color 0.2s ease;
}

.search-input:focus {
  outline: none;
  border-color: var(--accent);
}

.category-select {
  padding: 10px 15px;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
  background: var(--card);
  color: var(--text);
  cursor: pointer;
  min-width: 200px;
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}

.category-select option {
  padding: 10px 15px;
  border-radius: 8px;
  background: var(--card);
  color: var(--text);
}

.view-toggle {
  display: flex;
  gap: 5px;
  background: var(--card);
  padding: 5px;
  border-radius: 8px;
  border: 2px solid var(--border);
}

.view-btn {
  padding: 8px 12px;
  border: none;
  background: transparent;
  cursor: pointer;
  font-size: 1.2rem;
  border-radius: 6px;
  transition: all 0.2s ease;
  color: var(--text);
  display: flex;
  align-items: center;
  justify-content: center;
}

.view-btn svg {
  width: 16px;
  height: 16px;
  display: block;
}

.view-btn:hover {
  background: var(--bg);
}

.view-btn.active {
  background: var(--accent);
  color: white;
}

.btn-add {
  padding: 10px 20px;
  background: var(--accent);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-add:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

/* Affichages différents */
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

.no-products {
  text-align: center;
  padding: 60px 20px;
  color: var(--muted);
  font-size: 1.2rem;
}

/* Modal */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.2s ease;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

.modal-content {
  background: var(--card);
  border-radius: 12px;
  padding: 30px;
  max-width: 500px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.3);
  animation: slideUp 0.3s ease;
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.modal-close {
  position: absolute;
  top: 15px;
  right: 15px;
  background: var(--bg);
  border: none;
  width: 35px;
  height: 35px;
  border-radius: 50%;
  cursor: pointer;
  font-size: 1.2rem;
  color: var(--text);
  transition: all 0.2s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-icon {
  width: 16px;
  height: 16px;
}

.modal-close:hover {
  background: var(--accent);
  color: white;
  transform: rotate(90deg);
}

.detail-image-container {
  width: 100%;
  height: 300px;
  overflow: hidden;
  border-radius: 12px;
  margin-bottom: 20px;
  background: var(--bg);
}

.detail-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.product-detail h3 {
  margin-top: 0;
  color: var(--text);
  font-size: 1.8rem;
}

.detail-info p {
  margin: 15px 0;
  line-height: 1.6;
}

.detail-info strong {
  color: var(--accent);
}

.price-high {
  color: #ef4444;
  font-weight: 700;
}

.price-low {
  color: #10b981;
  font-weight: 700;
}

.out-of-stock {
  color: #ef4444;
  font-weight: 700;
}

.promo-badge {
  background: linear-gradient(135deg, #f59e0b, #ef4444);
  color: white;
  padding: 8px 15px;
  border-radius: 20px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  font-weight: 600;
  margin: 10px 0 !important;
}

.tag-icon {
  width: 16px;
  height: 16px;
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-filter-group {
    flex-direction: column;
  }
  
  .view-grid,
  .view-card {
    grid-template-columns: 1fr;
  }
}
</style>

