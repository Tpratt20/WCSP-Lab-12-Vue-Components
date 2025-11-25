<script setup>
// Connects App.vue to BodyMassIndexForm.vue
import BodyMassIndexForm from './components/BodyMassIndexForm.vue'

// imports reactive data functionality
import { ref } from 'vue'

// placeholder variable that will be changed by calculateBMI
const usersBmi = ref(0)

// A function that is called when BodyMassIndexForm.vue emits stats-entered. uses height and weight arguments from BodyMassIndexForm.vue's emit to calculate the users BMI and assign it to usersBmi
function calculateBMI(height, weight) {


// formula to calculate bmi from weight and height
const bmi = weight / ( height * height )
usersBmi.value = bmi

}


</script>


<template>
  
<h1>Body Mass Index Calculator</h1>

 <!-- Instructs App.vue to call calculateBMI when BodyMassIndexForm.vue emits stats-entered -->
<BodyMassIndexForm v-on:stats-entered="calculateBMI"/>

<!-- conditional HTML elements the show based on the contents of usersBmi. First paragraph uses Vue templates to display usersBmi -->
<p v-if="usersBmi">Your BMI is: {{ usersBmi }}</p>
<p v-else>Enter data and press calculate</p>

</template>

<style scoped>

</style>
