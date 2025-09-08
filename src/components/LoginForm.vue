<script setup>
import BaseInput from './BaseInput.vue';
import BaseCheckbox from "./BaseCheckbox.vue"
import BaseButton from "./BaseButton.vue"
import ErrorMessages from './ErrorMessages.vue';
import { ref } from 'vue'

const email = ref('')
const password = ref('')
const acceptTerms = ref(false)
const errors = ref([])

const handleSubmit = () => {
  errors.value = []
  
  if(!email.value) errors.value.push("Email is required")
  else if(!email.value.includes('@')) errors.value.push("Email must be valid")

  if(!password.value) errors.value.push("Password is required")
  else if(password.value.length < 6) errors.value.push("Password must be at least 6 characters")

  if(!acceptTerms.value) errors.value.push("You must accept terms")

  if(errors.value.length === 0) {
    alert(`Login Successfull: ${email.value}`)
  }
}
</script>

<template>
  <form @submit.prevent="handleSubmit" class="login-form">
    <h2 class="form-title">Login Form</h2>

    <BaseInput type="text" v-model="email" placeholder="Enter email" />
    <BaseInput type="password" v-model="password" placeholder="Enter password" />
    <BaseCheckbox v-model="acceptTerms" label="I accept the Terms" />
    <ErrorMessages :errors="errors" />
    <BaseButton label="Login" type="submit" />
  </form>
</template>

<style scoped>
.login-form {
  width: 300px;
  margin: auto;
  padding: 20px 20px;
  border: 1px solid #ddd;
  border-radius: 10px;
  background-color: #fff;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.form-title {
  margin-bottom: 10px;
  text-align: center;
  font-size: 20px;
}
</style>