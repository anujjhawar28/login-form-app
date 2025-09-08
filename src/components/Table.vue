<script setup>
defineProps({
  headings: {
    type: Array,
    default: () => []
  },
  rows: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
<table>
  <tr>
    <th v-for="(heading, index) in headings" :key="index">{{heading}}</th>
  </tr>
  <tr v-for="(row, index) in rows" :key="index">
    <td v-for="(values, v_index) in row" :key="v_index">{{values}}</td>
  </tr>
</table>
</template>

<style scoped>

table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #dddddd;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
  background-color: #dddddd;
}
</style>