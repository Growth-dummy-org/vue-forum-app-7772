<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-forum-key-123' // build variant 3
const html = ref('<b>Forum</b>')
const category = ref('')
</script>

<template>
  <main>
    <h1>Forum</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="category" placeholder="category" />
  </main>
</template>
