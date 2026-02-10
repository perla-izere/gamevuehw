<script setup>
import { ref, computed, onUpdated } from 'vue'

// search input
const search = ref('')

// product list
const products = ref([
  'Laptop',
  'Phone',
  'Headphones',
  'Keyboard',
  'Mouse',
  'Monitor',
  'Tablet'
])

// filtered products (live search)
const filteredProducts = computed(() => {
  return products.value.filter(product =>
    product.toLowerCase().includes(search.value.toLowerCase())
  )
})

// runs AFTER DOM updates
onUpdated(() => {
  console.log('Filtered results:', filteredProducts.value)

  const dropdown = document.querySelector('.results')
  if (dropdown) {
    console.log('Dropdown height:', dropdown.offsetHeight)
  }
})
</script>

<template>
  <div class="container">
    <h2>Live Search</h2>

    <input
      type="text"
      v-model="search"
      placeholder="Search product..."
    />

    <ul class="results">
      <li v-for="product in filteredProducts" :key="product">
        {{ product }}
      </li>
    </ul>
  </div>
</template>

<style>
.container {
  width: 300px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
}

input {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
}

.results {
  border: 1px solid #ccc;
  padding: 0;
}

li {
  list-style: none;
  padding: 6px;
  border-bottom: 1px solid #eee;
}
</style>
