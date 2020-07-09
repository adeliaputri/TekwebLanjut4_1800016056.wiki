## **Membuat Aplikasi Form Login Menggunakan CI, Bootstrap, dan Database**

Kali ini saya akan membagikan cara membuat sistem login menggunakan PHP framework yaitu CodeIgniter atau yang biasa disebut CI. 

### Sebelumnya ada baiknya kita mengetahui terlebih dahulu apa itu Framework codeigniter ?

     CodeIgniter adalah Framework yang dikembangkan pada Bahasa Pemrograman PHP. Code Igniter bersifat Open-Source yang banyak digunakan oleh para 
     developer dalam mengembangkan website yang dinamis. Code Igniter mengikuti pola kode MVC, sehingga kamu dapat membagi kode kode menjadi 3 
     bagian yang diberikan di bawah ini:

M => Model // Semua panggilan yang berhubungan dengan Database akan ditentukan di sini, seperti pengambilan data, Insert, Delete dan Update Data.

V => View // Sesuai Namanya, View hanya tampilan yang biasa disebut HTML. Semua data terkait dengan View (html) akan ditentukan di sini.

C => Controller // Merupakan jembatan antara model dan view. Ketika kamu mencari sesuatu di browser web. Hal tersebut akan langsung menuju ke controller dan controller menggunakan Model dan view untuk menampilkan hasil yang sesuai.

### Keuntungan Code Igniter
    - Cepat, Ringan, dan dapat diandalkan
    - Codeigniter adalah cara paling mudah untuk memanfaatkan program modular
    - PHP Codeigniter kompatibel dengan sebagian besar server web, berbagai 
      sistem operasi dan platform.
    - Dapat digunakan di banyak sistem manajemen database
    - Code Igniter memiliki bahasa program yang sama dengan yang digunakan 
      pada website
    - Memiliki komunitas besar, jadi kamu bisa dengan mudah mencari informasi 
      ketika mengalami kesulitan di Code Igniter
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
`Mengatur Konfigurasi dan Membuat file baru yang diperlukan`
1. Masukkan Codeigniter yang telah di download pada folder xampp-htdocs, kemudian simpan dengan nama sesuai keinginan

![5](https://user-images.githubusercontent.com/62319506/87072285-b4cbab80-c245-11ea-9936-be973feb6f97.jpg)

2. Nyalakan Xampp, kemudian Cek apakah Codeigniter dapat dijalankan dengan mengetikkan Localhost/namafoldercodeigniter. Jika berhasil maka akan muncul gambar seperti dibawah ini.

![1](https://user-images.githubusercontent.com/62319506/87072271-b1382480-c245-11ea-8c25-8d12483b4596.jpg)


3. Cara menjalankan codeigniter juga dapat dilakukan dengan menggunakan Commad Prompt, dengan mengetikkan perintah **php spark serve**. contohnya dapat dilihat pada gambar dibawah ini. kemudian cek dengan mengetikkan **localhost:8080** di mesin pencarian.
![3](https://user-images.githubusercontent.com/62319506/87072279-b301e800-c245-11ea-94e6-4d77cbacaf23.jpg)
![4](https://user-images.githubusercontent.com/62319506/87072283-b39a7e80-c245-11ea-95d0-d96138367ca8.jpg)

4. Buatlah File baru dengan nama **login.php** pada folder **Controllers**. Hal ini bertujuan untuk pemanggilan pada localhost . Ketikkan Codingan seperti pada gambar dibawah ini. 

![6](https://user-images.githubusercontent.com/62319506/87072292-b5644200-c245-11ea-9bd1-c91e0d49041f.jpg) 

ubahlah codingan menjadi gambar dibawah ini 

![6(1)](https://user-images.githubusercontent.com/62319506/87077484-63271f00-c24d-11ea-84c4-96734621b3f4.jpg)


5. Jika telah berhasil maka tampilannya seperti ini. Karna file **login_view.php** belum ada jadi tidak bisa terpanggil.

![7](https://user-images.githubusercontent.com/62319506/87072299-b6956f00-c245-11ea-954b-a7b4544b0bea.jpg)


6. Buatlah File baru dengan nama **login_view.php** pada folder **view** yang bertujuan sebagai tampilan awal dari halaman form login yang akan dibuat. Tampilan Ketika file login_view.php telah dibuat. Tampilannya kosong karna memang belum ada script yang dituliskan pada file tersebut

![8](https://user-images.githubusercontent.com/62319506/87072301-b72e0580-c245-11ea-9e77-868a8894a4cf.jpg)


7. Kemudian Buat File baru dengan nama **model_login.php** pada folder **models** . file ini berfungsi untuk mensinkronkan dengan database yang dibuat pada pemasukkan usernama dan password di form login.

![9](https://user-images.githubusercontent.com/62319506/87072304-b85f3280-c245-11ea-887c-133d561a348c.jpg)

8. Selanjutnya kita merubah **default-controllernya** menjadi login. Hal tersebut dilakukan agar Ketika kita membuka localhost maka akan langsung terarah ke bagian file login.php tempat tampilan dari form kita

![10](https://user-images.githubusercontent.com/62319506/87072309-b9905f80-c245-11ea-9bb7-8ea7798766d1.jpg)

9. Ketika default-controllernya telah diubah ke **login.php**

![11](https://user-images.githubusercontent.com/62319506/87072316-bac18c80-c245-11ea-90c4-727445022c72.jpg


`Menambahkan Template dengan menggunakan Bootstrap untuk memperbagus tampilan Form Login yang dibuat. `

10. Download terlebih dahulu template bootstrap. Sebelumnya Buat folder baru dengan Nama **assets** . Kemudian Masukkan File dari bootstrap ke dalam folder assets tersebut.

![15](https://user-images.githubusercontent.com/62319506/87072155-89e15780-c245-11ea-9b34-5b89627e9408.jpg)

11. Menambahkan 'url' pada folder **config/autoload.php** agar form login yang kita dpat di bootstrap dapat terpanggil. lihat pada gambar dibawah ini pada baris ke-92

![12](https://user-images.githubusercontent.com/62319506/87072137-84840d00-c245-11ea-9aaf-bf18e81238c4.jpg)


12. Hanya untuk memastikan saja, silahkan buka file autoload.php di dalam application -> config pada project CI lalu cari autoload[libraries] dan isi dengan session & database. $autoload['libraries'] = array('session', 'database');karena pada sistem login akan bermain dengan session dan database. 
terletak pada baris ke 61 agar dapat menghubungkan dengan database yang dibuat.

![13](https://user-images.githubusercontent.com/62319506/87072143-86e66700-c245-11ea-8428-246517b3d13f.jpg)


13. Lakukan Konfigurasi database. Buka file database.php di dalam folder application/config pada folder project CI. Hanya memastikan saja, konfigurasi database nya sudah benar. Cari bagian hostname dan isi dengan “localhost“, username di isi dengan “root“, password biarkan kosong, database di isi dengan nama database. lihat pada gambar dibawah ini.

![14](https://user-images.githubusercontent.com/62319506/87072150-88b02a80-c245-11ea-90bf-786e553c40a4.jpg)

14. Copy paste index.html yang kita dapat dari mendowload bootstrap ke file login_view.php hal tersebut bertujuan untuk menampilkan dari bootstrap yang telah didownload. Kemudian tambahankan assets/ pada setiap awal  pemanggilan href atau href="assets.....">. Agar file tersebut terdeteksi. 

![16](https://user-images.githubusercontent.com/62319506/87072159-8b128480-c245-11ea-852f-291de0712e51.jpg)

![17](https://user-images.githubusercontent.com/62319506/87072166-8d74de80-c245-11ea-9e9a-27c130598963.jpg)

15. Berikut adalah tampilan dari form loginnya.

![18 (2)](https://user-images.githubusercontent.com/62319506/87072170-8fd73880-c245-11ea-8e75-106b632cca70.jpg)

16. Penambahan codingan pada controllers/login.php di baris 13-15 ini berfungsi untuk menghubungkan dengan database dengan metode post. 

![18](https://user-images.githubusercontent.com/62319506/87073814-2c023f00-c248-11ea-8d9d-406b07cc2034.jpg)

17. Buatlah Database dan isikan sesuai dengan kebutuhan. lihat contohnya pada gambar dibawah ini.

![24](https://user-images.githubusercontent.com/62319506/87072204-9960a080-c245-11ea-8695-10384bee197f.jpg)

18. Menghubungkan dengan databases yang telah dibuat pada config/databases.php

![19](https://user-images.githubusercontent.com/62319506/87073819-2d336c00-c248-11ea-9ac1-02a2910b3efb.jpg)

19. Kemudian Tambah Fungsi action pada view/login_view.php agar button submit dapat berfungsi denga database yang di koneksikan. lihat pada gambar dibawah ini.
`<form action="<?php echo site_url('login/ceklogin')?>" method="post" name="Login_form" class="login100-form validate-form">`

![22](https://user-images.githubusercontent.com/62319506/87072190-9665b000-c245-11ea-9d9e-3dfb38959059.jpg)

### Redirect -> kondisi yang akan mengarahkan user yang berhasil login dan yang gagal login

19. Penambahan codingan pada models/model_login.php agar dapat memasukkan data yang telah dimasukkan dengan database. Sehingga Ketika data berhasil di submit akan terhubung ke halaman selanjutnya

codinganya 
-     $this->session->set_userdata($sess);
      redirect('welcome');


![23](https://user-images.githubusercontent.com/62319506/87072195-9796dd00-c245-11ea-9d2c-5ec91c700344.jpg)

20. Percobaan memasukkan password dan username. Masukkan Username dan password seperti yang tertera pada data di database bawah ini. 

![24](https://user-images.githubusercontent.com/62319506/87072204-9960a080-c245-11ea-8695-10384bee197f.jpg)

![25](https://user-images.githubusercontent.com/62319506/87072211-9bc2fa80-c245-11ea-876c-11e8697f3d4b.jpg)

![26](https://user-images.githubusercontent.com/62319506/87072213-9cf42780-c245-11ea-8982-629af116a617.jpg)

![27](https://user-images.githubusercontent.com/62319506/87072217-9e255480-c245-11ea-9938-5b02124fec09.jpg)


Ketika berhasil akan terarah ke halaman welcome.php seperti pada codingan diatas apabila berhasil atau bernilai trus maka akan redirect ke halaman welcome.php

![28](https://user-images.githubusercontent.com/62319506/87072234-a67d8f80-c245-11ea-9307-f10964243e67.jpg)

![29](https://user-images.githubusercontent.com/62319506/87072238-a7aebc80-c245-11ea-9878-f2d801a38810.jpg)

21. Tambahkan code
   <?php $info = $this->session->flashdata('info');
   if (!empty($info))
   {
  echo $info; }
   ?>

 pada view/login_view.php seperti pada gambar dibawah ini , bertujuan memberikan info kosong ketika kita tidak memasukkan username atau password

![27_LI](https://user-images.githubusercontent.com/62319506/87072224-9fef1800-c245-11ea-9ab1-0ff556e51087.jpg)

![30](https://user-images.githubusercontent.com/62319506/87072240-a8dfe980-c245-11ea-8ab4-284e0fd55869.jpg)



### Membuat Warning Ketika Terjadi Kesalahan Input Username atau password
 
 -   $this->session->set_flashdata('info','Maaf Username dan password Anda 
     Salah!');
     redirect('login');

codingan diatas dapat kita gunakana sebagai warning/ peringatan jika username atau password yang dimasukkan tidak sama dengan yang ada di database. 
contohnya warningnya lihat pada gambar dibawah ini.

![31](https://user-images.githubusercontent.com/62319506/87072247-aa111680-c245-11ea-8390-6a9950b2b793.jpg)

Berikut adalah hasil Dari codingan akhir dari 
- Model_login.php
![32](https://user-images.githubusercontent.com/62319506/87072249-ab424380-c245-11ea-80d6-60885425b5d1.jpg)

Welcome.php
syntax dibawah ini bertindak jika berhasil login maka halaman akan terarah ke file welcome_message.php
public function index()
	{
		$this->load->model('model_login');
		$this->model_login->keamanan();
		$this->load->view('welcome_message');
	}

![33](https://user-images.githubusercontent.com/62319506/87072254-ac737080-c245-11ea-8f1f-28c88ecbc5fa.jpg)
Halaman dari Welcome_message.php

![28](https://user-images.githubusercontent.com/62319506/87072234-a67d8f80-c245-11ea-9307-f10964243e67.jpg)

Login.php
![34](https://user-images.githubusercontent.com/62319506/87072259-ada49d80-c245-11ea-9f82-123bf22a9a26.jpg)
 
Kesimpulan :
- Dalam project ini yang paling tersulit ketika melakukan konfigurasi dengan database dan memberikan alert atau peringatan ketika terjadi kesalahan penginputan

Berikut refrensi dari pembuatan login form
- https://www.youtube.com/watch?v=uuCIp1nqQSk&t=197s
- https://www.youtube.com/watch?v=Jdd75Tm-Vh4&t=9s
- https://www.youtube.com/watch?v=CEv8z_DeVQ8&t=196s
- https://www.youtube.com/watch?v=zHLoGth5Ws4

