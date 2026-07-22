<script setup lang="ts">
import { ref } from "vue";

const emit = defineEmits(["tick"]);

const INTERVAL_MS = 2000;
const intervalId = ref<number>();

function start(): void {
  if (intervalId.value) {
    return;
  }

  intervalId.value = setInterval(() => {
    emit("tick");
  }, INTERVAL_MS);
}

function stop(): void {
  clearInterval(intervalId.value);
  intervalId.value = undefined;
}
</script>

<template>
  <div class="buttons">
    <button @click="start">Start</button>
    <button @click="stop">Stop</button>
  </div>
</template>

<style scooped>
.buttons {
  width: 25vw;
  background-color: rgb(255, 255, 255);
  display: flex;
  justify-content: space-evenly;
  align-items: center;
  padding: 10px;
}

button {
  width: 10vw;
  background-color: #d6fbb1;
  border-radius: 20px;
  height: 5vh;
  color: rgb(22, 22, 22);
}
</style>
