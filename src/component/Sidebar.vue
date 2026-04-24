<script setup>
import { ref } from "vue"

const menuBunga = ref([
  "semua Bunga",
  "Bunga Mawar",
  "Bunga Anggrek",
  "Bunga Matahari",
  "Bunga Kamboja",
  "Bunga Melati",
  "Bunga Lily",
  "Bunga Tulip",
  "Bunga Lavender"
])
const aktif = ref("semua Bunga")

const emit = defineEmits(["pilihKategori"])

function pilih(kategori) {
  aktif.value = kategori
  emit("pilihKategori", kategori)
}
</script>

<template>
  <div class="sidebar">
    <h3>Koleksi Bunga</h3>
    <p v-for="bunga in menuBunga" :key="bunga" @click="pilih(bunga)" :class="{ active: aktif === bunga }">{{ bunga }}</p>
  </div>
</template>

<style scoped>
.sidebar {
  position: fixed;
  top: 60px;
  left: 0;

  width: 220px;
  height: calc(100vh - 60px);

  background: #4b3a34;
  color: white;

  padding: 35px 25px;
}

.sidebar h3{
  margin-bottom:50px;
  font-size:18px;
  background:#5a4740;   
  padding:10px 15px;
  border-radius:8px;
  text-align:center;
}

.sidebar p {
  margin: 40px 0;    
  cursor: pointer;
  transition: 0.2s;
  text-transform: capitalize;
}

.sidebar p:hover {
  color: #ffd700;
}

.active {
  color: #ffd700;
  font-weight: bold;
}

</style>