<script setup>
console.info("Hello Vue");

const hello = "<h1>Hello Vue!</h1>";
const data = { id: "hello", class: "hello" };
const buttonDisabled = true;
function helloWorld() {
  return "Hello WOrld";
}
</script>

<template>
  <h1 v-bind="data">{{ hello.toUpperCase() }}</h1>
  <h2>{{ 100 * 200 }}</h2>
  <h2>{{ helloWorld() }}</h2>
  <div v-html="hello" :class="data.class"></div>

  <button :disabled="buttonDisabled">This is Button</button>
</template>

<style scoped>
.hello {
  color: green;
}
</style>
