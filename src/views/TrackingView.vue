<template>
  <div class="min-h-screen relative overflow-x-hidden bg-[#f0f8ff] font-['Roboto',_sans-serif] m-0">
    
    <!-- Memanggil komponen Navbar Vue -->
    <MyNavbar />

    <!-- Header Wave -->
    <div class="relative z-10">
        <svg viewBox="0 0 1440 250" class="w-full h-auto drop-shadow-md -mt-1" preserveAspectRatio="none">
            <path fill="#f97316" fill-opacity="0.8" d="M0,64L48,85.3C96,107,192,149,288,154.7C384,160,480,128,576,106.7C672,85,768,75,864,85.3C960,96,1056,128,1152,144C1248,160,1344,160,1392,160L1440,160L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
            <path fill="#1e3a8a" fill-opacity="1" d="M0,128L48,122.7C96,117,192,107,288,112C384,117,480,139,576,149.3C672,160,768,160,864,138.7C960,117,1056,75,1152,64C1248,53,1344,75,1392,85.3L1440,96L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
        </svg>
    </div>

    <!-- Main Content Area VUE APP  -->
    <main class="mx-auto px-4 -mt-32 md:-mt-40 relative z-20 pb-12 max-w-[95%] xl:max-w-7xl">
        
        <div class="flex flex-col gap-6">
            
            <!-- Card Form Tambah DO -->
            <div class="bg-white rounded-3xl shadow-xl p-6 md:p-8 border border-gray-100">
                <div class="flex items-center gap-3 mb-6 border-b border-gray-100 pb-4">
                    <div class="bg-orange-100 text-orange-500 p-3 rounded-xl">
                        <i class="fa-solid fa-truck-fast text-xl"></i>
                    </div>
                    <h2 class="text-2xl font-bold text-blue-900 m-0">Tracking DO</h2>
                </div>
                
                <form @submit.prevent="submitDO" class="space-y-4">
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
                        <div>
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">Nomor DO:</label>
                            <input type="text" v-model="newDO.nomorDO" disabled class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-gray-100 !text-gray-500 !outline-none !cursor-not-allowed !m-0 !text-sm !box-border">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">NIM:</label>
                            <input type="text" v-model="newDO.nim" placeholder="Masukkan NIM" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !m-0 !text-sm !box-border">
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">Nama:</label>
                            <input type="text" v-model="newDO.nama" placeholder="Nama Lengkap" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !m-0 !text-sm !box-border">
                        </div>
                    </div>
                
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-5 items-end m-0 mt-4">
                        <div>
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">Ekspedisi:</label>
                            <select v-model="newDO.ekspedisi" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                                <option disabled value="">Pilih Ekspedisi</option>
                                <option v-for="(exp, i) in pengirimanList" :key="i" :value="exp.nama">{{ exp.nama }}</option>
                            </select>
                        </div>
                        <div>
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">Paket Bahan Ajar:</label>
                            <select v-model="newDO.paket" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                                <option disabled value="">Pilih Paket</option>
                                <option v-for="(p, i) in paketList" :key="i" :value="p.kode">{{ p.kode }} - {{ p.nama }}</option>
                            </select>
                        </div>
                        <div class="w-full">
                            <label class="block text-sm font-semibold text-gray-600 mb-1.5 !text-left">Tanggal Kirim:</label>
                            <input type="date" v-model="newDO.tanggalKirim" class="!w-full !px-4 !py-2.5 !rounded-lg !border !border-gray-300 !bg-white focus:!ring-2 focus:!ring-blue-500 !outline-none !transition-all !cursor-pointer !m-0 !text-sm !box-border">
                        </div>
                    </div>
                
                    <!-- Detail Paket -->
                    <div v-if="selectedPaket" class="mt-6 bg-blue-50 border border-blue-100 rounded-xl p-5 shadow-inner m-0">
                        <h4 class="text-blue-900 font-bold mb-3 flex items-center gap-2 m-0"><i class="fa-solid fa-box-open text-orange-500"></i> Detail Isi Paket:</h4>
                        <ol class="list-decimal list-inside text-gray-700 space-y-1 ml-2 text-sm m-0 !text-left">
                            <li v-for="(item, i) in selectedPaket.isi" :key="i">{{ item }}</li>
                        </ol>
                        <div class="mt-4 pt-3 border-t border-blue-200">
                            <p class="text-gray-800 font-semibold m-0 flex justify-between items-center text-sm">
                                Total Harga: 
                                <span class="text-xl text-orange-600 font-bold ml-2">Rp {{ selectedPaket.harga.toLocaleString('id-ID') }}</span>
                            </p>
                        </div>
                    </div>
                
                    <div class="flex justify-end mt-6">
                      
                        <button type="submit" class="!bg-orange-500 hover:!bg-orange-600 !text-white !font-bold !py-2.5 !px-6 !rounded-lg !shadow-md hover:!shadow-lg !transition-all !flex !items-center !justify-center !gap-2 !border-none !w-full sm:!w-auto !cursor-pointer !m-0 !text-sm">
                            <i class="fa-solid fa-plus"></i> Tambah DO Baru
                        </button>
                    </div>
                </form>
            </div>

            <!-- Card Tabel Tracking -->
            <div class="bg-white rounded-3xl shadow-xl border border-gray-100 overflow-hidden w-full">
                <div class="p-6 border-b border-gray-100 bg-white flex items-center gap-3">
                    <i class="fa-solid fa-list-check text-blue-900 text-xl"></i>
                    <h3 class="text-lg font-bold text-blue-900 m-0">Daftar Tracking DO</h3>
                </div>
                
                <div class="overflow-x-auto w-full">
                    <table class="w-full text-sm text-left text-gray-600 m-0 border-collapse">
                        <thead>
                            <tr>
                                <!-- Header Table dipaksa berwarna bg-white dan tulisan biru gelap (text-blue-900) -->
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Nomor DO</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">NIM</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Nama</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Ekspedisi</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Paket</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Tanggal Kirim</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-left">Total</th>
                                <th class="p-4 !bg-white !text-blue-900 !font-bold !border-b-2 !border-gray-200 !text-center">Aksi</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr v-for="(item, key) in trackingList" :key="key" class="hover:bg-blue-50 transition-colors">
                                <!-- Isi Table dipaksa rata kiri kecuali tombol Aksi -->
                                <td class="p-4 font-bold text-blue-900 border-b border-gray-100 !text-left">{{ key }}</td>
                                <td class="p-4 border-b border-gray-100 !text-left !text-gray-700">{{ item.nim }}</td>
                                <td class="p-4 font-medium text-gray-800 border-b border-gray-100 !text-left">{{ item.nama }}</td>
                                <td class="p-4 border-b border-gray-100 !text-left"><span class="bg-gray-100 text-gray-600 px-2.5 py-1 rounded text-xs font-bold border border-gray-200">{{ item.ekspedisi }}</span></td>
                                <td class="p-4 border-b border-gray-100 !text-left !text-gray-700">{{ item.paket }}</td>
                                <td class="p-4 border-b border-gray-100 !text-left !text-gray-700">{{ item.tanggalKirim }}</td>
                                <td class="p-4 font-bold text-black-600 whitespace-nowrap border-b border-gray-100 !text-left">Rp {{ item.total.toLocaleString('id-ID') }}</td>
                                <td class="p-4 border-b border-gray-100 !text-center">
                                    <!-- Tombol Detail dipaksa berwarna biru khasnya -->
                                    <button @click="showDetail(item, key)" class="!bg-[#1e3a8a] hover:!bg-[#f97316] !text-white !font-semibold !py-2 !px-4 !rounded-lg !inline-flex !items-center !justify-center !gap-2 !transition-colors !text-xs !border-none !cursor-pointer !shadow-sm !m-0">
                                        <i class="fa-solid fa-circle-info"></i> Detail
                                    </button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>

            <!-- MODAL DETAIL TRACKING -->
            <div v-if="selectedDO" class="fixed inset-0 bg-black/50 backdrop-blur-sm flex justify-center items-center z-[1000] p-4" @click.self="closeDetail">
                <div class="bg-white p-6 md:p-8 rounded-2xl w-full max-w-lg relative shadow-2xl transform transition-all animate-[fadeIn_0.3s_ease-out] !text-left">
                    
                    <button @click="closeDetail" class="absolute top-4 right-4 text-gray-400 hover:text-red-500 text-3xl leading-none bg-transparent border-none cursor-pointer">&times;</button>
                    
                    <div class="flex items-center gap-3 border-b border-gray-100 pb-3 mb-4">
                        <i class="fa-solid fa-route text-orange-500 text-2xl"></i>
                        <h3 class="text-xl font-bold text-blue-900 m-0">Detail Perjalanan</h3>
                    </div>
                    
                    <div class="bg-gray-50 p-4 rounded-lg mb-5 border border-gray-100">
                        <p class="text-sm text-gray-500 m-0 mb-1">Nomor DO:</p>
                        <p class="text-lg font-bold text-orange-600 m-0 mb-3">{{ selectedDO.nomorDO }}</p>
                        
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <p class="text-xs text-gray-500 m-0">Penerima:</p>
                                <p class="text-sm font-semibold text-gray-800 m-0">{{ selectedDO.nama }}</p>
                            </div>
                            <div>
                                <p class="text-xs text-gray-500 m-0">Ekspedisi:</p>
                                <p class="text-sm font-semibold text-gray-800 m-0">{{ selectedDO.ekspedisi }}</p>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Timeline Perjalanan Modal -->
                    <div class="max-h-[300px] overflow-y-auto pr-2">
                        <div class="relative pl-4 border-l-2 border-gray-200 ml-2 space-y-6 mt-2 mb-2">
                            <div v-for="(p, i) in selectedDO.perjalanan" :key="i" class="relative">
                                <div class="absolute -left-[21px] top-1 w-3 h-3 bg-orange-500 rounded-full border-2 border-white shadow-sm"></div>
                                <span class="text-xs font-bold text-orange-500 block mb-1"><i class="fa-regular fa-clock"></i> {{ p.waktu }}</span>
                                <p class="text-sm text-gray-700 m-0 leading-relaxed">{{ p.keterangan }}</p>
                            </div>
                        </div>
                        <div v-if="!selectedDO.perjalanan || selectedDO.perjalanan.length === 0" class="text-center text-gray-400 py-4 italic text-sm">
                            Belum ada riwayat perjalanan
                        </div>
                    </div>

                </div>
            </div>

        </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from "vue";
import Swal from "sweetalert2";
import dataRaw from "../json/dataBahanAjar.json";
import MyNavbar from "../components/MyNavbar.vue";

const pengirimanList = ref(dataRaw.pengirimanList);
const paketList = ref(dataRaw.paket);

/* trackingList is an OBJECT, so keep it as an object */
const trackingList = ref({});

// Convert tracking array → object
dataRaw.tracking.forEach((entry) => {
  const key = Object.keys(entry)[0];
  trackingList.value[key] = entry[key];
});

/* NEW DO state */
const newDO = ref({
  nomorDO: "",
  nim: "",
  nama: "",
  ekspedisi: "",
  paket: "",

  tanggalKirim: new Date().toISOString().split("T")[0],
  total: 0,
});

// State untuk menyimpan data Modal
const selectedDO = ref(null);

/* COMPUTED — Pilih Paket berdasarkan kode yang dipilih */
const selectedPaket = computed(() => {
  return paketList.value.find((p) => p.kode === newDO.value.paket);
});

/* COMPUTED — auto-generate nomor DO */
const nextNomorDO = computed(() => {
  const year = new Date().getFullYear();
  const existingKeys = Object.keys(trackingList.value);
  const nextSeq = existingKeys.length + 1;
  const nomor = String(nextSeq).padStart(4, "0");
  return `DO${year}-${nomor}`;
});

/* WATCH — update harga */
watch(selectedPaket, (newVal) => {
  if (newVal) newDO.value.total = newVal.harga;
  else newDO.value.total = 0;
});

/* METHODS */
const submitDO = () => {
  if (
    !newDO.value.nim ||
    !newDO.value.nama ||
    !newDO.value.ekspedisi ||
    !newDO.value.paket
  ) {
    Swal.fire({
      icon: "warning",
      title: "Data Belum Lengkap",
      text: "Lengkapi semua kolom sebelum menyimpan.",
      confirmButtonColor: "#f97316"
    });
    return;
  }

  const nomor = nextNomorDO.value;
  newDO.value.nomorDO = nomor;

  const newData = {
    nim: newDO.value.nim,
    nama: newDO.value.nama,
    status: "Dalam Proses",
    ekspedisi: newDO.value.ekspedisi,
    tanggalKirim:
      newDO.value.tanggalKirim || new Date().toISOString().split("T")[0],
    paket: newDO.value.paket,
    total: newDO.value.total,
    perjalanan: [
      {
        waktu: new Date().toLocaleString("id-ID"),
        keterangan: "Data DO dibuat dan menunggu pengiriman",
      },
    ],
  };

  trackingList.value[nomor] = newData;

  Swal.fire({
    icon: "success",
    title: "Data Berhasil Disimpan",
    html: `
        <p>Nomor DO: <b>${nomor}</b></p>
        <p>Nama: <b>${newDO.value.nama}</b></p>
        <p>Paket: <b>${newDO.value.paket}</b></p>
      `,
    confirmButtonText: "Oke",
    confirmButtonColor: "#1e3a8a",
  });

  // Reset form
  newDO.value = {
    nomorDO: nextNomorDO.value,
    nim: "",
    nama: "",
    ekspedisi: "",
    paket: "",
    tanggalKirim: new Date().toISOString().split("T")[0],
    total: 0,
  };
};

// Metode Modal
const showDetail = (item, key) => {
    let nomor = typeof key === 'string' ? key : Object.keys(trackingList.value).find(k => trackingList.value[k] === item);
    selectedDO.value = { ...item, nomorDO: nomor };
};

const closeDetail = () => {
    selectedDO.value = null;
};

onMounted(() => {
  newDO.value.nomorDO = nextNomorDO.value;
});
</script>

<style scoped>
/* Animasi memudar masuk untuk Modal Tailwind */
@keyframes fadeIn {
    from { opacity: 0; transform: scale(0.95); }
    to { opacity: 1; transform: scale(1); }
}
</style>