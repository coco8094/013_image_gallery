<script setup>
import {ref} from 'vue'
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
  <div :class="{enlargeDiv: selectImg}" @click="returnImg">
    <img v-if="selectImg" :src="selectImg" alt="" @click.stop>  
  </div> 
  <div class="all_img"> 
    <div class="list_Img">
      <div v-for="img in imgArr" :key="img">
        <img :src="img" alt="" width=200 height=100 @click="enlargeImg(img)"  />
        <!--如果只寫src=img img會被當成字串 所以需寫成:src="img"(v-bind:src="img"的縮寫)-->
      </div>
    </div>
  </div>
</div>

</template>

<style scoped>
h1 {
  display: flex;
  justify-content: center;
  align-items: center;
}

.container {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

.all_img {
  position: relative;
  flex:1;
}

.list_Img {
  position: absolute;
  z-index: 5;
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
  justify-content: center;
  align-items: center;/**/
}

.list_Img div {
  margin: 5px;
  padding: 5px;
  padding-bottom: 0;
}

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
