<script setup>
import Card from "primevue/card";

defineProps({
  icon: String,
  title: String,
  description: String,
  examples: Array,
});
</script>

<template>
  <Card
    class="group h-full rounded-2xl border border-gray-100 bg-white shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300"
  >
    <template #content>
      <div class="flex flex-col gap-5 mx-10 my-10">
        <!-- Icon -->
        <div
          class="w-12 h-12 rounded-xl bg-blue-50 flex items-center justify-center transition-colors duration-300 group-hover:bg-cyan-500"
        >
          <i
            :class="icon + ' text-lg'"
            class="text-blue-500 text-lg transition-colors duration-300 group-hover:text-white"
          ></i>
        </div>

        <!-- Title -->
        <h3 class="text-xl font-semibold text-gray-900 tracking-tight">
          {{ title }}
        </h3>

        <!-- Description -->
        <p class="text-gray-500 text-sm leading-relaxed">
          {{ description }}
        </p>

        <!-- Optional examples -->
        <div
          v-if="examples"
          class="pt-4 mt-2 border-t border-gray-100 text-sm text-gray-600"
        >
          <p class="text-xs font-semibold tracking-wider text-gray-400 mb-2">
            BUILT EXAMPLES
          </p>
          <ul class="list-disc ml-5 space-y-1 text-gray-500">
            <li v-for="(item, i) in examples" :key="i">
              {{ item }}
            </li>
          </ul>
        </div>
      </div>
    </template>
  </Card>
</template>
