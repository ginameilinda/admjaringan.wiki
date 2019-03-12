     Gina Meilinda [D11161047]
## Konsep dan Prinsip Kerja Proxy Server
**Konsep Proxy Server** <br><br>
Proxy Server adalah server yang diletakkan di antara sebuah aplikasi client dan aplikasi server yang dihubungi. Aplikasi client tersebut bisa berupa browser web, client FTP, dan sebagainya. Sedangkan aplikasi server dapat berupa server web, server FTP, dan sebagainya. Proxy Server yang berada diantara aplikasi client dan aplikasi server tersebut dapat digunakan sebagai pengendali maupun monotoring lalu-lintas paket data yang melewatinya.<br><br>
**Prinsip Kerja Proxy Server**<br>
1. Pengguna benar-benar tidak mengetahui tentang keberadaan proxy ini, dan apapun konfigurasi pada sisi pengguna, selama proxy server ini berada pada jalur jaringan yang pasti dilalui oleh pengguna untuk menuju ke internet, maka pengguna pasti dengan sendirinya akan “menggunakan” proxy/cache ini.
2. Cara membuat transparent proxy adalah dengan membelokkan arah (redirecting) dari paket-paket untuk suatu aplikasi tertentu, dengan menggunakan satu atau lebih aturan pada firewall/router.
3. Prinsipnya setiap aplikasi berbasis TCP akan menggunakan salah satu port yang tersedia, dan firewall membelokkan paket yang menuju ke port layanan tertentu, ke arah port dari proxy yang bersesuaian.
4. Sebagai Contoh : Pada saat klient membuka hubungan HTTP (port 80) dengan suatu web server, firewall pada router yang menerima segera mengenali bahwa ada paket data yang berasal dari klien dengan nomor port 80.
5. Misal kita juga mempunyai satu HTTP proxy server yang berjalan pada port 3130.
6. Pada Firewall router kita buat satu aturan yang menyatakan bahwa setiap paket yang datang dari jaringan lokal menuju ke port 80 harus dibelokkan ke arah alamat HTTP proxy server port 3130. Akibatnya, semua permintaan web dari pengguna akan masuk dan diwakili oleh HTTP proxy server diatas.

## Installasi dan konfigurasi Proxy Server
_**Instalasi Squid Proxy**_<br>
`apt-get install squid 3`<br><br>

_**Konfigurasi Squid Proxy**_<br>
`nano /etc/squid/squid.conf`<br>
Lalu tekan `ctrl+w` lalu ketikan `cache_mgr` lalu ubah `cache_mgr [namadomain]` <br>
Lalu tekan `ctrl+w` lalu ketikan `visible_hostname` lalu uabh `visible_hostname [namadomain]` <br>
Lalu tekan `ctrl+w` lalu ketikan `cache_dir ufs /var` lalu hapus tanda `#` <br>
Lalu tekan `ctrl+w` lalu ketikan `cache_mem` lalu ubah `cache_mem 512 mb` <br>
Lalu tekan `ctrl+w` lalu ketikan `http_access deny all` lalu hapus tanda `#` <br>
Lalu tekan `ctrl+w` lalu ketikan `acl CONNECT` lalu tambahkan dibawahnya <br>

     acl local src 192.168.5.0/24 -> (sesuaikan dengan IP Server Network Anda)
     acl blokir dstdomain "/etc/squid3/blokir"
     acl blokkey url_regex -i "/etc/squid3/kata.txt"
     http_access deny blokir
     http_access deny blokkey
     http_access allow local
Sesudah itu save konfigurasinya dengan `ctrl+x` ketik `y` kemudian `Enter`.<br><br>

_**Membuat List Situs Blokir**_ <br>
Lalu masuk kedirektori Home buat sebuah _file text_ untuk membuat list situs yang ingin diblokir
<br>
`nano /home/user/`
<br>
`nano kata.txt`
<br>
Lalu isikan situs yang ingin diblokir
<br>
Sesudah itu save konfigurasinya dengan `ctrl+x` ketik `y` kemudian `Enter`.

## Testing Proxy Server
**Restart Service Squid Proxy**<br>
`/etc/init.d/squid restart`
<br><br>
**Setting Browser**<br>
     Buka browsernya lalu ke setting Proxy
     Pilih yang manual configuration 
     Lalu masukan IP Server dan Port Squid Proxy
Contoh IP Server 192.168.5.5 Port 3128<br>
Sesudah disetting coba buka situs yang tadi telah diblokir diserver apakah terblokir atau tidak.