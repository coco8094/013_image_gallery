<script setup>
import { defineProps, defineEmits } from 'vue'

const props = defineProps({
    imgArr: Array,
})

const emit = defineEmits(['enlarge'])

const enlarge = (img) => {
    emit('enlarge', img)
}
</script>

<template>
<div v-for="img in imgArr" :key="img">
    <img :src="img" alt="" width=200 height=100 @click="enlarge(img)" />
</div>
</template>

<style scoped>
div {
  margin: 5px;
  padding: 5px;
  padding-bottom: 0;
}
</style>

<!--
我的App.vue:

我的ImageGallery.vue:

我的ImagePreview.vue:
-->