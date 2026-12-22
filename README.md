# PROJECT JARINGAN GEDUNG EKSPEDISI MULTI-ZONA
📁 Implementasi EIGRP, EtherChannel, dan HSRP untuk Failover otomatis

🧠 Gedung ekspedisi multi-zona membutuhkan jaringan komputer yang stabil untuk mendukung kegiatan di setiap area, seperti lobi, ruang kerja, gudang, dan pelayanan. Semakin banyak perangkat yang terhubung, maka dibutuhkan sistem jaringan yang mampu menjaga koneksi tetap berjalan meskipun terjadi gangguan pada salah satu perangkat atau jalur.
 
Apabila jaringan hanya menggunakan satu jalur tanpa sistem cadangan, maka ketika terjadi gangguan pada router atau link, seluruh aktivitas jaringan dapat terhenti. Oleh karena itu, dibutuhkan EIGRP sebagai routing protocol yang mampu memilih jalur alternatif dengan cepat. Selain itu, EtherChannel diterapkan untuk menggabungkan beberapa link sehingga bandwidth menjadi lebih besar dan koneksi menjadi lebih stabil.
 
Untuk menjaga ketersediaan gateway, diterapkan HSRP agar router cadangan dapat mengambil alih secara otomatis ketika router utama mengalami gangguan. Mekanisme ini disebut failover. Dengan adanya EIGRP, EtherChannel, dan HSRP, diharapkan jaringan pada Gedung Ekspedisi Multi-Zona menjadi lebih handal, efisien, dan tetap terhubung secara berkelanjutan.

⌨️ [TOPOLOGI JARINGAN](Capturemin.PNG)


📂 Perangkat yang digunakan:

-Router(2) = 1,gateway aktif HSRP 2,gateway siaga HSRP(cadangan)
-Switch-Core(2) = 1,utama 2,cadangan
-Switch-Akses(4) = 1,Zona A(Gudang Utama) 2,Zona B(Administrasi) 3,Zona C(Sortir Paket) 4,Zona D(Keamanan)
-Server = Server Database & Aplikasi Ekspedisi
-PC (4) = Bekerja Di Setiap Zona

🛠️ Teknologi yang Digunakan:

-Cisco
-Vlan
-Eigrp
-Etherchannel
-HSRP & Mekanisme Failover

Cara Pengujian:

- pengujian HSRP-Mekanisme Failover Gateway
Tujuan: Memverifikasi bahwa jika router utama (R1) mati, terjadi failover otomatis di mana R2 mengambil alih peran gateway tanpa mengubah pengaturan IP pada perangkat pengguna.

Langkah:

1. Cek status HSRP di R1 dan R2 dengan perintah:  show standby brief . Catat router mana yang berstatus Active dan Standby

2. Dari PC di zona B, jalankan perintah ping berkelanjutan:  ping -t 8.8.8.8 

3. Matikan R1 secara tiba-tiba untuk mensimulasikan kegagalan

4. Perhatikan perubahan status HSRP pada R2 dengan perintah:  show standby brief 

5. Nyalakan kembali R1 dan amati perubahannya

Hasil Yang Diharapkan:

- Saat R1 aktif → R1 = Active, R2 = Standby

- Saat R1 dimatikan → R2 berubah menjadi Active dalam waktu kurang dari 10 detik, ping dari PC tetap berjalan tanpa perlu mengubah alamat gateway  Ini adalah mekanisme failover yang berfungsi

- Saat R1 dihidupkan kembali → R1 kembali menjadi Active karena prioritasnya lebih tinggi dan preemption aktif

- Pengujian EtherChannel
Tujuan: Memastikan jika satu kabel terputus, lalu lintas tetap berjalan melalui jalur lain dalam kelompok EtherChannel.

Langkah:

1. Dari PC di zona A, lakukan ping terus-menerus ke PC di zona B:  ping -t 192.168.20.10 

2. Di SW-Core1, matikan salah satu port yang tergabung dalam Port-Channel 1

3. Amati hasil ping

Hasil yang Diharapkan: 

- Ping hanya berhenti sesaat (1–2 detik), kemudian berjalan normal kembali

- Perintah  show etherchannel summary  menunjukkan salah satu port dalam status  down  tetapi Port-Channel tetap dalam status  P (bundel berfungsi) 

Pengujian EIGRP-Jalur Alternatif Antar-Zona
Tujuan: Memastikan EIGRP dapat menemukan dan beralih ke jalur alternatif secara otomatis ketika jalur utama terputus.

Langkah:

1. Catat tabel perutean pada R1 dengan perintah:  show ip route 

2. Matikan antarmuka utama yang menghubungkan R1 ke switch inti

3. Periksa kembali tabel rute beberapa saat kemudian:  show ip route 

4. Lakukan ping antar zona untuk memastikan konektivitas masih terjaga

Hasil Yang Diharapkan:
- Sebelum diputus: jalur langsung tercantum dalam tabel rute dengan metrik tertentu

- Sesudah diputus: EIGRP menghapus jalur yang gagal dan memasang jalur

No	Nama Perangkat	Jumlah	Fungsi
1	Router	1	Gateway utama
2	SW-Core	1	Switch pusat/inti
3	SW-A	1	Switch akses — Zona A
4	SW-B	1	Switch akses — Zona B
5	Server	1	Server database & data
6	PC 1–4	4	Komputer kerja pengguna



📕 Daftar Pustaka
 
Arief, S. (2019). Jaringan Komputer: Konsep dan Implementasi. Bandung: Pustaka Setia.
 
Cisco Systems. (2021). Cisco IOS IP Routing: EIGRP Configuration Guide. Diakses dari https://www.cisco.com
 
Cisco Systems. (2021). Configuring EtherChannel. Diakses dari https://www.cisco.com
 
Cisco Systems. (2021). Hot Standby Router Protocol (HSRP) — Failover Configuration Guide. Diakses dari https://www.cisco.com
 
Direktorat Pembinaan SMK. (2020). Modul Pembelajaran Jaringan Komputer Berbasis Cisco. Jakarta: Kementerian Pendidikan dan Kebudayaan.
 
Hendrawan, D. (2018). Teknologi VLAN dan Penerapannya pada Jaringan Lokal. Jurnal Teknologi Informasi, 12(2), 45–52.
 
Ibrahim, M. (2020). Perancangan dan Konfigurasi Jaringan Komputer. Yogyakarta: Andi Offset.
 
Nasution, H. (2019). Analisis Perbandingan Protokol Perutean EIGRP dan Mekanisme Failover HSRP. Jurnal Ilmiah Teknik Elektro Komputer dan Informatika, 5(3), 211–218.
 
Widodo, P. (2018). Manajemen Jaringan Komputer.
 Jakarta: Erlangga.

Sutanto, B. (2020). Konfigurasi Jaringan Cisco untuk SMK. Surakarta: CV Jaringan Teknik.

 






