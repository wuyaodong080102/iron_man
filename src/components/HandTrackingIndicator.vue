<template>
  <div class="hand-tracking border-box">
    <div class="icon-container">
      <component :is="Hand" class="hand-icon" />
      <div class="scan-ring"></div>
    </div>
    <div class="status-text">
      <span class="label">MANIPULATORS</span>
      <span class="value blink">SEARCHING...</span>
    </div>
    <div class="coordinates">
      <div>X: {{ x }}</div>
      <div>Y: {{ y }}</div>
      <div>Z: {{ z }}</div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import { Hand } from 'lucide-vue-next';

const x = ref(0);
const y = ref(0);
const z = ref(0);
let intervalId = null;

onMounted(() => {
  intervalId = setInterval(() => {
    x.value = (Math.random() * 100).toFixed(2);
    y.value = (Math.random() * 100).toFixed(2);
    z.value = (Math.random() * 100).toFixed(2);
  }, 100);
});

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<style scoped>
.hand-tracking {
  position: absolute;
  bottom: 20px;
  left: 20px;
  padding: 15px;
  display: flex;
  align-items: center;
  gap: 15px;
  color: var(--hud-cyan);
}

.icon-container {
  position: relative;
  width: 50px;
  height: 50px;
  display: flex;
  justify-content: center;
  align-items: center;
}

.hand-icon {
  width: 30px;
  height: 30px;
  color: var(--hud-cyan);
  opacity: 0.8;
}

.scan-ring {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: 2px dashed var(--hud-cyan);
  border-radius: 50%;
  animation: spin 4s linear infinite;
}

.status-text {
  display: flex;
  flex-direction: column;
}

.label {
  font-size: 0.7rem;
  opacity: 0.7;
}

.value {
  font-weight: bold;
}

.blink {
  animation: blink 1s infinite;
}

.coordinates {
  font-size: 0.7rem;
  font-family: monospace;
  opacity: 0.6;
  border-left: 1px solid var(--hud-cyan);
  padding-left: 10px;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
</style>
