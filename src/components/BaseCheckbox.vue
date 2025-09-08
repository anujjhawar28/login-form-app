<script setup>
import BaseInput from "./BaseInput.vue"
const props = defineProps({
  modelValue: Boolean,
  label: String
})

defineEmits(['update:modelValue'])
</script>

<template>
  <label class="base-checkbox">
    <BaseInput type="checkbox" :checked="modelValue" @change="$emit('update:modelValue', $event.target.checked)" />
    <span>{{ label }}</span>
  </label>
</template>

<style scoped>
.base-checkbox {
  display: flex;
  align-items: center;
  gap: 5px;
  font-size: 16px;
}
</style>
