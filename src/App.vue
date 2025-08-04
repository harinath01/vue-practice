<template>
  <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
  <div class="mx-auto max-w-3xl">
    <BasicCard>
    <h1 class="font-bold text-gray-900"> Hello world </h1>
    <Incrementer @onIncrement='onIncrement' />
    </BasicCard>
  </div>
</div>
</template>

<script lang="ts">
  import BasicCard from "./components/BasicCard.vue"
  import Incrementer from "./components/Incrementer.vue"

  export default {
     components: {
       Incrementer, BasicCard
     },

     methods: {
       onIncrement(count) {
         console.log(count);
       }
     }
  }
</script>

