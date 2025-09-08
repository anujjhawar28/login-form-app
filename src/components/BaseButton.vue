<script setup>
defineProps({
  type: {
    type: String,
    default: "button"
  },
  label: {
    type: String,
    required: true
  }
})
</script>

<template>
  <button v-if="label" class="base-button" :type="type"> {{label}} </button>
</template>


<style scoped>
.base-button {
  background: #4364A6;
  color: white;
  border: none;
  padding: 14px;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.2s ease;
}

.base-button:hover {
  background-color: #304877;
}
</style>