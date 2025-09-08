<script setup>
defineProps({
  type: {
    type: String,
    default: 'text'
  },
  checked: {
    type: Boolean,
  },
  placeholder: String
})

const model = defineModel({type: String})

const emit = defineEmits(['change'])
</script>

<template>
  <input class="base-input" :type="type" :checked="checked" @change="emit('change', $event)" :placeholder="placeholder" v-model="model" />
</template>

<style scoped>
.base-input{
  padding: 8px 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
  font-size: 14px;
}

.base-input:focus{
  border-color: blue;
  outline: none;
}
</style>
