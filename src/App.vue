<script setup>
import LoginForm from "./components/LoginForm.vue";
import BaseTable from "./components/Table.vue";
</script>

<template>
  <div class="app-container">
    <LoginForm />

    <BaseTable
      :headings="['Company', 'Contact', 'Country']"
      :rows="[['Alfreds Futterkists', 'Maria Anders', 'Germany']]"
    />
  </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #f6f6f6;
}
</style>
