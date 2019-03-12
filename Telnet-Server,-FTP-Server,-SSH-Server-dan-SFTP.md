     Gina Meilinda [D11161047]
## Konsep Remote Connection
Remote server adalah server yang anda akses sebagai bagian dari proses client tanpa membuka koneksi terpisah, berbeda, ataupun langsung. SQL Server mengatur komunikasi antar server menggunakan RPC. SQL Server yang client terkoneksi oleh client yang bersangkutan membuka koneksi lain ke remote server dan mengajukan permintaan stored procedure ke remote server. Setiap hasil yang dikirim melewati server local, yang mana nantinya juga akan melewatkan hasilnya ke aplikasi client yang memulainya.

## Contoh-Contoh Remote Connection
1. Pengguna yang memanggil ke jaringan dari rumah menggunakan modem analog atau koneksi ISDN akan mendial ke server akses remote. Setelah pengguna dikonfirmasi ia dapat mengakses drive dan printer bersama seolah-olah ia secara fisik terhubung ke LAN kantor.
2. FTP Server ini merupakan server yang bertindak sebagai protokol pada internet untuk memungkinkan setiap pengguna agar bisa melakukan transfer dan pertukaran file dengan sebuah server dalam jaringan internet.

## Instalasi dan konfigurasi Telnet

     sudo apt-get update
     sudo apt-get -y install telnetd
Jika installasi sudah selesai, maka sudah bisa me-remote server dari client. Untuk me-remote server, bisa menggunakan terminal jika sistem operasi client yang digunakan adalah Linux. Namun jika sistem operasi client yang digunakan adalah Windows, bisa memanfaatkan aplikasi Putty. Berikut pengujian saat menggunakan client Linux Ubuntu.<br><br>

**_Merubah Default Port Telnet_**
<br>
Secara default, telnet menggunakan port 23. Jika menggunakan port default tersebut, maka kemungkinan orang-orang yang tidak bertanggung jawab membobol server akan sangat besar, karena semua orang tahu pasti bahwa port default yang digunakan telnet adalah 23. Untuk itu, sangat disarankan merubah port default telnet dengan alasan keamanan.
<br>
`nano /etc/services`
<br>
Perintah pertama (`nano /etc/services`) digunakan untuk mengedit file `/etc/services`, pada file ini akan merubah port telnet dari 23 menjadi 29. Cari pada bagian yang ditunjukkan dengan teks warna hijau. Untuk mempercepat pencarian, gunakan fasilitas pencarian dengan menekan tombol kombinasi `ctrl+w` kemudian ketikkan kata kunci pencarian dengan telnet. Selanjutnya rubah angka 23 menjadi 29. Simpan perubahan yang dilakukan `crtl+x` kemudian yes, dan restart komputer dengan perintah kedua ( reboot ).

## Testing Telnet

     sudo /etc/init.d/xinetd status
     telnet serverip
     telnet 29/tcp
     sudo /etc/init.d/xinetd restart

## Konsep FTP Server
Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut.
<br><br>
Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client. Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.

## Instalasi dan Konfigurasi FTP Server
Masuklah sebagai root dengan perintah `sudo su`, lalu install aplikasi vsftpd dengan perintah `apt-get install vsftpd`.<br><br>
Instal aplikasi NFS dengan perintah `apt-get install nfs-kernel-server`.<br><br>

_**Mengubah alamat IP**_<br>
Ketikkan perintah berikut di terminal.<br>
`nano /etc/network/interfaces`
<br>
Lalu masukkan alamat IP yang akan digunakan untuk proxy server.
<br>
Edit isi file sesuai dengan gambar diatas, untuk alamat IP sesuaikan dengan alamat IP yang kalian butuhkan.
<br><br>
_**Restart Network**_<br>
Langkah selanjutnya merestart jaringan agar IP pada Ubuntu berubah, ketikan perintah <br>
`/etc/init.d/networking restart`
<br>pada terminal untuk merestart jaringan.
<br><br>
_**Mengkonfigurasi file vsftpd**_<br>
Masuklah pada direktori squid lalu buka file konfigurasi squid dengan mengetikan perintah `nano /etc/vsftpd.conf`.<br><br>
Lalu cari baris `allow anonymous FTP` dengan kombinasi tombol `Ctrl+W`, disable anonymous agar anonymous user tidak bisa masuk dan pastikan tidak ada tanda pagar di depan `anonymous_enable=NO`. 
<br><br>
_**Start Service FTP untuk Menjalankan vsftpd**_<br>
Ketikkan perintah `/etc/init.d/vsftpd start` untuk menjalankan vsftpd.
<br><br>
_**Buat sebuah file bernama ftp1.txt pada direktori /srv/ftp**_<br>
Langkah selanjutnya masuk pada direktori `/srv/ftp` dan buat file bernama `ftp1.txt`.
<br>
Lalu isi file sesuai keinginan.
<br><br>
_**Membuat layanan Authenticated FTP**_<br>
Langkah selanjutnya membuat layanan authenticated FTP untuk memberikan hak akses pada user yang diizinkan. Lalu isi data untuk user yang diberi hak akses.
<br><br>
_**Restart service vsftpd**_<br>
Restart jaringan pada vsftpd dengan perintah `/etc/init.d/vsftpd restart`.

## Testing FTP
Buka web browser lalu ketikkan <br>
`ftp://domain_anda` atau `ftp://no_IP`
<br>
Masukkan username dan password user yang telah dibuat sebelumnya, jika berhasil maka bisa masuk ke dalam home user tersebut.