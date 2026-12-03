# PROJECT JARINGAN GEDUNG EKSPEDISI MULTI-ZONA
Mengimplementasikan EIGRP, EtherChannel, dan HSRP untuk Failover otomatis

Penggunaan jaringan nirkabel (Wi-Fi) saat ini sudah menjadi kebutuhan utama di berbagai lingkungan seperti perkantoran, kampus, sekolah, gedung bertingkat, maupun area publik. Seiring bertambahnya jumlah pengguna dan luasnya cakupan area yang harus dilayani, satu titik akses (Access Point) saja sering kali tidak mencukupi. Diperlukan banyak AP yang bekerja secara terkoordinasi untuk menjamin cakupan sinyal yang merata di seluruh area.
 
Masalah yang sering muncul saat menggunakan banyak AP secara terpisah antara lain: pengguna harus berpindah jaringan secara manual saat bergerak antar area, terjadi putus koneksi saat berpindah dari satu AP ke AP lain, pengaturan setiap AP harus dilakukan satu per satu sehingga tidak efisien, serta kemungkinan terjadinya interferensi antar AP yang berdampingan.
  
Teknologi CAPsMAN (Controlled Access Point System Manager) yang dikembangkan oleh MikroTik memungkinkan manajemen terpusat terhadap banyak Access Point sekaligus. Ditambah dengan fitur Seamless Roaming, pengguna dapat berpindah dari satu AP ke AP lain tanpa putus koneksi, seolah-olah terhubung ke satu jaringan Wi-Fi yang sama. Proyek ini bertujuan untuk merancang dan mengimplementasikan jaringan Wi-Fi terpusat tersebut agar layanan internet menjadi stabil, efisien, dan nyaman digunakan di area yang luas.

[TOPOLOGI JARINGAN](Capturemin.PNG)


Perangkat yang digunakan:
-Router(2) = 1,gateway aktif HSRP 2,gateway siaga HSRP(cadangan)
-Switch-Core(2) = 1,utama 2,cadangan
-Switch-Akses(4) = 1,Zona A(Gudang Utama) 2,Zona B(Administrasi) 3,Zona C(Sortir Paket) 4,Zona D(Keamanan)
-Server = Server Database & Aplikasi Ekspedisi
-PC (4) = Bekerja Di Setiap Zona

Teknologi yang Digunakan
-Cisco
-Vlan
-Eigrp
-Etherchannel
-HSRP & Mekanisme Failover






