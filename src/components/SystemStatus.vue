<template>
  <div class="system-status border-box">
    <div class="header">
      <h3 class="glow-text">CORE SYSTEMS</h3>
      <div class="status-indicator">ONLINE</div>
    </div>
    <div class="hex-scroll scanline-text">
      <div v-for="(line, index) in hexLines" :key="index" class="hex-line">
        {{ line }}
      </div>
    </div>
    <div class="data-stream">
      <div class="bar" v-for="n in 5" :key="n"></div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const hexLines = ref([]);
const maxLines = 10;
let intervalId = null;

const generateHex = () => {
  let line = '';
  for (let i = 0; i < 4; i++) {
    line += '0x' + Math.floor(Math.random() * 16777215).toString(16).toUpperCase().padStart(6, '0') + ' ';
  }
  return line;
};

onMounted(() => {
  // Initialize lines
  for (let i = 0; i < maxLines; i++) {
    hexLines.value.push(generateHex());
  }

  intervalId = setInterval(() => {
    hexLines.value.shift();
    hexLines.value.push(generateHex());
  }, 200);
});

onUnmounted(() => {
  if (intervalId) clearInterval(intervalId);
});
</script>

<style scoped>
.system-status {
  position: absolute;
  top: 20px;
  left: 20px;
  width: 300px;
  padding: 15px;
  color: var(--hud-cyan);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--hud-cyan);
  margin-bottom: 10px;
  padding-bottom: 5px;
}

h3 {
  margin: 0;
  font-size: 1.2rem;
  letter-spacing: 2px;
}

.status-indicator {
  font-size: 0.8rem;
  background: var(--hud-cyan-dim);
  padding: 2px 5px;
  border-radius: 2px;
  animation: blink 2s infinite;
}

.hex-scroll {
  font-family: monospace;
  font-size: 0.8rem;
  height: 150px;
  overflow: hidden;
  opacity: 0.8;
}

.hex-line {
  white-space: nowrap;
}

.data-stream {
  display: flex;
  gap: 5px;
  margin-top: 10px;
  height: 10px;
}

.bar {
  flex: 1;
  background: var(--hud-cyan);
  opacity: 0.3;
  animation: pulse-bar 1s infinite alternate;
}

.bar:nth-child(2) { animation-delay: 0.2s; }
.bar:nth-child(3) { animation-delay: 0.4s; }
.bar:nth-child(4) { animation-delay: 0.6s; }
.bar:nth-child(5) { animation-delay: 0.8s; }

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

@keyframes pulse-bar {
  from { height: 20%; opacity: 0.3; }
  to { height: 100%; opacity: 0.8; }
}
</style>
