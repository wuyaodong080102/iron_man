<template>
  <div id="app-container">
    <WebcamBackground />
    <div class="hud-overlay">
      <SystemStatus />
      <JarvisHeader />
      <HandTrackingIndicator />
      <GeoPanel />
      
      <!-- Center Reticle -->
      <div class="center-reticle"></div>
    </div>
  </div>
</template>

<script setup>
import WebcamBackground from './components/WebcamBackground.vue';
import SystemStatus from './components/SystemStatus.vue';
import JarvisHeader from './components/JarvisHeader.vue';
import HandTrackingIndicator from './components/HandTrackingIndicator.vue';
import GeoPanel from './components/GeoPanel.vue';
</script>

<style>
#app-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  overflow: hidden;
}

.hud-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none; /* Let clicks pass through to draggable elements if needed, but we need pointer-events auto for children */
}

.hud-overlay > * {
  pointer-events: auto;
}

.center-reticle {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 200px;
  height: 200px;
  border: 1px solid rgba(0, 255, 255, 0.3);
  border-radius: 50%;
  pointer-events: none;
}

.center-reticle::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 10px;
  height: 10px;
  background: var(--hud-cyan);
  border-radius: 50%;
  box-shadow: 0 0 10px var(--hud-cyan);
}
</style>
