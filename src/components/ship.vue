<template>
  <v-stage ref="stage" :config="stageSize">
    <v-layer ref="layer">
      <!-- 船体上 -->
      <v-rect :config="topConfig" />
      <!-- 船体左 -->
      <v-rect :config="leftConfig" />
      <!-- 船体下 -->
      <v-rect :config="bottomConfig" />
      <v-line :config="line1Config"></v-line>
      <v-line :config="line2Config"></v-line>
    </v-layer>
    <car ref="carRef" />
  </v-stage>
  <button class="btn" @click="add">add</button>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Car from './car.vue'
const carRef = ref(null)
const stageSize = {
  width: window.innerWidth - 20,
  height: window.innerHeight - 40
}
const topConfig = {
  x: 20,
  y: 20,
  width: window.innerWidth - 20,
  height: 30,
  fill: '#808080',
  stroke: 'black',
  strokeWidth: 0
}
const leftConfig = {
  x: 20,
  y: 150,
  width: 20,
  height: 100,
  fill: '#808080',
  stroke: 'black',
  strokeWidth: 0
}
const bottomConfig = {
  x: 200,
  y: 500,
  width: window.innerWidth - 320,
  height: 30,
  fill: '#808080',
  stroke: 'black',
  strokeWidth: 0
}

const line1Config = {
  points: [100, 50, 100, 150, 20, 150],
  stroke: 'red',
  strokeWidth: 1,
}
const line2Config = {
  points: [20, 250, 20, 300, 80, 300, 100, 280, 200, 500],
  stroke: 'red',
  strokeWidth: 1,
}


onMounted(() => {

});

function add() {
  carRef.value?.add()
}
</script>
<style scoped>
.btn {
  position: absolute;
  left: 100px;
  top: 600px;
  z-index: 2;
  font-size: 30px;
}
</style>