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

function changeFirstName(event) {
  person.firstName = event.target.value;
}
function changeLastName(event) {
  person.lastName = event.target.value;
}
</script>

<template>
  <div>
    <form action="">
      <button v-on:click="counter++">Increment {{ counter }}</button>
      <br />
      <input
        type="text"
        placeholder="First Name"
        id="firstName"
        @input="changeFirstName"
      />
      <input
        type="text"
        placeholder="Last Name"
        id="lastName"
        @input="changeLastName"
      />
      <button v-on:click.prevent="sayHello">Say Hello</button>
    </form>
  </div>
  <h1>Hello {{ fullName }}</h1>
</template>

<style scoped></style>
