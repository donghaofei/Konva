<template>
  <v-layer>
    <v-group v-for="item in list" :key="item.id" :config="{ draggable: true, }">
      <v-rect :config="{
        x: item.x,
        y: item.y,
        width: 100,
        height: 50,
        fill: 'green',
        stroke: 'black',
        strokeWidth: 2
      }" />
      <v-line :config="{
        points: [70, 0, 100, 25, 70, 50],
        stroke: '#000',
        strokeWidth: 2,
        lineCap: 'round',
        lineJoin: 'round'
      }" />
      <v-text :config="{
        x: 10,
        y: 15,
        text: item.id,
        fontSize: 16,
        fontFamily: 'Calibri',
        fill: '#000',
      }" />
    </v-group>
  </v-layer>

</template>

<script setup>
import { ref, onMounted } from 'vue';

const list = ref([]);
const dragItemId = ref(null);

function add() {
  list.value.push({
    id: Math.round(Math.random() * 10000).toString(),
    x: 0,
    y: 0,
    rotation: 0,
    scale: 1
  })
}
onMounted(() => {
  for (let n = 0; n < 1; n++) {
    list.value.push({
      id: Math.round(Math.random() * 10000).toString(),
      x: 0,
      y: 0,
      rotation: 0,
      scale: 1
    });
  }
});
defineExpose({
  add,
})
</script>
