<script setup>
import { computed, reactive, ref } from "vue";

const person = reactive({
  firstName: "",
  lastName: "",
});

const fullName = computed((oldName) => {
  console.log(`change old name  ${oldName}`);
  return `${person.firstName} ${person.lastName}`;
});

function sayHello() {
  person.firstName = document.getElementById("firstName").value;
  person.lastName = document.getElementById("lastName").value;
}
const counter = ref(0);
function increment() {
  console.log("increment called");
  counter.value++;
}
</script>

<template>
  <div>
    <button v-on:click="increment">Increment {{ counter }}</button>
    <br />
    <input type="text" placeholder="First Name" id="firstName" />
    <input type="text" placeholder="Last Name" id="lastName" />
    <button v-on:click="sayHello">Say Hello</button>
  </div>
  <h1>Hello {{ fullName }}</h1>
</template>

<style scoped></style>
