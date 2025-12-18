<script setup>
import { ref } from "vue";

const score = ref(50);
</script>

<template>
  <h1>Score App</h1>
  <div v-show="score > 90">Score is {{ score }}</div>
  <div v-if="score > 90">Yay cool score {{ score }}</div>
  <div v-else-if="score > 70">Good Score {{ score }}</div>
  <div v-else>Bad Score {{ score }}</div>
</template>

<style scoped></style>
