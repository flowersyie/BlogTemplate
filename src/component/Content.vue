<script setup>
import { ref, computed } from "vue"

const props = defineProps({
  kategori: {
    type: String,
    default: "semua Bunga"
  }
})

const judul = ref("Hawthorn Flower")

const bunga = ref([
  {
    nama: "Mawar Merah",
    harga: "Rp150.000",
    gambar: "https://hariannusantara.com/wp-content/uploads/2019/05/gambar-bunga-mawar-merah.png"
  },
  {
    nama: "Anggrek Ungu",
    harga: "Rp175.000",
    gambar: "https://images.fineartamerica.com/images/artworkgallerylogos/flora-lynn-palmer-1444527492.jpg"
  },
  {
    nama: "Bunga Matahari",
    harga: "Rp 185.000",
    gambar: "https://cdn.shopify.com/s/files/1/0090/4799/8500/articles/sunflower_1200x1200.jpg?v=1603732254"
  },
  {
    nama: "Kamboja Putih",
    harga: "Rp130.000",
    gambar: "https://images.fineartamerica.com/images/artworkimages/mediumlarge/3/white-plumeria-wenda-reed.jpg"
  },
  {
    nama: "Melati Putih",
    harga: "Rp120.000",
    gambar: "https://static.wixstatic.com/media/3965f7_7f995f2d50da4f4ba9adc11942346eb7.jpg/v1/fill/w_980,h_654,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/3965f7_7f995f2d50da4f4ba9adc11942346eb7.jpg"
  },
  {
    nama: "Lily Putih",
    harga: "Rp200.000",
    gambar: "https://knowyourflowers.com/wp-content/uploads/2020/12/Lily-Arrangements-768x768.jpg"
  },
  {
    nama: "Tulip Pink",
    harga: "Rp210.000",
    gambar: "https://www.whiteflowerfarm.com/mas_assets/cache/image/7/5/3/c/30012.Jpg"
  },
  {
    nama: "Lavender",
    harga: "Rp160.000",
    gambar: "https://fthmb.tqn.com/xjHNZXhCKeE02l_KqGovZqZzifg=/5000x3300/filters:fill(auto,1)/lavender-in-bloom-big-56a5831a3df78cf77288ab2b.jpg"
  }
])

const bungaFiltrat = computed(() => {
  if (props.kategori === "semua Bunga") {
    return bunga.value
  }
  const keyword = props.kategori.replace("Bunga ", "")
  return bunga.value.filter(b => b.nama.toLowerCase().includes(keyword.toLowerCase()))
})
</script>

<template>
  <div class="content">
    <div class="header">
      <h1>{{ judul }}</h1>
      <p>Selamat datang di Hawthorn Flower</p>
    </div>

    <div class="grid">
      <div class="card" v-for="(b, index) in bungaFiltrat" :key="index">
        <img :src="b.gambar" :alt="b.nama" />
        <h3>{{ b.nama }}</h3>
        <p class="harga">{{ b.harga }}</p>
        <button class="btn">Beli</button>
      </div>
    </div>
  </div>

</template>

<style scoped>
body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: #f6f6f6;
}

.content {
  flex: 1;
  padding: 40px 40px 80px 280px;
  min-height: 100vh;
  box-sizing: border-box;
}

.header {
  text-align: center;
  margin-bottom: 70px;
  width: 100%;
}

.header h1 {
  font-size: 34px;
  margin-bottom: 15px;
}

.header p {
  font-size: 18px;
  color: #333;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, 230px);
  justify-content: center;
  gap: 40px;
  max-width: 1100px;
  margin: 0 auto;
}

.card {
  background: black;
  color: white;
  border-radius: 20px;
  padding: 25px;
  text-align: center;
  transition: 0.25s;
}

.card:hover {
  transform: translateY(-6px);
}

.card img {
  width: 100%;
  height: 170px;
  object-fit: cover;
  border-radius: 12px;
  margin-bottom: 15px;
}

.harga {
  color: #ccc;
  margin-bottom: 15px;
}

.btn {
  background: white;
  border: none;
  padding: 8px 22px;
  border-radius: 6px;
  cursor: pointer;
}

.btn:hover {
  background: #ffd700;
}
</style>