<template>
  <div class="jarvis-header">
    <div class="title-group">
      <h1 class="glow-text">J.A.R.V.I.S</h1>
      <div class="subtitle">JUST A RATHER VERY INTELLIGENT SYSTEM</div>
    </div>
    <div class="clock-container border-box">
      <div class="time">{{ currentTime }}</div>
      <div class="pulse-circle"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const currentTime = ref('');
let timerId = null;

const updateTime = () => {
  const now = new Date();
  currentTime.value = now.toLocaleTimeString('en-US', { hour12: false });
};

onMounted(() => {
  updateTime();
  timerId = setInterval(updateTime, 1000);
});

onUnmounted(() => {
  if (timerId) clearInterval(timerId);
});
</script>

<style scoped>
.jarvis-header {
  position: absolute;
  top: 20px;
  right: 20px;
  text-align: right;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.title-group {
  margin-bottom: 10px;
}

h1 {
  margin: 0;
  font-size: 3rem;
  letter-spacing: 5px;
  line-height: 1;
}

.subtitle {
  font-size: 0.6rem;
  letter-spacing: 3px;
  opacity: 0.7;
}

.clock-container {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 10px 20px;
  width: fit-content;
}

.time {
  font-size: 1.5rem;
  font-weight: bold;
}

.pulse-circle {
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: var(--hud-cyan);
  box-shadow: 0 0 10px var(--hud-cyan);
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(0, 255, 255, 0.7); }
  70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(0, 255, 255, 0); }
  100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(0, 255, 255, 0); }
}
</style>
