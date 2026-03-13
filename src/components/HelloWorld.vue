<script setup>
import { ref } from 'vue'

defineProps({
  msg: String,
})

const count = ref(0)
</script>

<template>
  <div class="text-center">
    <h1 class="text-4xl font-bold text-gray-800 mb-4">{{ msg }}</h1>
    <div class="space-y-4">
      <button
        class="px-6 py-2 bg-blue-500 text-white rounded-lg hover:bg-blue-600 transition-colors"
        @click="count++"
      >
        Count is {{ count }}
      </button>
    </div>
  </div>
</template>
