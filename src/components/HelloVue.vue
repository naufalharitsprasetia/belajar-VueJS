<script setup>
console.info("Hello Vue");

const hello = "<h1>Hello Vue!</h1>";
const classHello = "hello";
const id = "hello";
</script>

<template>
  <h1 :id v-bind:class="classHello">{{ hello }}</h1>
  <div v-html="hello" v-bind:class="classHello"></div>
</template>

<style scoped>
.hello {
  color: green;
}
</style>
