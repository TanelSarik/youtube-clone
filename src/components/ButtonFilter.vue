<template>
  <div class="buttons are-small mb-4 ">
    <button 
      v-for="category in categories" 
      :key="category.name" 
      class="button is-outlined text-center"
      :class="category.color"
      @click="$emit('filter', category.name)"
    >
     
      <span>{{ category.name }}</span>
    </button>
  </div>
</template>

<script setup>
const categories = [
  { name: "All",  color: "is-dark" },
  { name: "Music",  color: "is-dark" },
  { name: "Gaming",  color: "is-dark" },
  { name: "Live",  color: "is-dark" },
  { name: "Comedy",  color: "is-dark" }
]
</script>