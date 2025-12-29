<template>
  <h1>Contact Us</h1>
  <form>
    <div>
      <label for="name"
        >Name <input type="text" id="name" v-model="contact.name"
      /></label>
    </div>
    <div>
      <label for="email"
        >Email <input type="email" id="email" v-model="contact.email"
      /></label>
    </div>
    <div>
      <label for="age"
        >Age
        <input type="number" id="age" v-model="contact.age" />
      </label>
    </div>
    <div>
      <label for="type"
        >Type
        <select name="type" id="type" v-model="contact.type">
          <option value="Regular">Regular</option>
          <option value="VIP">VIP</option>
        </select>
      </label>
    </div>
    <div>
      <label for="complain"
        >Complain
        <input type="checkbox" id="complain" v-model="contact.complain" />
      </label>
    </div>
    <div>
      <label for="message"
        >Message
        <textarea
          id="message"
          name="message"
          v-model="contact.message"
        ></textarea>
      </label>
    </div>
  </form>
  <hr />
  <h1>Preview</h1>

  <div class="">
    <p>Name: {{ contact.name }}</p>
    <p>Email: {{ contact.email }}</p>
    <p>Age: {{ contact.age }}</p>
    <p>Complain: {{ contact.complain }}</p>
    <p>Type: {{ contact.type }}</p>
    <p>Message: {{ contact.message }}</p>
  </div>
</template>

<script setup>
import { ref } from "vue";

const contact = ref({
  name: "",
  email: "",
  age: 0,
  type: "Regular",
  complain: false,
  message: "",
});
</script>

<style scoped></style>
