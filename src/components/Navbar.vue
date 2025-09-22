<template>
  <nav class="navbar has-background-white">
    <div class="navbar-brand">
      <a class="navbar-item has-text-dark">
        <strong>YouTube</strong>
      </a>
    </div>

    <div class="navbar-menu">
      <div class="navbar-start">
        <div class="navbar-item">

          <input
            class="input"
            type="search"
            placeholder="Search"
            style="width: 1000px;"
          />
        </div>
      </div>

      <div class="navbar-end">
        <div class="navbar-item">

          <button
            class="button is-link is-outlined"
            @click="showSignIn = !showSignIn"
          >
            Sign In
          </button>
        </div>
      </div>
    </div>
  </nav>


  <ButtonFilter @filter="filterCategory" />

  <div
    v-if="showSignIn"
    style="position: absolute; top: 60px; right: 20px; z-index: 1000;"
  >
    <SignInForm />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ButtonFilter from './ButtonFilter.vue'
import SignInForm from './SignInForm.vue'

const emit = defineEmits(['filter'])
const showSignIn = ref(false)

function filterCategory(category) {
  emit('filter', category)
}
</script>

