<template>
  <p>{{msgPrefix}} :{{count}}</p>
 <button @click="increment()" type="button" class="rounded-sm bg-white px-2 py-1 text-sm font-semibold text-gray-900 shadow-xs ring-1 ring-gray-300 ring-inset hover:bg-gray-50">Incrementt</button>
</template> 

<script lang="ts">
  import { defineComponent } from "vue";

  export default defineComponent({
    emits: ['onIncrement'], 

    props: {
      msgPrefix: {type: String, default: "Default Counter"}
    },

    data() {
      return {
        count: 0
      }
    },

    methods: {
     increment() {
       this.count++;
       this.$emit('onIncrement', this.count)
     }
    }
  })
</script>
