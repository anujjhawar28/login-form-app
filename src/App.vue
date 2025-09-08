<script setup>
import LoginForm from './components/LoginForm.vue';
import Table from './components/Table.vue';
</script>

<template>
  <div class="app-container">
    <LoginForm />
  </div>
  <br/>
  <br/>
    <Table :headings="['Company', 'Contact', 'Country']" :rows="[['Alfreds Futterkists','Maria Anders', 'Germany']]" />
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #F6F6F6;
}
</style>