<template>
  <div
    class="canvas bg-[radial-gradient(circle,#1e293b_1px,transparent_1px)] bg-[size:20px_20px]"
    @wheel="zoomCanvas"
    @mousedown="startPan"
    @mousemove="panCanvas"
    @mouseup="stopPan"
    @mouseleave="stopPan"
  >
    <svg viewBox="0 0 700 500">
      <defs>
        <marker
          id="arrow"
          markerWidth="10"
          markerHeight="10"
          refX="8"
          refY="3"
          orient="auto"
        >
          <path d="M0,0 L8,3 L0,6 Z" fill="#94a3b8" />
        </marker>
      </defs>

      <g :transform="transform">
        <!-- MAIN FLOW -->

        <line
          :x1="node('start').x"
          :y1="node('start').y + 30"
          :x2="node('step1').x"
          :y2="node('step1').y - 25"
          stroke="#94a3b8"
          stroke-width="2"
          marker-end="url(#arrow)"
        />

        <line
          :x1="node('step1').x"
          :y1="node('step1').y + 25"
          :x2="node('decision').x"
          :y2="node('decision').y - 40"
          stroke="#94a3b8"
          stroke-width="2"
          marker-end="url(#arrow)"
        />

        <!-- LEFT BRANCH -->

        <polyline
          :points="`
${node('decision').x},${node('decision').y + 40}
${node('decision').x},${node('decision').y + 70}
${node('no').x},${node('decision').y + 70}
${node('no').x},${node('no').y - 25}
`"
          fill="none"
          stroke="#94a3b8"
          stroke-width="2"
          marker-end="url(#arrow)"
        />

        <text
          :x="node('no').x + 20"
          :y="node('decision').y + 65"
          fill="#000000"
          font-size="12"
        >
          No
        </text>

        <!-- RIGHT BRANCH -->

        <polyline
          :points="`
${node('decision').x},${node('decision').y + 40}
${node('decision').x},${node('decision').y + 70}
${node('yes').x},${node('decision').y + 70}
${node('yes').x},${node('yes').y - 25}
`"
          fill="none"
          stroke="#94a3b8"
          stroke-width="2"
          marker-end="url(#arrow)"
        />

        <text
          :x="node('yes').x - 40"
          :y="node('decision').y + 65"
          fill="#000000"
          font-size="12"
        >
          Yes
        </text>

        <!-- NODES -->

        <g
          v-for="n in nodes"
          :key="n.id"
          @mousedown.stop="startNodeDrag(n)"
          class="node"
        >
          <circle
            v-if="n.type === 'start'"
            :cx="n.x"
            :cy="n.y"
            r="30"
            fill="#84cc16"
          />

          <rect
            v-if="n.type === 'process'"
            :x="n.x - 40"
            :y="n.y - 25"
            width="80"
            height="50"
            rx="6"
            fill="#06b6d4"
          />

          <polygon
            v-if="n.type === 'decision'"
            :points="diamond(n)"
            fill="#06b6d4"
          />

          <text
            :x="n.x"
            :y="n.y + 4"
            text-anchor="middle"
            fill="white"
            font-size="13"
          >
            {{ n.label }}
          </text>
        </g>
      </g>
    </svg>
  </div>
</template>

<script setup>
import { reactive, ref, computed } from "vue";

const scale = ref(1);
const offset = reactive({ x: 0, y: 0 });

const nodes = reactive([
  { id: "start", label: "Start", type: "start", x: 350, y: 80 },
  { id: "step1", label: "Process Data", type: "process", x: 350, y: 180 },
  { id: "decision", label: "Condition", type: "decision", x: 350, y: 300 },
  { id: "no", label: "Reject", type: "process", x: 200, y: 420 },
  { id: "yes", label: "Approve", type: "process", x: 500, y: 420 },
]);

function node(id) {
  return nodes.find((n) => n.id === id);
}

function diamond(n) {
  return `
${n.x},${n.y - 40}
${n.x + 60},${n.y}
${n.x},${n.y + 40}
${n.x - 60},${n.y}
`;
}

/* node drag */

let activeNode = null;

function startNodeDrag(n) {
  activeNode = n;
  window.addEventListener("mousemove", dragNode);
  window.addEventListener("mouseup", stopNodeDrag);
}

function dragNode(e) {
  if (!activeNode) return;
  activeNode.x += e.movementX / scale.value;
  activeNode.y += e.movementY / scale.value;
}

function stopNodeDrag() {
  activeNode = null;
  window.removeEventListener("mousemove", dragNode);
}

/* zoom */

function zoomCanvas(e) {
  e.preventDefault();
  scale.value += e.deltaY * -0.001;
  scale.value = Math.min(Math.max(0.5, scale.value), 2);
}

/* pan */

let panning = false;

function startPan(e) {
  if (e.target.tagName === "svg") panning = true;
}

function panCanvas(e) {
  if (!panning) return;
  offset.x += e.movementX;
  offset.y += e.movementY;
}

function stopPan() {
  panning = false;
}

const transform = computed(() => {
  return `translate(${offset.x},${offset.y}) scale(${scale.value})`;
});
</script>

<style scoped>
.canvas {
  width: 100%;
  height: 600px;
  overflow: hidden;
  cursor: grab;
  background-color: #edf6ff;
}

.node {
  cursor: move;
}
</style>
