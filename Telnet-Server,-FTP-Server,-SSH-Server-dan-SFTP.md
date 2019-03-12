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

## Konsep SSH dan SFTP
**Konsep SSH**
<br>
Jika saat ini Anda menggunakan Linux atau Mac, maka bukan perkara yang sulit saat menggunakan SSH. Bilamana Anda menggunakan Windows, maka Anda perlu memiliki SSH client untuk membuka koneksi SSH. SSH client yang paling banyak digunakan adalah PuTTY. Informasi selengkapnya bisa Anda baca di sini. Untuk pengguna Mac dan Linux, buka program terminal dan kemudian ikuti prosedurnya. SSH command terdiri atas 3 bagian berbeda.<br><br>
`ssh {user}@{host}`
<br><br>
Command SSH key memberi perintah pada sistem Anda bahwa Anda ingin membuka Koneksi Secure Shell yang dienkripsi. {user} merujuk pada akun yang ingin Anda akses. Misalnya, Anda ingin mengakses pengguna root, yang pada dasarnya sama untuk administrator sistem dengan hak lengkap untuk memodifikasi apa pun pada sistem. {host} merujuk pada komputer yang ingin Anda akses. Bisa jadi ini adalah alamat IP (misalnya, 244.235.23.19) atau nama domain (misalnya, www.xyzdomain.com).
<br><br>
Pada saat Anda menekan tombol Enter, Anda akan diminta untuk memasukkan password untuk akun yang diminta. Ketika Anda mengetikkan password, Anda tidak akan melihat apa pun di layar. Padahal, password Anda sedang ditransmisikan. Setelah memasukkan password, tekan tombol Enter sekali lagi. Jika password yang Anda masukkan sudah benar, maka akan muncul jendela terminal remote.
<br><br>
**Konsep SFTP**
<br>
SFTP (Secure File Transfer Protocol), SFTP ini sama seperti FTP yaitu sebagai metode yang digunakan untuk mentransfer file atau berbagai data melalui sebuah jaringan. Hanya saja SFTP ini mentransfer file melalui SSH dan tentunya menggunakan port dari ssh yaitu 22. Sesuai dengan nama nya yaitu SFTP (Secure File Transfer Protocol) dikarenakan protocol ini dirancang untuk melakukan manajemen file, transfer file dan fungsi akses lain yang lebih aman dari protocol sebelumnya yaitu FTP. Jika kalian tahu, SFTP ini adalah kombinasi dari FTP dan SCP, sehingga terdapat kombinasi fleksibilitas FTP dan keamanan SCP.
<br><br>
Ini suatu pembaruan yang sangat bagus dari pendahulunya yaitu FTP (File Transfer Protocol), yang digunakan hanya untuk melakukan transfer file atau data saja. Dan dibandingkan dengan protocol sebelumnya yaitu SCP, SFTP ini memungkinkan kita dapat melakukan remote file atau dapat dikatakan protocol transfer file jarak jauh dengan metode ssh. Sedangkan SCP (Secure Copy) ini adalah sebuah protocol dan didalamnya juga terdapat program untuk melakukan penyalinan yang aman.
<br><br>
Jadi dengan adanya kombinasi antara FTP dan SCP ini kita dapat melakukan transfer file dengan terjamin keamanannya, dan juga kita dapat memungkinkan melakukan remote file atau dapat dikatakan transfer file jarak jauh. Jadi SFTP ini merupakan sebagai penyedia layanan yang menyediakan akses file, transfer file, dan fungsi manajemen diatas data yang terpercaya dan bahkan manipulasi file. Sedangkan SCP ini digunakan untuk memberikan transfer data yang kedap dari gangguan, karena SCP mempunyai program yang dapat melakukan penyalinan aman.

## Instalasi dan Konfigursi SSH dan SFTP

**Instalasi dan Konfigursi SSH**
<br>
Secara default SSH sudah terinstall di Ubuntu Server, jika belum install dengan perintah.<br>
`apt-get install openssh-server`

      $ sudo apt-get install ssh
      $ sudo nano /etc/ssh/sshd_config
Sudah berhasil masuk ke SSH Server, namun masih menggunakan port yang default (22), biasanya para administrator system mengubah no port yang sedikit susah untuk ditebak misalkan port 4012.
<br><br>
**Mengubah port default ssh server**

      nano /etc/ssh/sshd_config
      Port 4012 #baris 5 PermitRootLogin no #baris 28
Tujuan dari itu adalah supaya user root tidak diperbolehkan login pada SSH. Kemudian restart SSHnya.<br>
`/etc/init.d/ssh restart`
<br>Setelah itu langsung dicoba dari SIS client.
<br><br>
**Instalasi dan Konfigursi SFTPD**
<br>
Instalasi SFTPD.<br>
`apt-get install proftpd`
<br>
Pilih “stand alone” ketika muncul pilihan saat installasi. Setelah terinstall, pastikan kita sudah masuk sebagai akun `root`, edit file `/etc/proftpd/proftpd.conf`.
<br>
Ubah ServerName dengan domain atau IP Server.
<br>
`ServerName "domain/IP"`
<br>
Hilangkan `#` pada DefaultRoot. Sesudah itu save konfigurasinya dengan `ctrl+x` kemudian `y` dan `Enter`.
<br><br>
**Configure SFTP Access with ProFTPd**
<br>
Buat file konfigurasi untuk dapat mengaktifkan SFTP pada folder conf.d/.
<br>
nano /etc/proftpd/conf.d/sftp.conf
<br>
Konfigurasinya hampir sama dengan Apache, kalau sudah terbiasa mengkonfigurasi Apache maka ini akan jadi sangat mudah, kalau belum pernah pun juga akan mudah.