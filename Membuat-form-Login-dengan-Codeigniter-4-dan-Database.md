**Membuat Aplikasi Form Login Menggunakan**

Kali ini saya akan membagikan cara membuat sistem login menggunakan PHP framework yaitu CodeIgniter atau yang biasa disebut CI. 

### Sebelumnya ada baiknya kita mengetahui terlebih dahulu apa itu Framework codeigniter ?
CodeIgniter adalah Framework yang dikembangkan pada Bahasa Pemrograman PHP. Code Igniter bersifat Open-Source yang banyak digunakan oleh para developer dalam mengembangkan website yang dinamis. Code Igniter mengikuti pola kode MVC, sehingga kamu dapat membagi kode kode menjadi 3 bagian yang diberikan di bawah ini:

M => Model // Semua panggilan yang berhubungan dengan Database akan ditentukan di sini, seperti pengambilan data, Insert, Delete dan Update Data.

V => View // Sesuai Namanya, View hanya tampilan yang biasa disebut HTML. Semua data terkait dengan View (html) akan ditentukan di sini.

C => Controller // Merupakan jembatan antara model dan view. Ketika kamu mencari sesuatu di browser web. Hal tersebut akan langsung menuju ke controller dan controller menggunakan Model dan view untuk menampilkan hasil yang sesuai.

### Keuntungan Code Igniter
- Cepat, Ringan, dan dapat diandalkan
- Codeigniter adalah cara paling mudah untuk memanfaatkan program modular
- PHP Codeigniter kompatibel dengan sebagian besar server web, berbagai sistem operasi dan platform.
- Dapat digunakan di banyak sistem manajemen database
- Code Igniter memiliki bahasa program yang sama dengan yang digunakan pada website
- Memiliki komunitas besar, jadi kamu bisa dengan mudah mencari informasi ketika mengalami kesulitan di Code Igniter
- Kompatible dengan berbagai jenis database
- Ramah pemula dengan menghadirkan dokumentasi User_Guide

Nah Sekarang Sudah tau kan Kenapa kita menggunakan framework codeigniter.

Baiklah Langsung saja Bagaimana Tutorial Membuat login form yang tersambung dengan codeigniter.

Pastikan Laptop Memiliki :
1. Xampp 
2. Apk Text Editor, disini saya menggunakan Sublime Text
3. Membuat Table Database di MYSQL
4. Download Codeigniter 4 atau kunjungi website https://codeigniter.com/download

### Langkah-langkah sebagai berikut : 
1. Masukkan Codeigniter yang telah di download pada folder xampp-htdocs, kemudian simpan dengan nama sesuai keinginan

2. Nyalakan Xampp, kemudian Cek apakah Codeigniter dapat dijalankan dengan mengetikkan Localhost/namafoldercodeigniter. Jika berhasil maka akan muncul gambar seperti dibawah ini.

3. Cara menjalankan codeigniter juga dapat dilakukan dengan menggunakan Commad Prompt, dengan mengetikkan perintah **php spark serve**. contohnya dapat dilihat pada gambar dibawah ini. kemudian cek dengan mengetikkan **localhost:8080** di mesin pencarian.

4. Buatlah File baru dengan nama login.php pada folder **Controllers**. Hal ini bertujuan untuk pemanggilan pada localhost . Ketikkan Codingan seperti pada gambar dibawah ini. 

5. Jika telah berhasil maka tampilannya seperti ini. Karna file login_view.php belum ada jadi tidak bisa terpanggil.

6. Buatlah File baru dengan nama **login_view.php** pada folder **view** yang bertujuan sebagai tampilan awal dari halaman form login yang akan dibuat. Tampilan Ketika file login_view.php telah dibuat. Tampilannya kosong karna memang belum ada script yang dituliskan pada file tersebut

7. Kemudian Buat File baru dengan nama **model_login.php** pada folder **models** . file ini berfungsi untuk mensinkronkan dengan database yang dibuat pada pemasukkan usernama dan password di form login.

8. Selanjutnya kita merubah default-controllernya menjadi login. Hal tersebut dilakukan agar Ketika kita membuka localhost maka akan langsung terarah ke bagian file login.php tempat tampilan dari form kita

9. Ketika default-controllernya telah diubah ke login.php

