<template>
  <div class="min-h-screen bg-gray-50">
    <!-- Header -->
    <header class="bg-white shadow-sm border-b">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4">
        <div class="flex items-center justify-between">
          <button
            @click="router.push('/products')"
            class="flex items-center gap-2 text-gray-600 hover:text-primary transition-colors"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
            </svg>
            Back to Products
          </button>
        </div>
      </div>
    </header>

    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div class="bg-white rounded-xl shadow-sm border p-8">
        <div class="mb-8">
          <h1 class="text-3xl font-bold text-gray-900">Add New Product</h1>
          <p class="text-gray-600 mt-2">Fill in the details below to create a new product</p>
        </div>

        <!-- Error Message -->
        <div v-if="error" class="mb-6 p-4 bg-red-50 border border-red-200 rounded-lg">
          <p class="text-red-800 text-sm">{{ error }}</p>
        </div>

        <!-- Success Message -->
        <div v-if="success" class="mb-6 p-4 bg-green-50 border border-green-200 rounded-lg">
          <p class="text-green-800 text-sm">Product added successfully!</p>
        </div>

        <!-- Form -->
        <form @submit.prevent="handleSubmit" class="space-y-6">
          <div>
            <label for="title" class="block text-sm font-medium text-gray-700 mb-2">
              Product Title <span class="text-red-500">*</span>
            </label>
            <input
              id="title"
              v-model="formData.title"
              type="text"
              required
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
              placeholder="Enter product title"
            />
          </div>

          <div>
            <label for="description" class="block text-sm font-medium text-gray-700 mb-2">
              Description
            </label>
            <textarea
              id="description"
              v-model="formData.description"
              rows="4"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
              placeholder="Enter product description"
            ></textarea>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label for="category" class="block text-sm font-medium text-gray-700 mb-2">
                Category
              </label>
              <select
                id="category"
                v-model="formData.category"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
              >
                <option value="">Select category</option>
                <option value="beauty">Beauty</option>
                <option value="fragrances">Fragrances</option>
                <option value="furniture">Furniture</option>
                <option value="groceries">Groceries</option>
                <option value="home-decoration">Home Decoration</option>
                <option value="kitchen-accessories">Kitchen Accessories</option>
                <option value="laptops">Laptops</option>
                <option value="mens-shirts">Men's Shirts</option>
                <option value="mens-shoes">Men's Shoes</option>
                <option value="mens-watches">Men's Watches</option>
                <option value="mobile-accessories">Mobile Accessories</option>
                <option value="motorcycle">Motorcycle</option>
                <option value="skin-care">Skin Care</option>
                <option value="smartphones">Smartphones</option>
                <option value="sports-accessories">Sports Accessories</option>
                <option value="sunglasses">Sunglasses</option>
                <option value="tablets">Tablets</option>
                <option value="tops">Tops</option>
                <option value="vehicle">Vehicle</option>
                <option value="womens-bags">Women's Bags</option>
                <option value="womens-dresses">Women's Dresses</option>
                <option value="womens-jewellery">Women's Jewellery</option>
                <option value="womens-shoes">Women's Shoes</option>
                <option value="womens-watches">Women's Watches</option>
              </select>
            </div>

            <div>
              <label for="brand" class="block text-sm font-medium text-gray-700 mb-2">
                Brand
              </label>
              <input
                id="brand"
                v-model="formData.brand"
                type="text"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
                placeholder="Enter brand name"
              />
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label for="price" class="block text-sm font-medium text-gray-700 mb-2">
                Price ($) <span class="text-red-500">*</span>
              </label>
              <input
                id="price"
                v-model.number="formData.price"
                type="number"
                step="0.01"
                min="0"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
                placeholder="0.00"
              />
            </div>

            <div>
              <label for="stock" class="block text-sm font-medium text-gray-700 mb-2">
                Stock Quantity
              </label>
              <input
                id="stock"
                v-model.number="formData.stock"
                type="number"
                min="0"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
                placeholder="0"
              />
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
            <div>
              <label for="discountPercentage" class="block text-sm font-medium text-gray-700 mb-2">
                Discount Percentage (%)
              </label>
              <input
                id="discountPercentage"
                v-model.number="formData.discountPercentage"
                type="number"
                step="0.01"
                min="0"
                max="100"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
                placeholder="0"
              />
            </div>

            <div>
              <label for="rating" class="block text-sm font-medium text-gray-700 mb-2">
                Rating (0-5)
              </label>
              <input
                id="rating"
                v-model.number="formData.rating"
                type="number"
                step="0.1"
                min="0"
                max="5"
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
                placeholder="0.0"
              />
            </div>
          </div>

          <div>
            <label for="thumbnail" class="block text-sm font-medium text-gray-700 mb-2">
              Thumbnail URL
            </label>
            <input
              id="thumbnail"
              v-model="formData.thumbnail"
              type="url"
              class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary focus:border-transparent"
              placeholder="https://example.com/image.jpg"
            />
            <p class="mt-2 text-sm text-gray-500">Enter a valid image URL</p>
          </div>

          <!-- Thumbnail Preview -->
          <div v-if="formData.thumbnail" class="border rounded-lg p-4">
            <p class="text-sm font-medium text-gray-700 mb-2">Thumbnail Preview:</p>
            <img
              :src="formData.thumbnail"
              alt="Thumbnail preview"
              class="w-32 h-32 object-cover rounded-lg"
              @error="handleImageError"
            />
          </div>

          <!-- Form Actions -->
          <div class="flex gap-4 pt-6 border-t">
            <button
              type="button"
              @click="router.push('/products')"
              class="flex-1 px-6 py-3 border border-gray-300 text-gray-700 rounded-lg font-semibold hover:bg-gray-50 transition-colors"
            >
              Cancel
            </button>
            <button
              type="submit"
              :disabled="loading"
              class="flex-1 px-6 py-3 bg-primary text-white rounded-lg font-semibold hover:bg-blue-900 transition-colors disabled:opacity-50 disabled:cursor-not-allowed flex items-center justify-center gap-2"
            >
              <svg v-if="loading" class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
              </svg>
              <span>{{ loading ? 'Adding Product...' : 'Add Product' }}</span>
            </button>
          </div>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { useProductsStore } from '@/stores/products'

const router = useRouter()
const productsStore = useProductsStore()

const loading = ref(false)
const error = ref('')
const success = ref(false)

const formData = reactive({
  title: '',
  description: '',
  category: '',
  brand: '',
  price: 0,
  stock: 0,
  discountPercentage: 0,
  rating: 0,
  thumbnail: ''
})

const handleImageError = () => {
  error.value = 'Invalid image URL'
}

const handleSubmit = async () => {
  loading.value = true
  error.value = ''
  success.value = false

  // Validation
  if (!formData.title.trim()) {
    error.value = 'Product title is required'
    loading.value = false
    return
  }

  if (formData.price <= 0) {
    error.value = 'Price must be greater than 0'
    loading.value = false
    return
  }

  try {
    const result = await productsStore.addProduct({
      title: formData.title,
      description: formData.description,
      category: formData.category || 'general',
      brand: formData.brand || 'Generic',
      price: formData.price,
      stock: formData.stock || 0,
      discountPercentage: formData.discountPercentage || 0,
      rating: formData.rating || 0,
      thumbnail: formData.thumbnail || 'https://via.placeholder.com/200'
    })

    loading.value = false

    if (result.success) {
      success.value = true
      setTimeout(() => {
        router.push('/products')
      }, 1500)
    } else {
      error.value = result.error || 'Failed to add product'
    }
  } catch (err) {
    loading.value = false
    error.value = 'An error occurred while adding the product'
    console.error('Error:', err)
  }
}
</script>