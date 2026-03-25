<script setup>
import Button from "primevue/button";

function scrollToSection(id) {
  document.getElementById(id)?.scrollIntoView({ behavior: "smooth" });
}
</script>

<template>
  <header class="sticky top-0 bg-white z-999">
    <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
      <!-- Logo -->
      <div class="flex items-center gap-3">
        <div
          class="w-9 h-9 bg-cyan-500 rounded-lg flex items-center justify-center text-white font-bold logo"
        >
          F
        </div>
        <span class="font-semibold text-lg">FUSE</span>
      </div>

      <!-- Navigation -->
      <div class="flex items-center gap-6">
        <Button
          label="Products"
          text
          class="text-gray-500 hover:text-blue-600"
          @click="scrollToSection('features')"
        />

        <Button
          label="Clients"
          text
          class="text-gray-500 hover:text-blue-600"
          @click="scrollToSection('clients')"
        />

        <Button
          label="Contact"
          text
          class="text-gray-500 hover:text-blue-600"
          @click="scrollToSection('footer')"
        />

        <!-- CTA -->
        <Button
          label="Get Started"
          iconPos="right"
          class="bg-cyan-500 text-white px-5 py-2 rounded-full hover:bg-cyan-700 transition btn-shadow"
        />
      </div>
    </div>
  </header>
</template>
