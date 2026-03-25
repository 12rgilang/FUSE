<script setup>
import { ref } from "vue";

const nodes = ref([
  { id: "start", label: "Start", type: "start", x: 260, y: 40, w: 110, h: 44 },
  {
    id: "process",
    label: "Process Data",
    type: "process",
    x: 240,
    y: 140,
    w: 150,
    h: 44,
  },
  {
    id: "decision",
    label: "Decision",
    type: "decision",
    x: 260,
    y: 240,
    w: 80,
    h: 80,
  },

  {
    id: "approve",
    label: "Approve",
    type: "process",
    x: 120,
    y: 380,
    w: 130,
    h: 44,
  },
  {
    id: "reject",
    label: "Reject",
    type: "process",
    x: 380,
    y: 380,
    w: 130,
    h: 44,
  },
]);
const edges = ref([
  { from: "start", to: "process" },
  { from: "process", to: "decision" },
  { from: "decision", to: "approve", label: "Yes" },
  { from: "decision", to: "reject", label: "No" },
]);

let dragging = null;
let offsetX = 0;
let offsetY = 0;

const scale = ref(1);

function getNode(id) {
  return nodes.value.find((n) => n.id === id);
}

function startDrag(e, node) {
  dragging = node;
  offsetX = e.clientX - node.x;
  offsetY = e.clientY - node.y;
}

function drag(e) {
  if (!dragging) return;
  dragging.x = e.clientX - offsetX;
  dragging.y = e.clientY - offsetY;
}

function stopDrag() {
  dragging = null;
}

function zoom(e) {
  if (e.deltaY < 0) {
    scale.value += 0.1;
  } else {
    scale.value -= 0.1;
  }

  scale.value = Math.min(Math.max(scale.value, 0.5), 2);
}

function centerX(node) {
  return node.x + node.w / 2;
}

function top(node) {
  return node.y;
}

function bottom(node) {
  return node.y + node.h;
}
</script>

<template>
  <div
    class="relative w-full h-[420px] bg-[radial-gradient(circle,#1e293b_1px,transparent_1px)] bg-[size:25px_25px] rounded-2xl border border-slate-700 shadow-xl overflow-hidden"
    @mousemove="drag"
    @mouseup="stopDrag"
    @wheel.prevent="zoom"
  >
    <div
      class="absolute inset-0 origin-top-left transition-transform"
      :style="{ transform: `scale(${scale})` }"
    >
      <!-- connectors -->
      <svg class="absolute inset-0 w-full h-full pointer-events-none">
        <defs>
          <marker
            id="arrow"
            markerWidth="10"
            markerHeight="10"
            refX="10"
            refY="3"
            orient="auto"
          >
            <path d="M0,0 L10,3 L0,6 Z" fill="#94a3b8" />
          </marker>
        </defs>

        <g v-for="(edge, i) in edges" :key="i">
          <line
            :x1="centerX(getNode(edge.from))"
            :y1="bottom(getNode(edge.from))"
            :x2="centerX(getNode(edge.to))"
            :y2="top(getNode(edge.to))"
            stroke="#64748b"
            stroke-width="2"
            marker-end="url(#arrow)"
          />
          <line
            v-if="edge.from === 'decision'"
            :x1="centerX(getNode(edge.from))"
            :y1="bottom(getNode(edge.from))"
            :x2="centerX(getNode(edge.to))"
            :y2="top(getNode(edge.to))"
            stroke="#64748b"
            stroke-width="2"
            marker-end="url(#arrow)"
          />

          <line
            v-else
            :x1="centerX(getNode(edge.from))"
            :y1="bottom(getNode(edge.from))"
            :x2="centerX(getNode(edge.to))"
            :y2="top(getNode(edge.to))"
            stroke="#64748b"
            stroke-width="2"
            marker-end="url(#arrow)"
          />

          <text
            v-if="edge.label"
            :x="(getNode(edge.from).x + getNode(edge.to).x) / 2"
            :y="(getNode(edge.from).y + getNode(edge.to).y) / 2 - 6"
            class="fill-black-400 text-xs"
          >
            {{ edge.label }}
          </text>
        </g>
      </svg>

      <!-- nodes -->
      <div
        v-for="node in nodes"
        :key="node.id"
        class="absolute flex items-center justify-center text-sm font-semibold cursor-move select-none"
        :style="{
          left: node.x + 'px',
          top: node.y + 'px',
          width: node.w + 'px',
          height: node.h + 'px',
        }"
        @mousedown="startDrag($event, node)"
      >
        <!-- Start -->
        <div
          v-if="node.type === 'start'"
          class="w-full h-full rounded-full bg-green-500 text-white flex items-center justify-center shadow"
        >
          {{ node.label }}
        </div>

        <!-- Decision -->
        <div
          v-else-if="node.type === 'decision'"
          class="w-full h-full bg-yellow-400 text-black flex items-center justify-center shadow"
          style="transform: rotate(45deg)"
        >
          <span style="transform: rotate(-45deg)">
            {{ node.label }}
          </span>
        </div>

        <!-- Process -->
        <div
          v-else
          class="w-full h-full rounded-lg bg-white border border-slate-300 shadow flex items-center justify-center"
        >
          {{ node.label }}
        </div>
      </div>
    </div>
  </div>
</template>
