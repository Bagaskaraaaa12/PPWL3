1. Sistem Konfigurasi
Pada Tailwind CSS versi 3, pengaturan seperti tema, ekstensi warna, serta file yang diproses dilakukan melalui berkas tailwind.config.js. Sebaliknya, pada versi 4 pendekatannya berubah menjadi lebih berorientasi pada CSS (CSS-first), sehingga konfigurasi dasar tidak lagi wajib menggunakan file JavaScript dan dapat dilakukan langsung melalui directive di dalam file CSS.

2. Metode Aktivasi Framework
Di Tailwind v3, untuk mengaktifkan seluruh fitur framework diperlukan tiga directive utama, yaitu @tailwind base;, @tailwind components;, dan @tailwind utilities;. Pada versi 4, proses ini disederhanakan dengan cukup menggunakan satu baris @import "tailwindcss";, sehingga penulisannya lebih praktis dan minimal.

3. Mesin dan Performa
Versi 4 membawa pembaruan pada sisi engine yang membuat proses kompilasi lebih cepat dan efisien dibandingkan versi sebelumnya. Optimalisasi ini berdampak pada waktu build yang lebih singkat serta pengalaman pengembangan yang lebih responsif, termasuk saat menggunakan Play Tailwind.

Ketika sebuah elemen diberi class seperti bg-blue-600, warna latar akan mengisi area dalam elemen tersebut. Secara konsep box model, background mencakup bagian content dan padding karena kedua bagian tersebut berada di dalam batas border elemen.

Sebaliknya, background tidak memengaruhi margin, karena margin terletak di luar batas elemen dan berfungsi sebagai jarak antar elemen. Background juga tidak mengisi outline, sebab outline berada di luar border dan tidak termasuk area internal yang dapat diberi warna latar.

praktikum 7 : https://drive.google.com/file/d/1k0-FE8nG5PxjnyfGfe0z8uYjKZP2Geyr/view?usp=sharing

praktikum 8 : https://drive.google.com/file/d/1y6JeFT5Q0G4_wyYDCxMysHzSFzmrpEwD/view?usp=sharing
