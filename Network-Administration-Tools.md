     Gina Meilinda [D11161047]

Administrator yaitu seorang atau sebuah tim yang bertindak sebagai pengatur dalam suatu jaringan. Mengadministrasi server dalam jaringan adalah suatu pekerjaan seorang administrator dimana administrator tersebut mempunyai tugas sebagai berikut.
1. Membuat server.
2. Mengelola jaringan yang tersambung dengan server.
3. Memonitor jaringan.
4. Mengamankan jalannya transfer data dalam jaringan.

<br>Beberapa tanggung jawab jabatan admin jaringan antara lain.
1. Memastikan keamanan jaringan (security).
2. Mengatur pengguna.
3. Mengatur cadangan data.
4. Troubleshooting atau penanganan masalah.
5. Updating.

## **Tools yang Dipakai untuk Administrasi Jaringan**

1. SSH, sebuah protokol jaringan kriptografi untuk komunikasi data yang aman, login antarmuka baris perintah, perintah eksekusi jarak jauh, dan layanan jaringan lainnya antara dua jaringan komputer.
2. Telnet, kepanjangan dari Telecommunications Network Protocol berfungsi mengontrol dan mengakses komputer dari jarak yang jauh melalui jaringan internet.
3. FTP, suatu protokol jaringan yang berfungsi untuk tukar-menukar data (file) dalam sebuah jaringan yang menggunakan TCP koneksi. FTP sering di gunakan dalam pengaplikasiannya untuk melakukan upload dan download data di server, FTP Berjalan pada port 21 (default).
4. DNS, kependekan dari Domain Name Server atau Domain Name System. DNS dapat diartikan system untuk menerjemahkan ip pada domain/alamat website atau sebaliknya menerjemahkan ip pada domain/alamat website.
5. Web Proxy, suatu aplikasi yang menjadi perantara antara client dengan server, sehingga client tidak akan berhubungan langsung dengan server-server yang ada di Internet. Web Proxy juga berfungsi untik memberikan control atau hak akses kepada pengguna.
6. DHCP, Dynamic Configuration Protocol adalah layanan yang secara otomatis memberikan nomor IP kepada komputer yang memintanya. Komputer yang memberikan nomor IP disebut sebagai DHCP server, sedangkan komputer yang meminta nomor IP disebut sebagai DHCP Client.

## **Installasi Tools**

     a. Ubuntu Server 16.04
     b. Intallasi Ubuntu Server 16.04 

Langkah pertama adalah memasukan DVD installer Ubuntu Server 16.04 kedalam komputer. Ubah setting bios anda supaya prioritas device boot memilih DVD lebih dulu dibandingkan harddisk. Apabila anda menggunakan VM, anda bisa menggunakan file iso yang sudah anda unduh tanpa harus menuliskan terlebih dahulu ke DVD.Beberapa sistem virtualisasi memiliki opsi tambahan untuk mengaktifkan file ISO yang sudah anda pilih agar dimount oleh VM. 

1. Pilihan Installasi 
2. Pilih Bahasa Untuk Intallasi 
      Langkah berikutnya adalah pemilihan bahasa untuk instalasi. Kita akan menggunakan Bahasa Inggris untuk tutorial ini.
3. Pilihan Lokasi 
      Menu selanjutnya adalah pemilihan lokasi. Karena Indonesia tidak ada di daftar utama saya akan memilih **Other - Asia - Indonesia**.
4. Locale 
      Pilihan berikutnya adalah Locale. Saya akan menggunakan locale English (US).
5. Konfigurasi Keyboard 
      Menu berikutnya meminta kita untuk mengkonfigurasi keyboard. Kita meminta installer Ubuntu untuk tidak mendeteksi Keyboard yang kita gunakan dengan memilih **No**. Asal keyboard kita pilih **English (US)**.Layout keyboard kita pilih **English (US)**.
6. Deteksi Hardware 
       Installer ubuntu melakukan deteksi hardware.
7. Konfigurasi Hostname 
      Sekarang kita akan mengkonfigurasi hostname untuk server Ubuntu kita. Anda bisa memasukkan nama yang akan anda gunakan untuk server ini.
8. Memasukkan Informasi User 
      Sekarang kita akan memasukkan informasi user pertama di server Ubuntu kita. User pertama ini adalah akan memiliki akses setara root lewat sudo. User ini bisa melakukan command apapun lewat sudo. 
9. Nama Lengkap Pengguna 
10. Username 
11. Password 
      Masukkan username yang akan anda gunakan. Anda bisa menggunakan username admin / administrator atau user lain.
12. Konfirmasi Password 
13. Enkripsi Direktori Home 
14. Konfigurasi Timezone 
15. Partisi 
      Untuk partisi disk kita akan menggunakan seluruh disk yang dibantu oleh installer (guided) dan menggunakan LVM. Pilih **Guided – Use entire disk and set up LVM -Pilih disk yang akan dipartisi-Yes-Masukkan space disk yang ingin anda gunakan untuk instalasi ini, saya menggunakan seluruh disk. Anda bisa memilih untuk menggunakan ukuran lebih kecil dari ukuran total disk anda jika dibutuhkan- Yes**.
16. Konfigurasi Proxy 
17. Log instalasi 
18. Konfigurasi Update 
19. Memilih Software Yang Akan Di Install 
      Anda bisa memilih berbagai macam group paket server untuk di install di server ini. Di tutorial ini kita hanya akan melakukan instalasi **standard system utilities dan OpenSSH Server**.
20. Instalasi Boot Loader 
21. Instalasi Selesai 
      Instalasi selesai, keluarkan DVD installer Ubuntu Server atau unmount ISO dari VM Ubuntu Server anda. Pilih continue.
      Installer akan melakukan kegiatan bersih-bersih file installer sebelum reboot.
22. Menu Boot Loader 
      Komputer akan boot dari harddisk setelah DVD / iso kita unmount. Anda bisa membiarkan menu boot loader untuk memilih opsi default.
23. Login Prompt Ubuntu Server 16.04 

## **Updating Installasi dan Pemeriksaan Service**

     Untuk Update package gunakan printah apt-get update.