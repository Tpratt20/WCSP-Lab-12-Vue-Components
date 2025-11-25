<!-- The job of this component is to be a form to get data from the user -->


<script setup>
// imports reactive data functionality
import { ref } from 'vue'

// calls defineEmits with an emit name as an argument, then stores this in a variable
const emit = defineEmits(['stats-entered'] )

const height = ref(0)

const weight = ref(0)

// function that's called when the calculate button is clicked. emits height and weight's value to App.vue
function statsEntered() {
  console.log(height.value)
  emit('stats-entered', height.value, weight.value)
}



</script>

<template>

<!-- HTML elements that use v-model to keep app updated with user input -->
  <h2>Enter your height and weight</h2>

  <label>Height in meters:</label>
  <input v-model="height">

  <br>

  <label>Weight in kilograms:</label>
  <input v-model="weight" >

  <br>

  <!-- calls statsEntered function when clicked -->
  <button v-on:click="statsEntered" >Calculate</button>

  

</template>

<style scoped>

</style>
