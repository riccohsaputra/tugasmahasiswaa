<script setup>
import { ref, onMounted } from 'vue';
import MyNavbar from '../components/MyNavbar.vue';

const formattedGreeting = ref("");

onMounted(() => {
  const namaUser = localStorage.getItem("namaUser") || "Admin SITTA";
  const hours = new Date().getHours();

  let message =
    hours < 11
      ? "Selamat Pagi"
      : hours < 15
        ? "Selamat Siang"
        : hours < 19
          ? "Selamat Sore"
          : "Selamat Malam";
          
  // Membuat format sapaan persis seperti desain HTML yang menggunakan Tailwind
  formattedGreeting.value = `${message}, <span class="text-orange-500">${namaUser}</span>!<br>
            <span class="text-2xl font-normal text-gray-700">Selamat datang di Dashboard SITTA UT</span>`;
});
</script>

<template>
  <!-- Wrapper halaman menggantikan body -->
  <div class="min-h-screen relative overflow-x-hidden bg-[#f0f8ff] font-['Roboto',_sans-serif] m-0">
    
    <!-- Memanggil komponen Navbar Vue-mu -->
    <MyNavbar />

    <!-- Header Wave -->
    <div class="relative z-10">
        <svg viewBox="0 0 1440 250" class="w-full h-auto drop-shadow-md -mt-1" preserveAspectRatio="none">
            <path fill="#f97316" fill-opacity="0.8" d="M0,64L48,85.3C96,107,192,149,288,154.7C384,160,480,128,576,106.7C672,85,768,75,864,85.3C960,96,1056,128,1152,144C1248,160,1344,160,1392,160L1440,160L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
            <path fill="#1e3a8a" fill-opacity="1" d="M0,128L48,122.7C96,117,192,107,288,112C384,117,480,139,576,149.3C672,160,768,160,864,138.7C960,117,1056,75,1152,64C1248,53,1344,75,1392,85.3L1440,96L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
        </svg>
    </div>

    <!-- Main Content Area -->
    <main class="mx-auto px-4 !-mt-28 md:!-mt-48 lg:!-mt-64 relative z-20 pb-12 max-w-6xl">
        
        <!-- Card Welcome -->
        <div class="bg-white rounded-3xl shadow-xl p-8 mb-8 border border-gray-100 backdrop-blur-sm bg-white/90">
            <!-- Teks Sapaan Menggunakan v-html -->
            <h1 class="text-3xl font-bold text-blue-900 leading-snug m-0 text-left" v-html="formattedGreeting"></h1>
            <p class="text-gray-500 mt-2">Ringkasan aktivitas dan informasi sistem SITTA-UT Anda hari ini.</p>
        </div>

        <!-- Quick Menu Cards -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            
            <!-- Menggunakan router-link menggantikan tag <a href="..."> standar -->
            <router-link to="/stock" class="block no-underline">
                <div class="bg-white rounded-2xl shadow-md p-6 border-l-4 border-blue-900 flex items-center justify-between card-hover transition-all">
                    <div>
                        <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                        <h3 class="text-xl font-bold text-blue-900 m-0">Informasi Bahan Ajar</h3>
                    </div>
                    <div class="bg-blue-100 p-4 rounded-full text-blue-900">
                        <i class="fa-solid fa-book fa-fw fa-lg"></i>
                    </div>
                </div>
            </router-link>

            <router-link to="/tracking" class="block no-underline">
                <div class="bg-white rounded-2xl shadow-md p-6 border-l-4 border-orange-500 flex items-center justify-between card-hover transition-all">
                    <div>
                        <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                        <h3 class="text-xl font-bold text-orange-500 m-0">Tracking Pengiriman</h3>
                    </div>
                    <div class="bg-orange-100 p-4 rounded-full text-orange-500">
                        <i class="fa-solid fa-truck-fast fa-fw fa-lg"></i>
                    </div>
                </div>
            </router-link>

            <div class="bg-white rounded-2xl shadow-md p-6 border-l-4 border-green-500 flex items-center justify-between card-hover transition-all cursor-pointer">
                <div>
                    <p class="text-gray-500 text-sm font-medium mb-1">Akses Cepat</p>
                    <h3 class="text-xl font-bold text-green-600 m-0">Laporan & Histori</h3>
                </div>
                <div class="bg-green-100 p-4 rounded-full text-green-600">
                    <i class="fa-solid fa-clipboard-list fa-fw fa-lg"></i>
                </div>
            </div>
            
        </div>
    </main>
  </div>
</template>

<style scoped>
/* Hover efek untuk Card yang diambil dari file CSS sebelumnya */
.card-hover:hover {
    transform: translateY(-5px);
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
}
</style>