<script setup>
import {ref} from 'vue'
import ImageGallery from './components/ImageGallery.vue'
import ImagePreview from './components/ImagePreview.vue'

const imgArr = ref([])
const selectImg = ref('')

for (let i = 21; i <= 30; i++) {
  imgArr.value.push(`https://picsum.photos/1200/600?image=${i}`)
}

const enlargeImg = (img) => {
  selectImg.value = img
}

const returnImg = () => {
  selectImg.value = ""
}
</script>

<template>
<div class="container">
  <h1>Image Gallery</h1>
  <ImagePreview :img="selectImg" @shrink="returnImg"/>
  
  <div class="list_Img">
    <!--<ImageGallery v-for="img in imgArr" :key="img" :img="img" @enlarge="enlargeImg" />-->
    <ImageGallery :imgArr="imgArr" @enlarge="enlargeImg" />
  </div>
</div><!--
<footer>
  <p>Images provided by <a href="https://pixabay.com/service/about/api/" target="_blank" rel="noopener noreferrer">Pixabay</a></p>
  當使用target="_blank"時
  noopener: 阻止超鏈接的目標頁面能夠使用 JavaScript 來操控你的原始頁面，防止釣魚攻擊
  noreferrer: 當用戶點擊該連結時，目標頁面無法知道用戶是從哪個頁面來的，有助保護隱私，避免泄露網站流量來源
  
</footer>-->
</template>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
}

h1 {
  display: flex;
  justify-content: center;
  align-items: center;
}

.list_Img {
  /*position: absolute;
  z-index: 5;*/
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
  align-items: center;
}
/*
footer {
  display: flex;
  justify-content: center;
  align-items: center;
}*/
</style>
