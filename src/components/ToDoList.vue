<script setup>
const items = [
  {
    no: 3,
    nama: "Naufal",
    done: true,
  },
  {
    no: 4,
    nama: "Harits",
    skill: "css",
    done: false,
  },
  {
    no: 5,
    nama: "Harits",
    skill: "css",
    done: false,
  },
  {
    no: 7,
    nama: "Prasetia",
    role: "Dosen",
    done: false,
  },
];
</script>

<template>
  <h1>To Do List</h1>
  <template v-for="item in items">
    <ul v-if="!item.done" :key="item.id">
      <li v-for="(value, key) in item">{{ key }}: {{ value }}</li>
    </ul>
  </template>
  <div>
    <h1 v-for="n in 10">Hello, {{ n }}</h1>
  </div>
</template>

<style scoped></style>
