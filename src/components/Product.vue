<template>
  <label for="productId">
    Product ID:
    <select name="productId" id="productId" v-model="productId">
      <option value=""></option>
      <option value="product1">Product 1</option>
      <option value="product2">Product 2</option>
      <option value="product3">Product 3</option>
    </select>
  </label>
  <div v-if="product">
    <h1>Product</h1>
    <p>Id: {{ product.id }}</p>
    <p>Name: {{ product.name }}</p>
    <p>Price: {{ product.price }}</p>
  </div>
</template>

<script setup>
import { onWatcherCleanup, ref, watchEffect } from "vue";

const productId = ref("product1");
const product = ref(null);
watchEffect(async (newVal, oldVal) => {
  onWatcherCleanup(() => {
    console.log("clean up");
  });
  console.log("watch called");
  if (newVal) {
    const response = await fetch(`/${productId.value}.json`);
    product.value = await response.json();
  } else {
    product.value = null;
  }
});
</script>

<style scoped></style>
