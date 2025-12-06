<template>
  <div class="webcam-container">
    <video ref="videoElement" autoplay playsinline muted></video>
    <div class="scanlines"></div>
    <div class="vignette"></div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue';

const videoElement = ref(null);

onMounted(async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({
      video: {
        width: { ideal: 1920 },
        height: { ideal: 1080 }
      }
    });
    if (videoElement.value) {
      videoElement.value.srcObject = stream;
    }
  } catch (error) {
    console.error("Error accessing webcam:", error);
  }
});
</script>

<style scoped>
.webcam-container {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  z-index: -1;
  overflow: hidden;
  background-color: #000;
}

video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: contrast(1.2) brightness(0.8) saturate(1.1) hue-rotate(180deg) sepia(0.2);
  /* hue-rotate and sepia to give it a bit of that techy/blueish tint base, 
     but the main color comes from the UI overlay. 
     Let's actually keep it more natural but high contrast as requested, 
     maybe just a slight cool tint. */
  filter: contrast(1.3) brightness(0.7) grayscale(0.2) drop-shadow(0 0 10px rgba(0, 255, 255, 0.2));
}

.scanlines {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: linear-gradient(
    to bottom,
    rgba(0, 255, 255, 0),
    rgba(0, 255, 255, 0) 50%,
    rgba(0, 0, 0, 0.2) 50%,
    rgba(0, 0, 0, 0.2)
  );
  background-size: 100% 4px;
  pointer-events: none;
  z-index: 1;
  opacity: 0.3;
}

.vignette {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, transparent 60%, rgba(0, 0, 0, 0.8) 100%);
  pointer-events: none;
  z-index: 2;
}
</style>
