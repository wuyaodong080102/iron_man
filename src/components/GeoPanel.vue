<template>
  <div 
    class="geo-panel border-box" 
    ref="panelRef"
    :style="{ top: top + 'px', left: left + 'px' }"
    @mousedown="startDrag"
  >
    <div class="panel-header">
      <span>GEO-INTELLIGENCE</span>
      <component :is="Move" class="drag-icon" />
    </div>
    <div class="map-display scanline-text">
      <component :is="Globe" class="globe-icon" />
      <div class="target-reticle"></div>
    </div>
    <div class="analysis-data">
      <div class="row">
        <span>REGION:</span>
        <span>NORTH AMERICA</span>
      </div>
      <div class="row">
        <span>THREAT:</span>
        <span class="safe">MINIMAL</span>
      </div>
      <div class="row">
        <span>POPULATION:</span>
        <span>{{ population }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Globe, Move } from 'lucide-vue-next';

const panelRef = ref(null);
const top = ref(100);
const left = ref(window.innerWidth - 320); // Initial position on the right
const isDragging = ref(false);
const offset = ref({ x: 0, y: 0 });
const population = ref(350000000);

let intervalId = null;

const startDrag = (e) => {
  isDragging.value = true;
  offset.value = {
    x: e.clientX - left.value,
    y: e.clientY - top.value
  };
  document.addEventListener('mousemove', onDrag);
  document.addEventListener('mouseup', stopDrag);
};

const onDrag = (e) => {
  if (!isDragging.value) return;
  left.value = e.clientX - offset.value.x;
  top.value = e.clientY - offset.value.y;
};

const stopDrag = () => {
  isDragging.value = false;
  document.removeEventListener('mousemove', onDrag);
  document.removeEventListener('mouseup', stopDrag);
};

onMounted(() => {
  intervalId = setInterval(() => {
    population.value += Math.floor(Math.random() * 10) - 3;
  }, 1000);
});

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<style scoped>
.geo-panel {
  position: absolute;
  width: 300px;
  padding: 10px;
  color: var(--hud-cyan);
  cursor: grab;
  user-select: none;
}

.geo-panel:active {
  cursor: grabbing;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--hud-cyan);
  padding-bottom: 5px;
  margin-bottom: 10px;
  font-weight: bold;
  letter-spacing: 1px;
}

.drag-icon {
  width: 16px;
  height: 16px;
  opacity: 0.7;
}

.map-display {
  height: 150px;
  background: rgba(0, 255, 255, 0.05);
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  overflow: hidden;
  border: 1px solid var(--hud-cyan-dim);
}

.globe-icon {
  width: 100px;
  height: 100px;
  opacity: 0.5;
  animation: pulse-globe 4s infinite alternate;
}

.target-reticle {
  position: absolute;
  width: 120px;
  height: 120px;
  border: 1px solid var(--hud-cyan);
  border-radius: 50%;
  animation: rotate-reticle 10s linear infinite;
}

.target-reticle::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 0;
  width: 100%;
  height: 1px;
  background: var(--hud-cyan);
}

.target-reticle::after {
  content: '';
  position: absolute;
  left: 50%;
  top: 0;
  height: 100%;
  width: 1px;
  background: var(--hud-cyan);
}

.analysis-data {
  margin-top: 10px;
  font-size: 0.8rem;
}

.row {
  display: flex;
  justify-content: space-between;
  margin-bottom: 5px;
}

.safe {
  color: #00ff00;
}

@keyframes pulse-globe {
  from { opacity: 0.3; transform: scale(0.9); }
  to { opacity: 0.6; transform: scale(1.1); }
}

@keyframes rotate-reticle {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
</style>
