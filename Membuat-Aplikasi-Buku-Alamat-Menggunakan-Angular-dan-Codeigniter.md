**Hal yang dibutuhkan dalam membuat aplikasinya** :
1. Instalasi Angular
2. Memasang Template
3. Instalasi Codeigniter
4. Membuat Data Server

**Langkah-langkah pembuatan aplikasi Buku Alamat**
1. Membuat project baru Angular dilakukan dengan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux dengan memasukkan perintah **ng new buku-alamat** . Perintah ng new buku-alamat akan menghasilkan folder baru yang bernama buku-alamat.
2. Setelah terminal masuk kedalam folder aplikasi Angular masukkan perintah **ng serve**.
3. Kemudian proses ini akan berhasil jika muncul informasi Compiled successfully. Lalu buka browser dan arahkan ke alamat localhost:4200. Dimana sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
4. Setelah membuat project baru di angular kita membangun aplikasi Buku Alamat. Sebelumnya ini adalah struktur file pada Angular. File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
- app-routing-module.ts untuk mengatur navigasi.
- app.component.css untuk membuat style desain user interface
- app.component.html untuk membuat desain user interface.
- app.component.spec.ts
- app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
- app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.

5. Selanjutnya kita akan memasang Template. Masukkan perintah **ng add @angular/material** .

6. Memasukkan modul komponen Material Desain kedalam app.module.ts di file **app.module.ts**.

7. Kemudian memasukkan komponen desain pada **app.component.html** . Berikut perintahnya : 
<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
![](img/md_component_toolbar.png)
Ini gambar tampilan runnya.

8. Selanjutnya membuat Desain User Interface (UI). Tampilan desainnya ada tambah alamat, detail, edit, dan hapus.
Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
Menu detail untuk membuka dialog detail alamat, menu Edit untuk membuka dialog edit data, dan menu delete untuk membuka dialog konfirmasi penghapusan data. Pertama,kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar dengan menambahkan CSS pada file **app.component.css**.
.spacer {
	flex-grow: 1;
}

9. Kemudian menambahkan komponen Button pada **app.module.ts**. 

10. Dan button pada **app.component.html** didalam Toolbar

11. Selanjutnya Membuat Card Daftar Alamat. Adapun komponen yang digunakan adalah Card, List, Icon, dan Button. Pertama memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**

12. Membuat desain card pada **app.component.html**. Kemudian kita mencari gambar lalu simpan di folder src/assets dengan diberi nama avatar.png supaya gambar tersebut muncul sebagai avatar pada list yang akan dibuat.

13. Kemudian menambahkan CSS pada **app.component.css**. CSS .container akan membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. Perintah yang dimasukkan ke **app.component.css** yaitu .container{
padding: 50px 100px 50px 100px;
}

14. Selanjutnya membuat List menu. List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah tombol ditekan. Yang terdiri dari : DETAIL, EDIT, dan DELETE. 
Setelah kita menambahkan menu pada list, kita tambahkan kode HTML pada file **app.component.html** dengan menambahkan kode pada **app.module.ts**.

15. Kemudian tambahkan pada **app.component.html** seperti gambar dibawah ini.

16. Selanjutnya membuat Dialog Penambahan Alamat, Seperti gambar dibawah.

17. Untuk menambahkan dialog, pertama tambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**.

18. Kemudian membuat component baru untuk membuat desain dialog, melalui terminal yaitu **ng generate component tambah-alamat**

19. Jika sudah membuat component baru dan mengarah pada project angular akan membuat beberapa file secara otomatis seperti gambar berikut.

20. Kemudian masukan kode baru ini pada **app.module.ts**

21. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen di atribut EntryComponents yang ada pada **app.module.ts**.
 @NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })

22. Selanjutnya membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah-alamat.component.html**.

23. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada **file app.component.ts**. Perintah ini untuk memanggil halaman TambahAlamatComponent yang akan ditampilkan dalam dialog.

24. 











