<script setup>
defineProps({
  errors: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <ul v-if="errors.length" class="error-list">
    <li v-for="(error, key) in errors" :key="key"> {{error}} </li>
  </ul>
</template>

<style scoped>
.error-list {
  color: #FF4C4C;
  margin: 8px 0;
  padding: 0;
  list-style: none;
  font-size: 15px;
}
</style>