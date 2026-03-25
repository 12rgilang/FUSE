<script setup>
import Button from "primevue/button";
import WorkflowDemo from "../components/WorkflowDemo.vue";
import WorkflowDiagram from "../components/WorkflowDiagram.vue";
</script>

<template>
  <section id="home" class="bg-gray-50 min-h-screen flex items-center">
    <div
      class="max-w-7xl mx-auto px-6 grid lg:grid-cols-2 gap-12 items-center w-full"
    >
      <!-- LEFT CONTENT -->
      <div>
        <!-- Badge -->
        <div
          class="inline-flex items-center gap-2 px-4 py-1.5 bg-blue-50 text-cyan-500 border border-blue-100 rounded-full text-xs font-semibold tracking-wide w-fit mb-6"
        >
          <i class="pi pi-database text-xs"></i>
          ALL-IN-ONE PLATFORM
        </div>

        <!-- Heading -->
        <h1
          class="text-6xl md:text-6xl lg:text-7xl font-extrabold text-gray-900 leading-[1.05] tracking-tight mb-8"
        >
          The All-In-One
          <br />
          <span class="text-cyan-500">Intelligence</span>
          Platform
        </h1>

        <!-- Description -->
        <p class="text-gray-500 text-lg leading-relaxed max-w-lg mb-8">
          Introducing FUSE. The new software with Intelligence built by people
          who understand what it takes to run successful practices.
        </p>

        <!-- CTA Buttons -->
        <div class="flex gap-4">
          <Button
            label="Explore Products"
            iconPos="right"
            class="bg-cyan-500 text-white px-5 py-2 rounded-full hover:bg-cyan-700 transition btn-shadow"
          />

          <Button label="Our Clients" outlined class="rounded-full px-6" />
        </div>
      </div>

      <!-- RIGHT IMAGE -->
      <div class="relative">
        <!-- <div class="rounded-2xl overflow-hidden shadow-lg">
          <img
            src="https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe"
            class="w-full h-[420px] object-cover"
          />
        </div> -->
        <!-- <WorkflowDemo /> -->
        <WorkflowDiagram />
        <!-- Floating Stats -->
        <div
          class="absolute bottom-8 left-1/2 -translate-x-1/2 bg-white/90 backdrop-blur px-12 py-7 rounded-xl shadow flex gap-16 text-center"
        >
          <div>
            <p class="text-xl font-bold text-gray-900">Infinite</p>
            <p class="text-sm text-gray-500">Workflows</p>
          </div>

          <div>
            <p class="text-xl font-bold text-gray-900">50+</p>
            <p class="text-sm text-gray-500">Clients</p>
          </div>

          <div>
            <p class="text-xl font-bold text-blue-500">Flexible</p>
            <p class="text-sm text-gray-500">Integrations</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
