<template>
  <div 
    :class="['product-card', { 
      'selected': isSelected,
      'out-of-stock': product.stock === 0,
      'promo': product.promo
    }]"
    @click="handleCardClick"
  >
    <div class="product-image-container">
      <img 
        v-if="product.image"
        :src="product.image" 
        :alt="product.name" 
        class="product-image"
        @error="handleImageError"
      />
      <img 
        v-else
        :src="defaultImage" 
        :alt="product.name" 
        class="product-image"
      />
      <span v-if="product.promo" class="promo-label">PROMO</span>
    </div>
    
    <div class="product-header">
      <h3 class="product-name">{{ product.name }}</h3>
    </div>
    
    <div class="product-body">
      <p class="product-category">{{ product.category }}</p>
      <p class="product-description">{{ truncateDescription(product.description) }}</p>
      <div class="product-footer">
        <span :class="['product-price', getPriceClass(product.price)]">
          {{ product.price }}€
        </span>
        <span :class="['product-stock', { 'out-of-stock': product.stock === 0 }]">
          Stock: {{ product.stock }}
        </span>
      </div>
    </div>
    
    <div class="product-actions" @click.stop>
      <button 
        @click="handleShowDetail" 
        class="btn-action btn-detail"
        title="Voir les détails"
      >
        <img :src="eyeIcon" alt="Voir détails" class="action-icon" />
      </button>
      <button 
        @click="handleEdit" 
        class="btn-action btn-edit"
        title="Modifier"
      >
        <img :src="penIcon" alt="Modifier" class="action-icon" />
      </button>
      <button 
        @click="handleDelete" 
        class="btn-action btn-delete"
        title="Supprimer"
      >
        <img :src="trashIcon" alt="Supprimer" class="action-icon" />
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  props: {
    product: {
      type: Object,
      required: true
    },
    selected: {
      type: Boolean,
      default: false
    }
  },
  emits: ['show-detail', 'delete', 'edit'],
  data() {
    return {
      isSelected: false,
      eyeIcon: require('../assets/eye.png'),
      penIcon: require('../assets/pen.png'),
      trashIcon: require('../assets/trash-can.png'),
      defaultImage: 'https://images.unsplash.com/photo-1560472354-b33ff0c44a43?w=800&h=600&fit=crop'
    }
  },
  methods: {
    handleCardClick() {
      this.isSelected = !this.isSelected
    },
    handleShowDetail() {
      this.$emit('show-detail', this.product)
    },
    handleDelete(event) {
      event.stopPropagation()
      this.$emit('delete', this.product.id)
    },
    handleEdit(event) {
      event.stopPropagation()
      this.$emit('edit', this.product)
    },
    getPriceClass(price) {
      return price > 100 ? 'price-high' : 'price-low'
    },
    truncateDescription(description) {
      if (!description) return 'Aucune description'
      return description.length > 80 ? description.substring(0, 80) + '...' : description
    },
    handleImageError(event) {
      // Ne remplacer que si l'image n'a pas déjà été remplacée
      const currentSrc = event.target.src
      if (currentSrc !== this.defaultImage && !currentSrc.includes('placeholder')) {
        console.log('Erreur de chargement d\'image:', currentSrc)
        event.target.src = this.defaultImage
      }
    }
  }
}
</script>

<style scoped>
.product-card {
  background: var(--card);
  border: 2px solid var(--border);
  border-radius: 12px;
  padding: 20px;
  transition: all 0.3s ease;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  box-shadow: 0 2px 8px var(--shadow);
}

.product-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: var(--accent);
  transform: scaleX(0);
  transition: transform 0.3s ease;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px var(--shadow);
  border-color: var(--accent);
}

.product-card:hover::before {
  transform: scaleX(1);
}

.product-card.selected {
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.2);
}

.product-card.out-of-stock {
  opacity: 0.7;
  border-color: #ef4444;
}

.product-card.promo {
  border-color: #f59e0b;
}

.product-card.promo::before {
  background: linear-gradient(90deg, #f59e0b, #ef4444);
}

.product-image-container {
  position: relative;
  width: calc(100% + 40px);
  height: 200px;
  overflow: hidden;
  border-radius: 8px 8px 0 0;
  margin: -20px -20px 15px -20px;
  background: var(--bg);
}

.product-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
  display: block;
}

.product-card:hover .product-image {
  transform: scale(1.05);
}

.product-image-container .promo-label {
  position: absolute;
  top: 10px;
  right: 10px;
  margin-left: 0;
}

.product-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 15px;
}

.product-name {
  margin: 0;
  font-size: 1.3rem;
  color: var(--text);
  flex: 1;
}

.promo-label {
  background: linear-gradient(135deg, #f59e0b, #ef4444);
  color: white;
  padding: 4px 10px;
  border-radius: 12px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  margin-left: 10px;
}

.product-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.product-category {
  color: var(--accent);
  font-weight: 600;
  font-size: 0.9rem;
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.product-description {
  color: var(--muted);
  font-size: 0.95rem;
  line-height: 1.5;
  margin: 0;
  flex: 1;
}

.product-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid var(--border);
}

.product-price {
  font-size: 1.5rem;
  font-weight: 700;
}

.price-high {
  color: #ef4444;
}

.price-low {
  color: #10b981;
}

.product-stock {
  font-size: 0.9rem;
  color: var(--muted);
}

.product-stock.out-of-stock {
  color: #ef4444;
  font-weight: 700;
}

.product-actions {
  display: flex;
  gap: 8px;
  margin-top: 15px;
  padding-top: 15px;
  border-top: 1px solid var(--border);
  justify-content: center;
}

.btn-action {
  background: var(--bg);
  border: 2px solid var(--border);
  border-radius: 8px;
  padding: 8px 12px;
  cursor: pointer;
  font-size: 1.1rem;
  transition: all 0.2s ease;
  flex: 1;
}

.btn-action:hover {
  transform: scale(1.1);
}

.btn-detail:hover {
  background: #3b82f6;
  border-color: #3b82f6;
  color: white;
}

.btn-edit:hover {
  background: #f59e0b;
  border-color: #f59e0b;
  color: white;
}

.btn-delete:hover {
  background: #ef4444;
  border-color: #ef4444;
  color: white;
}

.action-icon {
  width: 20px;
  height: 20px;
  object-fit: contain;
  transition: filter 0.2s ease;
}

/* Responsive */
@media (max-width: 600px) {
  .product-card {
    padding: 15px;
  }
  
  .product-name {
    font-size: 1.1rem;
  }
  
  .product-footer {
    flex-direction: column;
    align-items: flex-start;
    gap: 10px;
  }
}
</style>

