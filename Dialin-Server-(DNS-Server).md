     Gina Meilinda [D11161047]

## Prinsip kerja DNS

Sebelum mengetahui cara kerja DNS, perlu diketahui bahwa pengelola DNS terdiri dari 3 komponen, yaitu.
1. DNS resolver : adalah klien yang merupakan komputer pengguna, pihak yang membuat permintaan DNS dari suatu program aplikasi.
2. Recursive DNS server : adalah pihak yang melakukan pencarian melalui DNS berdasarkan permintaan resolver, kemudian memberikan jawaban pada resolver tersebut.
3. Authoritative DNS server : pihak yang memberikan respon setelah recursive melakukan pencarian. Respon dapat berupa sebuah jawaban maupun delegasi ke DNS server lainnya.

DNS resolver melakukan pencarian alamat host pada file HOSTS. Jika alamat host yang dicari sudah ditemukan dan diberikan, maka proses selesai. DNS resolver melakukan pencarian pada data cache yang sudah dibuat oleh resolver untuk menyimpan hasil permintaan sebelumnya. Bila ada, kemudian disimpan dalam data cache lalu hasilnya diberikan dan selesai. DNS resolver melakukan pencarian pada alamat server DNS pertama yang telah ditentukan oleh pengguna. Server DNS ditugaskan untuk mencari nama domain pada cache-nya. Apabila nama domain yang dicari oleh server DNS tidak ditemukan, maka pencarian dilakukan dengan melihat file database (zones) yang dimiliki oleh server.Apabila masih tidak ditemukan, pencarian dilakukan dengan menghubungi server DNS lain yang masih terkait dengan server yang dimaksud. Jika sudah ditemukan kemudian disimpan dalam cache lalu hasilnya diberikan ke client (melalui web browser).

## Instalasi dan konfigurasi DNS Server

**Instalasi dan Konfigurasi DNS Server Pada Ubuntu Server 16**
<br><br>_**Konfigurasi IP Address**_<br>
`nano /etc/network/interfaces`
<br>Isilah kofigurasi IP Address seperti dibawah <br>
`#The primary network interface`<br>
`auto enp0s3`<br>
`iface enp0s3 inet static [Alamat Ip Server]`<br>

     address 192.168.5.5
     netmask 255.255.255.0
     network 192.168.5.0
     dns-nameservers 192.168.5.5
     dns-search bem.poltektedc.org
`auto enp0s8` <br>
`iface enp0s8 inet dhcp [Alamat Ip ISP Untuk Koneksi ke Internet]`<br><br>
_**Install DNS Server**_<br>
`apt-get install bind9`<br><br>
**_Masuk ke Direktori Bind9_**
<br>`cd/etc/bind`
<br><br>_**Konfigurasi File**_<br>
`nano named.conf.local`<br>
Isilah kofigurasi IP Address seperti dibawah <br>

     zone "bem.poltektedc.org" {
          type master;
          file "/etc/bind/db.1";
     };
Sesudah itu save konfigurasinya dengan `ctrl+x` kemudian ketik `y` dan `enter`. <br><br>
_**Copykan file db.local ke db.1 dan db.127 ke db.2**_<br>
`cp db.local db.1`<br>
`cp db.127 db.2`<br><br>
_**Lalu Konfigurasi File db.1**_<br>
`nano db.1`<br>
Lalu sesuaikan konfigurasi seperti dibawah.<br>

      ;
      ; BIND data file for local loopback interface
      ;
      $TTL 604800
      @ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (
               2         ; Serial
          604800         ; Refresh
           86400         ; Retry
         2419200         ; Expire
          604800 )       ; Negative Cache TTL
      ;
      @ IN NS bem.poltektedc.org.
      IN A 192.168.5.5
      IN A 192.168.5.5
      www IN A 192.168.5.5
Sesudah itu save konfigurasinya dengan `ctrl+x` kemudian ketik `y` dan `enter`. <br><br>
**_Lalu Konfigurasi File db.2_**<br>

      ;
      ; BIND reverse data file for local loopback interface
      ;
      $TTL 604800
      @ IN SOA bem.poltektedc.org. root.bem.poltektedc.org. (
               1         ; Serial
          604800         ; Refresh
           86400         ; Retry
         2419200         ; Expire
          604800 )       ; Negative Cache TTL
      ;
      @ IN NS bem.poltektedc.org.
      5 IN PTR bem.poltektedc.org.
Sesudah itu save konfigurasinya dengan `ctrl+x` kemudian ketik `y` dan `enter`. <br><br>
_**Lalu Konfigurasi Hosts Server**_<br>
Sesuaikan konfigurasinya seperti dibawah.

     127.0.0.1 localhost
     192.168.5.5 bem.poltektedc.org
     # The following lines are desirable for IPv6 capable hosts
     ::1 localhost ip6-localhost ip6-loopback
     ff02::1 ip6-allnodes
     ff02::2 ip6-allrouters
Sesudah itu save konfigurasinya dengan `ctrl+x` kemudian ketik `y` dan `enter`. <br><br>
_**Restart Service Bind9 dan Network Interfaces**_<br>
`/etc/init.d/bind9 restart`<br>
`/etc/init.d/networking restart`<br>

## Testing DNS Server
Mencoba DNS Server yang telah dibuat dengan perintah nslookup.<br>
`nslookup bem.poltektedc.org`
<br>Jika berhasil maka hasilnya.

     Server : 192.168.5.5
     Address: 192.168.5.5#53
     Name   : bem.poltektedc.org
     Address: 192.168.5.5
Mencoba DNS Server dengan menggunakan IP Address.<br>
`nslookup 192.168.5.5`
<br>Jika berhasil maka hasilnya.

     Server : 192.168.5.5
     Address: 192.168.5.5#53
     5.5.168.192.in-addr.arpa name = bem.poltektedc.org.