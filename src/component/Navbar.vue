<script setup>
import { ref } from "vue"

const title = ref("Hawthorn Flower")

const menu = ref([
  "Hubungi Kami",
  "Kontak"
])

function klikMenu(item){
  console.log("Menu:", item)
}
</script>

<template>
<nav class="navbar">
  <div class="logo">{{ title }}</div>
  <div class="menu">
    <span v-for="item in menu" :key="item" @click="klikMenu(item)">{{ item }}</span>
  </div>
</nav>
</template>

<style scoped>
.navbar{
  position: fixed;
  top: 0;
  left: 0;

  width: 100%;
  height: 60px;

  background: black;
  color: white;

  display: flex;
  align-items: center;
  justify-content: space-between;

  padding: 0 40px;

  box-sizing: border-box; 
  z-index: 1000;
}

.logo{
  font-size: 20px;
  font-weight: bold;
}

.menu{
  display: flex;
  gap: 40px; 
}

.menu span{
  cursor: pointer;
  transition: 0.2s;
}

.menu span:hover{
  color: #ffd700;
}

</style>