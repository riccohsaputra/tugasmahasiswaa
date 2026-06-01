<template>
  <div class="min-h-screen relative overflow-x-hidden bg-[#f0f8ff] font-['Roboto',_sans-serif] m-0">
    
    <!-- Memanggil komponen Navbar -->
    <MyNavbar />

    <!-- Header Wave -->
    <div class="relative z-10">
        <svg viewBox="0 0 1440 250" class="w-full h-auto drop-shadow-md -mt-1" preserveAspectRatio="none">
            <path fill="#f97316" fill-opacity="0.8" d="M0,64L48,85.3C96,107,192,149,288,154.7C384,160,480,128,576,106.7C672,85,768,75,864,85.3C960,96,1056,128,1152,144C1248,160,1344,160,1392,160L1440,160L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
            <path fill="#1e3a8a" fill-opacity="1" d="M0,128L48,122.7C96,117,192,107,288,112C384,117,480,139,576,149.3C672,160,768,160,864,138.7C960,117,1056,75,1152,64C1248,53,1344,75,1392,85.3L1440,96L1440,0L1392,0C1344,0,1248,0,1152,0C1056,0,960,0,864,0C768,0,672,0,576,0C480,0,384,0,288,0C192,0,96,0,48,0L0,0Z"></path>
        </svg>
    </div>

    <!-- Main Content Area VUE APP -->
    <main class="mx-auto px-4 -mt-32 md:-mt-40 relative z-20 pb-12 max-w-[95%] xl:max-w-7xl">
        
        <!-- PEMBUNGKUS UTAMA (Semua disatukan dalam 1 Container Putih) -->
        <div id="stockApp" class="bg-white rounded-3xl shadow-xl p-6 md:p-8 border border-gray-100 flex flex-col gap-6">
            
            <!-- Area Header & Filter -->
            <div class="flex flex-col lg:flex-row justify-between items-start lg:items-center gap-4">
                
                <h2 class="text-2xl font-bold text-blue-900 m-0 flex items-center gap-3">
                    <i class="fa-solid fa-layer-group text-orange-500"></i> Informasi Stok Bahan Ajar
                </h2>
                
                <!-- Area Filter Vue -->
                <div class="flex flex-wrap items-center gap-3 bg-gray-50 p-2 rounded-xl border border-gray-200 m-0 w-full lg:w-auto">
                    <div class="flex items-center flex-wrap gap-2 w-full">
                        <span class="text-sm font-bold text-gray-500 pl-2 mr-2"><i class="fa-solid fa-filter"></i> Filter:</span>
                        
                        <!-- Filter UPBJJ -->
                        <select v-model="selectedUpbjj" class="bg-white border border-gray-300 text-gray-700 text-sm rounded-lg focus:ring-blue-500 focus:border-blue-500 block p-2 cursor-pointer outline-none m-0">
                            <option value="">Semua UPBJJ</option>
                            <option v-for="(u, i) in upbjjList" :key="i">{{ u }}</option>
                        </select>

                        <!-- Filter Kategori (Dependent Options) -->
                        <select v-model="selectedKategori" :disabled="!selectedUpbjj" class="bg-white border border-gray-300 text-gray-700 text-sm rounded-lg focus:ring-blue-500 focus:border-blue-500 block p-2 outline-none m-0 disabled:bg-gray-200 disabled:cursor-not-allowed">
                            <option value="">Semua Kategori</option>
                            <option v-for="(k, i) in kategoriListFiltered" :key="i">{{ k }}</option>
                        </select>
                        
                        <!-- Sort Data -->
                        <select v-model="sortBy" class="bg-white border border-gray-300 text-gray-700 text-sm rounded-lg focus:ring-blue-500 focus:border-blue-500 block p-2 cursor-pointer outline-none m-0">
                            <option value="">Urutkan berdasarkan</option>
                            <option value="judul">Judul</option>
                            <option value="qty">Jumlah</option>
                            <option value="harga">Harga</option>
                        </select>
                        
                        <!-- Reset Filter (Class reset-filter-btn dihapus agar gaya main.css tidak menimpa) -->
                        <button @click="resetFilter" class="bg-gray-200 hover:bg-gray-300 text-gray-700 p-2 rounded-lg transition-colors border-none m-0 ml-auto lg:ml-0 shadow-sm cursor-pointer" title="Reset Filter">
                            <i class="fa-solid fa-arrows-rotate" aria-hidden="true"></i>
                        </button>
                    </div>
                </div>
            </div>

            <!-- Area Checkbox dan Tombol Tambah -->
            <div class="flex flex-col sm:flex-row justify-between items-center pt-2 gap-4">
                <label class="flex items-center gap-2 cursor-pointer text-sm text-gray-700 font-medium m-0">
                    <input type="checkbox" v-model="isSafety" class="w-4 h-4 text-orange-500 bg-gray-100 border-gray-300 rounded m-0 focus:ring-0 cursor-pointer">
                    <span class="text-red-500 font-bold"><i class="fa-solid fa-triangle-exclamation"></i> Tampilkan stok menipis / kosong</span>
                </label>
                
                <!-- Class "find-button" DIHAPUS agar tombol berwarna Oranye dan ukurannya rapi menyesuaikan -->
                <button @click="openAddModal" class="bg-orange-500 hover:bg-orange-600 text-white font-bold py-2.5 px-6 rounded-lg shadow transition-colors flex items-center gap-2 border-none text-sm w-full sm:w-auto justify-center m-0 cursor-pointer">
                    <i class="fa-solid fa-plus" aria-hidden="true"></i> Tambah Bahan Ajar
                </button>
            </div>

            <!-- Area Tabel Data -->
            <div class="overflow-x-auto w-full mt-2">
                <table class="w-full text-sm text-left text-gray-600 m-0 border-collapse">
                    <thead>
                        <tr>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Kode</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Judul</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Kategori</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">UPBJJ</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Lokasi Rak</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Harga</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4 text-center">Jumlah</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4 text-center">Status</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4">Catatan</th>
                            <th class="bg-gray-50 text-gray-700 font-bold border-b-2 border-gray-200 p-4 text-center">Aksi</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr v-for="item in filteredData" :key="item.kode" class="hover:bg-blue-50 transition-colors">
                            <td class="p-4 font-bold text-blue-900 border-b border-gray-100">{{ item.kode }}</td>
                            <td class="p-4 font-medium text-gray-800 border-b border-gray-100">{{ item.judul }}</td>
                            <td class="p-4 border-b border-gray-100"><span class="bg-gray-100 px-2 py-1 text-xs rounded text-gray-600 border border-gray-200 font-bold">{{ item.kategori }}</span></td>
                            <td class="p-4 border-b border-gray-100">{{ item.upbjj }}</td>
                            <td class="p-4 border-b border-gray-100"><i class="fa-solid fa-location-dot text-gray-400 mr-1"></i> {{ item.lokasiRak }}</td>
                            <td class="p-4 whitespace-nowrap font-medium text-gray-700 border-b border-gray-100">Rp {{ item.harga.toLocaleString('id-ID') }}</td>
                            
                            <!--  Hanya merah jika kurang dari/sama dengan safety stock atau 0 -->
                            <td class="p-4 text-center font-bold text-lg border-b border-gray-100" :class="(item.qty <= item.safety || item.qty === 0) ? 'text-red-600' : 'text-gray-800'">
                                {{ item.qty }}
                            </td>
                            
                            <td class="p-4 text-center border-b border-gray-100">
                                <span :class="statusKelas(item)" class="px-3 py-1 rounded-full text-xs font-bold whitespace-nowrap inline-block">
                                    {{ statusText(item) }}
                                </span>
                            </td>
                            
                            <td v-html="item.catatanHTML" class="p-4 text-xs border-b border-gray-100 max-w-[150px]"></td>
                            
                            <td class="p-4 border-b border-gray-100">
                                <div class="flex items-center justify-center gap-2">
                                    <button @click="editItem(item)" class="bg-yellow-400 hover:bg-yellow-500 text-white w-8 h-8 rounded shadow flex items-center justify-center transition-colors border-none m-0 cursor-pointer" title="Edit">
                                        <i class="fa-solid fa-pencil" aria-hidden="true"></i>
                                    </button>
                                    <button @click="deleteItem(item)" class="bg-red-500 hover:bg-red-600 text-white w-8 h-8 rounded shadow flex items-center justify-center transition-colors border-none m-0 cursor-pointer" title="Hapus">
                                        <i class="fa-solid fa-trash-can" aria-hidden="true"></i>
                                    </button>
                                </div>
                            </td>
                        </tr>
                        
                        <tr v-if="filteredData.length === 0">
                            <td colspan="10" class="text-center py-8 text-gray-500 italic font-medium">Data bahan ajar tidak ditemukan sesuai filter.</td>
                        </tr>
                    </tbody>
                </table>
            </div>

        </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
import Swal from "sweetalert2";
import MyNavbar from '../components/MyNavbar.vue';
import stockData from "../json/dataBahanAjar.json";

// Data bahan ajar
const upbjjList = ref(stockData.upbjjList);
const kategoriList = ref(stockData.kategoriList);
const stok = ref([...stockData.stok]); // reactive array

/// Filter states
const selectedUpbjj = ref("");
const selectedKategori = ref("");
const isSafety = ref(false);
const sortBy = ref("");

/// Computed properties
const kategoriListFiltered = computed(() => {
  if (!selectedUpbjj.value) return [];
  const filtered = stok.value
    .filter((i) => i.upbjj === selectedUpbjj.value)
    .map((i) => i.kategori);
  return [...new Set(filtered)];
});

const filteredData = computed(() => {
  let data = [...stok.value];

  if (selectedUpbjj.value)
    data = data.filter((i) => i.upbjj === selectedUpbjj.value);

  if (selectedKategori.value)
    data = data.filter((i) => i.kategori === selectedKategori.value);

  if (isSafety.value)
    data = data.filter((i) => i.qty <= i.safety || i.qty === 0);

  if (sortBy.value === "judul") data.sort((a, b) => a.judul.localeCompare(b.judul));
  else if (sortBy.value === "qty") data.sort((a, b) => a.qty - b.qty);
  else if (sortBy.value === "harga") data.sort((a, b) => a.harga - b.harga);

  return data;
});

// fungsi reset filter
const resetFilter = () => {
  selectedUpbjj.value = "";
  selectedKategori.value = "";
  isSafety.value = false;
  sortBy.value = "";
};

const statusText = (item) => {
  if (item.qty === 0) return "Kosong";
  if (item.qty < item.safety) return "Menipis";
  return "Aman";
};

// Mengubah dari nama class CSS lama menjadi Tailwind Classes secara langsung
const statusKelas = (item) => {
  if (item.qty === 0) return "bg-red-100 text-red-800 border border-red-200";
  if (item.qty < item.safety) return "bg-yellow-100 text-yellow-800 border border-yellow-200";
  return "bg-green-100 text-green-800 border border-green-200";
};

// =======================
// TAMBAH ITEM 
// =======================
const openAddModal = async () => {
  const upbjjOptions = upbjjList.value
    .map((u) => `<option value="${u}">${u}</option>`)
    .join("");

  const kategoriOptions = kategoriList.value
    .map((k) => `<option value="${k}">${k}</option>`)
    .join("");
    
  const lokasiRakList = ['R1-A1', 'R1-A2', 'R1-B1', 'R1-B2', 'R1-C1', 'R1-C2', 'R2-A1', 'R2-A2', 'R2-B1', 'R2-B2', 'R2-C1', 'R2-C2', 'R3-A1', 'R3-A2', 'R3-B1', 'R3-B2', 'R3-C1', 'R3-C2', 'R4-A1', 'R4-A2', 'R4-B1', 'R4-B2'];
  const lokasiRakOptions = lokasiRakList.map(
      (r) => `<option value="${r}">${r}</option>`
  ).join("");

  const { value: formValues } = await Swal.fire({
    title: "Tambah Bahan Ajar",
    width: 600,
    html: `
      <input id="kode" class="swal2-input" placeholder="Kode">
      <input id="judul" class="swal2-input" placeholder="Judul">
      <select id="kategori" class="swal2-select">
            <option value="">Pilih Kategori</option>${kategoriOptions}
      </select>
      <select id="upbjj" class="swal2-select">
            <option value="">Pilih UPBJJ</option>${upbjjOptions}
      </select>
      <select id="lokasiRak" class="swal2-select">
          <option value="">Pilih Lokasi Rak</option>${lokasiRakOptions}
      </select>
      <input id="harga" class="swal2-input" type="text" placeholder="Harga">
      <input id="qty" class="swal2-input" type="number" placeholder="Jumlah">
      <div style="text-align: left; font-size: 13px; color: #666; margin: 15px 0 8px 5px; font-weight: 600;">Catatan (Opsional):</div>
      <div id="catatanHTML" class="swal2-textarea" contenteditable="true" style="min-height: 100px; text-align: left; padding: 10px; font-size: 14px; overflow-y: auto; cursor: text; margin-top: 0;"></div>
    `,
    didOpen: () => {
        const hargaInput = document.getElementById('harga');
        hargaInput.addEventListener('input', function (e) {
            let value = this.value.replace(/[^0-9]/g, '');
            this.value = value ? parseInt(value, 10).toLocaleString('id-ID') : '';
        });
    },
    showCancelButton: true,
    confirmButtonText: "Simpan",
    cancelButtonText: "Batal",
    preConfirm: () => {
      return {
        kode: document.getElementById("kode").value.trim(),
        judul: document.getElementById("judul").value.trim(),
        kategori: document.getElementById("kategori").value,
        upbjj: document.getElementById("upbjj").value,
        lokasiRak: document.getElementById("lokasiRak").value,
        harga: Number(document.getElementById("harga").value.replace(/\./g, '')),
        qty: Number(document.getElementById("qty").value),
        catatanHTML: document.getElementById("catatanHTML").innerHTML.trim(),
        safety: 10,
      };
    },
  });

  if (formValues) {
    if (!formValues.kode || !formValues.judul) {
      Swal.fire("Gagal", "Semua field wajib diisi!", "error");
      return;
    }

    if (stok.value.some((i) => i.kode === formValues.kode)) {
      Swal.fire("Gagal", "Kode sudah terdaftar!", "error");
      return;
    }

    stok.value.push(formValues);
    Swal.fire("Berhasil", "Data bahan ajar ditambahkan!", "success");
  }
};

// =======================
// EDIT ITEM 
// =======================
const editItem = async (item) => {
  const upbjjOptions = upbjjList.value
    .map(
      (u) =>
        `<option value="${u}" ${u === item.upbjj ? "selected" : ""}>${u}</option>`
    )
    .join("");

  const kategoriOptions = kategoriList.value
    .map(
      (k) =>
        `<option value="${k}" ${k === item.kategori ? "selected" : ""}>${k}</option>`
    )
    .join("");
    
  const lokasiRakList = ['R1-A1', 'R1-A2', 'R1-B1', 'R1-B2', 'R1-C1', 'R1-C2', 'R2-A1', 'R2-A2', 'R2-B1', 'R2-B2', 'R2-C1', 'R2-C2', 'R3-A1', 'R3-A2', 'R3-B1', 'R3-B2', 'R3-C1', 'R3-C2', 'R4-A1', 'R4-A2', 'R4-B1', 'R4-B2'];
  if (item.lokasiRak && !lokasiRakList.includes(item.lokasiRak)) {
      lokasiRakList.push(item.lokasiRak);
  }
  const lokasiRakOptions = lokasiRakList.map(
      (r) => `<option value="${r}" ${r === item.lokasiRak ? "selected" : ""}>${r}</option>`
  ).join("");

  const { value: formValues } = await Swal.fire({
    title: "Edit Data Bahan Ajar",
    width: 600,
    html: `
      <input id="judul" class="swal2-input" value="${item.judul}">
      <select id="kategori" class="swal2-select">${kategoriOptions}</select>
      <select id="upbjj" class="swal2-select">${upbjjOptions}</select>
      <select id="lokasiRak" class="swal2-select">${lokasiRakOptions}</select>
      <input id="harga" class="swal2-input" type="text" value="${item.harga ? item.harga.toLocaleString('id-ID') : ''}">
      <input id="qty" class="swal2-input" type="number" value="${item.qty}">
      <div style="text-align: left; font-size: 13px; color: #666; margin: 15px 0 8px 5px; font-weight: 600;">Catatan:</div>
      <div id="catatanHTML" class="swal2-textarea" contenteditable="true" style="min-height: 100px; text-align: left; padding: 10px; font-size: 14px; overflow-y: auto; cursor: text; margin-top: 0;">${item.catatanHTML || ""}</div>
    `,
    didOpen: () => {
        const hargaInput = document.getElementById('harga');
        hargaInput.addEventListener('input', function (e) {
            let value = this.value.replace(/[^0-9]/g, '');
            this.value = value ? parseInt(value, 10).toLocaleString('id-ID') : '';
        });
    },
    showCancelButton: true,
    confirmButtonText: "Simpan Perubahan",
    cancelButtonText: "Batal",
    preConfirm: () => ({
      judul: document.getElementById("judul").value.trim(),
      kategori: document.getElementById("kategori").value,
      upbjj: document.getElementById("upbjj").value,
      lokasiRak: document.getElementById("lokasiRak").value,
      harga: Number(document.getElementById("harga").value.replace(/\./g, '')),
      qty: Number(document.getElementById("qty").value),
      catatanHTML: document.getElementById("catatanHTML").innerHTML.trim(),
    })
  });

  if (formValues) {
    Object.assign(item, formValues);
    Swal.fire("Berhasil", "Data diperbarui!", "success");
  }
};

// =======================
// DELETE ITEM
// =======================
const deleteItem = (item) => {
  Swal.fire({
    title: "Hapus?",
    text: `Data ${item.judul} akan dihapus!`,
    icon: "warning",
    showCancelButton: true,
    confirmButtonText: "Ya, hapus!",
    cancelButtonText: "Batal",
  }).then((result) => {
    if (result.isConfirmed) {
      stok.value = stok.value.filter((i) => i.kode !== item.kode);
      Swal.fire("Terhapus!", "Data telah dihapus.", "success");
    }
  });
};
</script>

<style scoped>
/* Transisi masuk saat tabel dirender */
table {
  animation: fadeIn 0.5s ease-in-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>