##  Membuat Buku Halaman

###  Langkah Pertama: Memulai Angular
Membuka  command line (cmd) dan tuliskan perintah berikut:
(**ng new buku-alamat**) Lalu pilih CSS.
Tampilan proses pembuatan proyek baru adalah seperti gambar berikut ini:
![image](https://user-images.githubusercontent.com/62322596/79351433-ded14280-7f62-11ea-8a0d-776978085311.png)

Selanjutnya arahkan terminal kedalam folder yang baru saja dibuat dengan menuliskan perintah (**cd buku-alamat**).
Lalu tuliskan perintah (**ng serve**) seperti pada gambar berikut:
![image](https://user-images.githubusercontent.com/62322596/79352803-7e430500-7f64-11ea-95be-5d5276914e24.png)

Tanda proses ini berhasil adalah munculnya informasi Compiled successfully.

###  Langkah kedua: Memasang Template
Jika server sebelumnya masih berjalan, tekan Ctrl+C untuk menghentikan server Angular yang berjalan.
Untuk mengintegrasikan MD(material desain) kedalam project Angular tuliskan perintah (**ng add @angular/material**).
Lalu pilih Indigo/Pink [...] seperti gambar di bawah ini:
![image](https://user-images.githubusercontent.com/62322596/79354549-be0aec00-7f66-11ea-8bc0-75e1bcabef41.png)

### Langkah ketiga: Menerapkan Template dalam Aplikasi
Memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
1. Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:


![image](https://user-images.githubusercontent.com/62322596/79362471-d8e25e00-7f70-11ea-8760-68268b51a24c.png)




