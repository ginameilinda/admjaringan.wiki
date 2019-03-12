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