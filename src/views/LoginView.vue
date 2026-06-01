<template>
  <!-- Pembungkus Utama (Menggantikan <body>) -->
  <div class="relative overflow-hidden w-full bg-[#f0f8ff] font-['Roboto',_sans-serif] min-h-screen flex items-center justify-center m-0">
    
    <!-- Elemen Wave (Gelombang) di bagian bawah -->
    <svg viewBox="0 0 1440 320" class="absolute bottom-0 left-0 w-full z-0 drop-shadow-lg pointer-events-none" preserveAspectRatio="none" style="height: 40vh; min-height: 250px;">
        <!-- Gelombang Biru (Latar) -->
        <path fill="#1e3a8a" fill-opacity="1" d="M0,160L48,176C96,192,192,224,288,213.3C384,203,480,149,576,144C672,139,768,181,864,197.3C960,213,1056,203,1152,176C1248,149,1344,107,1392,85.3L1440,64L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z"></path>
        <!-- Gelombang Oranye (Depan) - Warnanya bisa diubah di bagian 'fill' ini -->
        <path fill="#f97316" fill-opacity="0.9" d="M0,256L48,229.3C96,203,192,149,288,149.3C384,149,480,203,576,213.3C672,224,768,192,864,170.7C960,149,1056,139,1152,149.3C1248,160,1344,192,1392,208L1440,224L1440,320L1392,320C1344,320,1248,320,1152,320C1056,320,960,320,864,320C768,320,672,320,576,320C480,320,384,320,288,320C192,320,96,320,48,320L0,320Z"></path>
    </svg>

    <!-- Wrapper Card Login -->
    <div class="z-10 w-full max-w-md px-4 relative">
        <div class="bg-white rounded-3xl shadow-2xl p-8 sm:p-10 floating-card border border-gray-100">
            
            <!-- Logo & Judul -->
            <div class="text-center mb-8">
                <div class="bg-blue-50 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4 border-2 border-blue-100 shadow-inner">
                    <i class="fa-solid fa-book-open text-3xl text-blue-900"></i>
                </div>
                <h2 class="text-3xl font-bold text-blue-900 mb-1 m-0">SITTA-UT</h2>
                <p class="text-gray-500 text-sm font-medium">Sistem Informasi Tracking & Bahan Ajar</p>
            </div>

            <!-- Form Container -->
            <div class="form-container">
                <form @submit.prevent="handleLogin" class="space-y-5">
                    
                    <!-- Input Email -->
                    <div>
                        <label for="email" class="block text-sm font-semibold text-gray-600 mb-1.5 text-left">Email Akses</label>
                        <div class="relative">
                            <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
                                <i class="fa-solid fa-envelope text-gray-400"></i>
                            </div>
                            <!-- v-model ditambahkan di sini -->
                            <input 
                                type="email" 
                                id="email" 
                                v-model="email"
                                placeholder="Contoh: admin@ut.ac.id" 
                                class="w-full pl-10 pr-4 py-3 rounded-lg border border-gray-300 bg-gray-50 focus:bg-white focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all m-0 text-sm shadow-none"
                                required
                            >
                        </div>
                    </div>

                    <!-- Input Password -->
                    <div>
                        <label for="password" class="block text-sm font-semibold text-gray-600 mb-1.5 text-left">Kata Sandi</label>
                        <div class="relative">
                            <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none">
                                <i class="fa-solid fa-lock text-gray-400"></i>
                            </div>
                            <!-- v-model ditambahkan di sini -->
                            <input 
                                type="password" 
                                id="password" 
                                v-model="password"
                                placeholder="Masukkan password Anda" 
                                class="w-full pl-10 pr-4 py-3 rounded-lg border border-gray-300 bg-gray-50 focus:bg-white focus:ring-2 focus:ring-blue-500 focus:border-blue-500 outline-none transition-all m-0 text-sm shadow-none"
                                required
                            >
                        </div>
                        <div class="flex justify-end mt-2">
                            <!-- @click.prevent disambungkan -->
                            <a href="#" @click.prevent="showForgotPassword" class="text-xs text-blue-600 hover:text-orange-500 font-medium transition-colors">Lupa Password?</a>
                        </div>
                    </div>

                    <!-- Tombol Login -->
                    <button 
                        type="submit" 
                        class="w-full bg-orange-500 hover:bg-orange-600 text-white font-bold py-3.5 px-4 rounded-lg shadow-md hover:shadow-lg transition-all transform hover:-translate-y-0.5 flex items-center justify-center gap-2 mt-6 border-none"
                    >
                        <i class="fa-solid fa-right-to-bracket"></i> Masuk Sistem
                    </button>
                </form>
            </div>

            <!-- Garis Pemisah -->
            <div class="mt-8 mb-6 border-t border-gray-100"></div>

            <!-- Links Register -->
            <div class="text-center mt-0">
                <p class="text-sm text-gray-500 m-0">
                    Belum memiliki akses? 
                    <!-- @click.prevent disambungkan -->
                    <a href="#" @click.prevent="showRegister" class="text-orange-500 hover:text-orange-600 font-bold transition-colors text-sm ml-1 no-underline">
                        Buat Akun Baru
                    </a>
                </p>
            </div>
            
        </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";
// Sesuaikan kembali path ini jika struktur foldermu berbeda
import usersData from "../json/users.json";
import Swal from "sweetalert2";
import { useRouter } from "vue-router";

const router = useRouter();

// reactive form state
const email = ref("");
const password = ref("");

// login logic (TIDAK ADA YANG DIUBAH)
const handleLogin = () => {
  const user = usersData.users.find(
    u => u.email === email.value && u.password === password.value
  );

  if (user) {
    localStorage.setItem("namaUser", user.nama);

    Swal.fire({
      title: "Login Berhasil!",
      text: `Selamat datang, ${user.nama}!`,
      icon: "success",
      confirmButtonText: "Lanjutkan",
    }).then(() => {
      router.push("/dashboard"); // Vue Router navigation
      console.log("router is ", router);

    });

  } else {
    Swal.fire({
      title: "Login Gagal!",
      text: "Email atau password salah. Silakan coba lagi.",
      icon: "error",
      confirmButtonText: "OK",
    });
  }
};

// popups logic (TIDAK ADA YANG DIUBAH)
const showForgotPassword = () => {
  Swal.fire({
    title: "Lupa Password?",
    text: "Silakan hubungi admin UT untuk reset password.",
    icon: "info"
  });
};

const showRegister = () => {
  Swal.fire({
    title: "Buat Akun Baru",
    text: "Kunjungi laman MyUT untuk membuat akun baru.",
    icon: "question"
  });
};
</script>

<style scoped>
/* Animasi Card Mengambang */
.floating-card {
    animation: float 6s ease-in-out infinite;
}

@keyframes float {
    0% { transform: translateY(0px); }
    50% { transform: translateY(-8px); }
    100% { transform: translateY(0px); }
}
</style>