<script setup>
import FeatureCard from "../components/FeatureCard.vue";

const features = [
  {
    icon: "pi pi-database",
    title: "Data Administration",
    description:
      "Centralized master data management from various database system. Support Checker, Maker, Master Detail, Audit Trail, and Upload Data using Excel.",
  },
  {
    icon: "pi pi-shield",
    title: "Account & Access Management",
    description:
      "Centralized Account Management (User, Role, & Authority Access).",
  },
  {
    icon: "pi pi-map",
    title: "Navigation & Content Management",
    description:
      "Build application navigation such as menus, tabs & their content using built-in navigation and content management module. All navigation authority access built using this module can be maintained, and its access will align with our business process management module. Content that created will inherit framework to easily manipulate data.",
    examples: [
      "Loan Origination System (Credit Card, Consumer, Micro, SME)",
      "Budget Management (Budget Control, Request & Realization)",
      "Document Management System",
    ],
  },
  {
    icon: "pi pi-share-alt",
    title: "Business Process Management",
    description:
      "Create business process workflow for any application installed in FUSE with interactive Flow Chart GUI. Conditional branching will use Data Dictionary which has been defined. Data Dictionary can be either Variable or Function → Data Mining from various database system.",
  },
  {
    icon: "pi pi-sitemap",
    title: "Decision Support Module",
    description:
      "Create various type of complex Decision Engine, examples: Scoring, Policy, etc. Decision comparison will use Data Dictionary which has been defined.",
  },
  {
    icon: "pi pi-chart-bar",
    title: "Reporting Module",
    description:
      "Create reporting with interactive GUI. Reporting data can be defined using Query, OLAP, or Data Dictionary. Reporting can be generated using scheduler and sent via email.",
  },
];
</script>

<template>
  <section id="features" class="bg-gray-50 py-24">
    <div class="max-w-7xl mx-auto px-6">
      <!-- Section Label -->
      <div class="mb-6">
        <span
          class="inline-block px-3 py-1 text-xs font-bold tracking-wide rounded-full bg-blue-50 text-cyan-500 border border-blue-100 mb-2"
        >
          FUSE IS ALL-IN-ONE SOLUTION
        </span>
      </div>

      <!-- Title -->
      <h2
        class="text-4xl md:text-5xl font-bold text-gray-900 leading-tight mb-2"
      >
        It can houses all your application at once.
      </h2>

      <!-- Subtitle -->
      <p class="text-lg text-gray-500 leading-relaxed max-w-2xl mb-10">
        Application that build under FUSE will no longer need to build their
        own:
      </p>

      <!-- Feature Grid -->
      <div class="grid gap-10 md:grid-cols-2 lg:grid-cols-3">
        <FeatureCard
          v-for="(feature, index) in features"
          :key="index"
          v-bind="feature"
        />
      </div>

      <!-- Footer text -->
      <p class="text-center text-gray-400 mt-20 text-sm">
        FUSE already takes care of all these features for you.
      </p>
    </div>
  </section>
</template>
