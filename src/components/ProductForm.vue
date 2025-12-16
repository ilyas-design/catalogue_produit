<template>
  <div class="form-overlay" @click="handleCancel">
    <div class="form-container" @click.stop>
      <div class="form-header">
        <h3>{{ isEditing ? 'Modifier le produit' : 'Ajouter un produit' }}</h3>
        <button class="form-close" @click="handleCancel">
          <svg class="close-icon" width="16" height="16" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M12 4L4 12M4 4L12 12" stroke="currentColor" stroke-width="2" stroke-linecap="round"/>
          </svg>
        </button>
      </div>
      
      <form @submit.prevent="handleSubmit" class="product-form">
        <div class="form-group">
          <label for="name">Nom du produit *</label>
          <input 
            type="text" 
            id="name"
            v-model="formData.name" 
            required
            class="form-input"
            :class="{ 'error': errors.name }"
          />
          <span v-if="errors.name" class="error-message">{{ errors.name }}</span>
        </div>

        <div class="form-group">
          <label for="category">Catégorie *</label>
          <select 
            id="category"
            v-model="formData.category" 
            required
            class="form-input"
            :class="{ 'error': errors.category }"
          >
            <option value="">Sélectionner une catégorie</option>
            <option value="Électronique">Électronique</option>
            <option value="Mobilier">Mobilier</option>
            <option value="Livres">Livres</option>
            <option value="Électroménager">Électroménager</option>
            <option value="Vêtements">Vêtements</option>
            <option value="Autre">Autre</option>
          </select>
          <span v-if="errors.category" class="error-message">{{ errors.category }}</span>
        </div>

        <div class="form-row">
          <div class="form-group">
            <label for="price">Prix (€) *</label>
            <input 
              type="number" 
              id="price"
              v-model.number="formData.price" 
              required
              min="0"
              step="0.01"
              class="form-input"
              :class="{ 'error': errors.price }"
            />
            <span v-if="errors.price" class="error-message">{{ errors.price }}</span>
          </div>

          <div class="form-group">
            <label for="stock">Stock *</label>
            <input 
              type="number" 
              id="stock"
              v-model.number="formData.stock" 
              required
              min="0"
              class="form-input"
              :class="{ 'error': errors.stock }"
            />
            <span v-if="errors.stock" class="error-message">{{ errors.stock }}</span>
          </div>
        </div>

        <div class="form-group">
          <label for="image">URL de l'image</label>
          <input 
            type="url" 
            id="image"
            v-model="formData.image" 
            class="form-input"
            placeholder="https://exemple.com/image.jpg"
          />
        </div>

        <div class="form-group">
          <label for="description">Description</label>
          <textarea 
            id="description"
            v-model="formData.description" 
            rows="4"
            class="form-input form-textarea"
            placeholder="Décrivez le produit..."
          ></textarea>
        </div>

        <div class="form-group form-checkbox">
          <label>
            <input 
              type="checkbox" 
              v-model="formData.promo"
            />
            <span>Produit en promotion</span>
          </label>
        </div>

        <div class="form-actions">
          <button type="button" @click="handleCancel" class="btn-cancel">
            Annuler
          </button>
          <button type="submit" class="btn-submit">
            {{ isEditing ? 'Modifier' : 'Ajouter' }}
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductForm',
  props: {
    product: {
      type: Object,
      default: null
    }
  },
  emits: ['save', 'cancel'],
  data() {
    return {
      formData: {
        name: '',
        category: '',
        price: 0,
        stock: 0,
        description: '',
        image: '',
        promo: false
      },
      errors: {}
    }
  },
  computed: {
    isEditing() {
      return !!this.product?.id
    }
  },
  mounted() {
    if (this.product) {
      this.formData = { ...this.product }
    }
  },
  methods: {
    validateForm() {
      this.errors = {}
      let isValid = true

      if (!this.formData.name || this.formData.name.trim().length < 2) {
        this.errors.name = 'Le nom doit contenir au moins 2 caractères'
        isValid = false
      }

      if (!this.formData.category) {
        this.errors.category = 'Veuillez sélectionner une catégorie'
        isValid = false
      }

      if (this.formData.price < 0) {
        this.errors.price = 'Le prix doit être positif'
        isValid = false
      }

      if (this.formData.stock < 0) {
        this.errors.stock = 'Le stock doit être positif'
        isValid = false
      }

      return isValid
    },
    handleSubmit() {
      if (this.validateForm()) {
        const productToSave = {
          ...this.formData,
          id: this.product?.id || null
        }
        this.$emit('save', productToSave)
      }
    },
    handleCancel() {
      this.$emit('cancel')
    }
  }
}
</script>

<style scoped>
.form-overlay {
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

.form-container {
  background: var(--card);
  border-radius: 12px;
  padding: 0;
  max-width: 600px;
  width: 90%;
  max-height: 90vh;
  overflow-y: auto;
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

.form-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 30px;
  border-bottom: 2px solid var(--border);
}

.form-header h3 {
  margin: 0;
  color: var(--text);
  font-size: 1.5rem;
}

.form-close {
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

.form-close:hover {
  background: var(--accent);
  color: white;
  transform: rotate(90deg);
}

.product-form {
  padding: 30px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  margin-bottom: 8px;
  color: var(--text);
  font-weight: 600;
  font-size: 0.95rem;
}

.form-input {
  width: 100%;
  padding: 12px 15px;
  border: 2px solid var(--border);
  border-radius: 8px;
  font-size: 1rem;
  background: var(--bg);
  color: var(--text);
  transition: all 0.2s ease;
  font-family: inherit;
}

.form-input:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.1);
}

.form-input.error {
  border-color: #ef4444;
}

.form-input.error:focus {
  box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.1);
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 15px;
}

.form-checkbox {
  display: flex;
  align-items: center;
}

.form-checkbox label {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  margin: 0;
}

.form-checkbox input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: var(--accent);
}

.error-message {
  display: block;
  color: #ef4444;
  font-size: 0.85rem;
  margin-top: 5px;
}

.form-actions {
  display: flex;
  gap: 15px;
  justify-content: flex-end;
  margin-top: 30px;
  padding-top: 20px;
  border-top: 2px solid var(--border);
}

.btn-cancel,
.btn-submit {
  padding: 12px 24px;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.btn-cancel {
  background: var(--bg);
  color: var(--text);
  border: 2px solid var(--border);
}

.btn-cancel:hover {
  background: var(--border);
}

.btn-submit {
  background: var(--accent);
  color: white;
}

.btn-submit:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(99, 102, 241, 0.3);
}

@media (max-width: 600px) {
  .form-container {
    width: 95%;
    max-height: 95vh;
  }
  
  .form-header,
  .product-form {
    padding: 20px;
  }
  
  .form-row {
    grid-template-columns: 1fr;
  }
  
  .form-actions {
    flex-direction: column-reverse;
  }
  
  .btn-cancel,
  .btn-submit {
    width: 100%;
  }
}
</style>

