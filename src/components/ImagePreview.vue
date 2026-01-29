<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
    img: String,
})

const emit = defineEmits(['shrink'])

const shrink = () => {
    emit('shrink', props.img)
}

</script>

<template>
  <div :class="{enlargeDiv: props.img}" @click="shrink">
    <img v-if="props.img" :src="props.img" alt="" @click.stop />
  </div>
</template>

<style scoped>
.enlargeDiv {
  position: absolute;
  width: 100%;
  height: 100vh;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 10;
  display: flex;
  justify-content: center;
  align-items: center;
}

.enlargeDiv img {
  width: 90%;
}
</style>