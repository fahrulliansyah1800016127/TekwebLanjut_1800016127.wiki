##  Membuat Buku Alamat
![image](https://user-images.githubusercontent.com/62322596/79482744-6ee2bb00-803b-11ea-85d3-fd3f83c9525d.png)

###  Memulai Angular
Membuka  command line (cmd) dan tuliskan perintah berikut:
(**ng new buku-alamat**) Lalu pilih CSS.
Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
![image](https://user-images.githubusercontent.com/62322596/79351433-ded14280-7f62-11ea-8a0d-776978085311.png)

Selanjutnya arahkan terminal kedalam folder yang baru saja dibuat dengan menuliskan perintah (**cd buku-alamat**).
Lalu tuliskan perintah (**ng serve**) seperti pada gambar berikut:
![image](https://user-images.githubusercontent.com/62322596/79352803-7e430500-7f64-11ea-95be-5d5276914e24.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully.

###  Memasang Template
Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.
Untuk mengintegrasikan MD(material desain) kedalam project Angular tuliskan perintah (**ng add @angular/material**).
Lalu pilih Indigo/Pink [...] seperti gambar di bawah ini:
![image](https://user-images.githubusercontent.com/62322596/79354549-be0aec00-7f66-11ea-8bc0-75e1bcabef41.png)

### Memasukan Semua Komponen Material Desain Ke Dalam Modul
Memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
1. Memasukkan modul komponen Material Desain kedalam modul **app.module.ts**
Buka file app.module.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79477235-2e337380-8034-11ea-8a85-f2b2573ea77c.png)
![image](https://user-images.githubusercontent.com/62322596/79477464-6e92f180-8034-11ea-8a57-4d9cdc5de876.png)

2. Memasukkan modul komponen Material Desain kedalam modul **app.component.html**
Buka file app.component.html dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79477968-08f33500-8035-11ea-8a72-f7d7e070ddac.png)

3. Memasukkan modul komponen Material Desain kedalam modul **app.component.css**
Buka file app.component.css dan import modul maerial desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79478644-dac22500-8035-11ea-8519-f30cbdc031db.png)

4. Memasukkan modul komponen Material Desain kedalam modul **app.component.ts**
Buka file app.component.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79479790-7d2ed800-8037-11ea-8270-e80977e02031.png)
![image](https://user-images.githubusercontent.com/62322596/79479638-435dd180-8037-11ea-8ed9-398157c0dadc.png)

5. Memasukkan modul komponen Material Desain kedalam modul **tambah-alamat.component.ts**
Buka file tambah-alamat.component.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79480569-76ed2b80-8038-11ea-90a1-eb51bf5bb735.png)

6. Memasukkan modul komponen Material Desain kedalam modul **tambah-alamat.component.html**
Buka file tambah-alamat.component.html dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79481011-20342180-8039-11ea-8907-6e75bbe841f2.png)

7. Memasukkan modul komponen Material Desain kedalam modul **detail-alamat.component.html**
Buka file detail-alamat.component.html dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79481384-9e90c380-8039-11ea-8627-8ea07647de3e.png)

8. Memasukkan modul komponen Material Desain kedalam modul **detail-alamat.component.ts**
Buka file detail-alamat.component.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79481593-ec0d3080-8039-11ea-96a7-f2e7d70cec44.png)

9. Memasukkan modul komponen Material Desain kedalam modul **dialog-konfirmasi.component.html**
Buka file dialog-konfirmasi.component.html dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79481989-676ee200-803a-11ea-878c-52d51e4f00ab.png)

10. Memasukkan modul komponen Material Desain kedalam modul **dialog-konfirmasi.component.ts**
Buka file dialog-konfirmasi.component.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79482254-c9c7e280-803a-11ea-978f-2f52261282d4.png)

11. Memasukkan modul komponen Material Desain kedalam modul **api.service.ts**
Buka file api.service.ts dan import modul material desain seperti pada kode program berikut:
![image](https://user-images.githubusercontent.com/62322596/79482377-f7149080-803a-11ea-9c07-5fa302ef3586.png)

## Menampilkan Data Server
### Menyediakan Data pada API
Pertama, Membuat Mysql database. Untuk melakukan hal ini, membuat data dummy pada Mysql database. Membuka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Membuat database baru dengan nama buku_alamat.
![image](https://user-images.githubusercontent.com/62322596/79483146-106a0c80-803c-11ea-8434-1763412ee4a5.png)

Untuk menyediakan Data pada API Codeigniter agar API yang dibuat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah dibuat pada langkah pertama.
![image](https://user-images.githubusercontent.com/62322596/79484073-583d6380-803d-11ea-84d1-d7e74bb9efd5.png)

Selanjutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![image](https://user-images.githubusercontent.com/62322596/79484433-d39f1500-803d-11ea-976a-a1c5b9ce6fcd.png)
![image](https://user-images.githubusercontent.com/62322596/79484464-de59aa00-803d-11ea-856d-a6bf06399df3.png)

## Mendistribusikan Aplikasi ke Website
Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
Tuliskan perintah **ng build --base-href ./** pada cmd dan perintah tersebut akan menciptakan folder dist pada proyek Angular. Memindahkan isi folder tersebut pada folder htdocs pada Xampp.
![image](https://user-images.githubusercontent.com/62322596/79484855-83748280-803e-11ea-93aa-ac09d038d971.png)

## Aplikasi Angular yang berhasil didistribusikan dalam web.
![image](https://user-images.githubusercontent.com/62322596/79485168-f7168f80-803e-11ea-84c2-bb72c4234262.png)
![image](https://user-images.githubusercontent.com/62322596/79486078-5f19a580-8040-11ea-87a8-630a2130e0a5.png)
![image](https://user-images.githubusercontent.com/62322596/79485675-d1d65100-803f-11ea-9d5e-5f796e1ed379.png)
![image](https://user-images.githubusercontent.com/62322596/79485756-f3cfd380-803f-11ea-8c93-5bf64d16f8bf.png)
![image](https://user-images.githubusercontent.com/62322596/79485788-fe8a6880-803f-11ea-99bd-1a4965a68da9.png)
![image](https://user-images.githubusercontent.com/62322596/79485820-0944fd80-8040-11ea-84e8-e5c4ec6938a2.png)
![image](https://user-images.githubusercontent.com/62322596/79486263-a56f0480-8040-11ea-8e38-38286583e42b.png)













