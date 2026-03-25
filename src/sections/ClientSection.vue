<script setup>
import { ref, onMounted } from "vue";
import danamon from "../assets/logo/danamon.png";
import hibank from "../assets/logo/hibank.png";

const clients = [
  {
    name: "Hibank",
    logo: hibank,
  },
  {
    name: "Maybank Indonesia",
    logo: "https://via.placeholder.com/40?text=M",
  },
  {
    name: "Bank Permata",
    logo: "https://via.placeholder.com/40?text=P",
  },
  {
    name: "Danamon",
    logo: danamon,
  },
  {
    name: "BNI",
    logo: "https://via.placeholder.com/40?text=B",
  },
  {
    name: "Mandiri",
    logo: "https://via.placeholder.com/40?text=MN",
  },
  {
    name: "OCBC NISP",
    logo: "https://via.placeholder.com/40?text=O",
  },
  {
    name: "BRI",
    logo: "https://via.placeholder.com/40?text=BR",
  },
];

// duplicate for infinite loop
const loopClients = [...clients, ...clients];

const translateX = ref(0);

onMounted(() => {
  setInterval(() => {
    translateX.value -= 0.5;

    if (Math.abs(translateX.value) >= 1000) {
      translateX.value = 0;
    }
  }, 20);
});
</script>

<template>
  <section class="py-24 bg-white overflow-hidden">
    <div class="max-w-6xl mx-auto px-6 text-center">
      <h2 class="text-3xl font-semibold text-gray-900 mb-6">
        Trusted by Industry Leaders
      </h2>

      <p class="text-gray-600 max-w-3xl mx-auto mb-16">
        We work with many leading organizations in the finance industry to bring
        them the very best of business process solution for various application.
        Our client's satisfaction is very important to us.
      </p>

      <div class="relative w-full overflow-hidden">
        <div
          class="flex gap-6 items-center"
          :style="{ transform: `translateX(${translateX}px)` }"
        >
          <div
            v-for="(client, i) in loopClients"
            :key="i"
            class="flex items-center gap-3 bg-gray-50 border border-gray-200 rounded-xl px-6 py-4 min-w-[220px]"
          >
            <!-- LOGO -->
            <img
              :src="client.logo"
              :alt="client.name"
              class="w-8 h-8 object-contain"
            />

            <!-- NAME -->
            <span class="font-medium text-gray-700 whitespace-nowrap">
              {{ client.name }}
            </span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
