<script setup>
import { ref } from 'vue'
import Navbar from './component/Navbar.vue'
import Sidebar from './component/Sidebar.vue'
import Content from './component/Content.vue'

const kategoriAktif = ref("semua Bunga")

function onPilihKategori(kategori) {
  kategoriAktif.value = kategori
}
</script>

<template>
  <Navbar />

  <div class="layout">
    <Sidebar @pilihKategori="onPilihKategori" />
    <Content :kategori="kategoriAktif" />
  </div>
</template>

<style scoped>
.layout {
  display: flex;
  min-height: calc(100vh - 60px);
  margin-top: 60px;
}
</style>