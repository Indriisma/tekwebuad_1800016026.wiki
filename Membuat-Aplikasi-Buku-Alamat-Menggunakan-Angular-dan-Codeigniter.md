**Hal yang dibutuhkan dalam membuat aplikasinya** :
1. Instalasi Angular
2. Memasang Template
3. Instalasi Codeigniter
4. Membuat Data Server

**Langkah-langkah pembuatan aplikasi Buku Alamat**
1. Membuat project baru Angular dilakukan dengan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux dengan memasukkan perintah **ng new buku-alamat** . Perintah ng new buku-alamat akan menghasilkan folder baru yang bernama buku-alamat.
![1](https://user-images.githubusercontent.com/62319020/79006512-86c1c700-7b83-11ea-98f2-855fc4398edd.jpg)

2. Setelah terminal masuk kedalam folder aplikasi Angular masukkan perintah **ng serve**.
![2](https://user-images.githubusercontent.com/62319020/79006516-888b8a80-7b83-11ea-9baf-4839f4de0ded.png)

3. Kemudian proses ini akan berhasil jika muncul informasi Compiled successfully. Lalu buka browser dan arahkan ke alamat localhost:4200. Dimana sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
![3](https://user-images.githubusercontent.com/62319020/79006519-8a554e00-7b83-11ea-88f8-ced0ba97186e.png)

4. Setelah membuat project baru di angular kita membangun aplikasi Buku Alamat. Sebelumnya ini adalah struktur file pada Angular. File utama pengembangan ada pada folder app. Folder tersebut berisi beberapa file diantaranya:
- app-routing-module.ts untuk mengatur navigasi.
- app.component.css untuk membuat style desain user interface
- app.component.html untuk membuat desain user interface.
- app.component.spec.ts
- app.component.ts untuk menuliskan perintah-perintah program termasuk algoritma.
- app.module.ts file utama aplikasi untuk mengatur library-libary yang digunakan termasuk mengatur routing dan component yang digunakan.
![4](https://user-images.githubusercontent.com/62319020/79006522-8b867b00-7b83-11ea-91ec-d97023f55f6f.JPG)

5. Selanjutnya kita akan memasang Template. Masukkan perintah **ng add @angular/material** .
![5](https://user-images.githubusercontent.com/62319020/79006526-8cb7a800-7b83-11ea-9bb1-483a61e7bbfa.JPG)

6. Memasukkan modul komponen Material Desain kedalam app.module.ts di file **app.module.ts**.
![6](https://user-images.githubusercontent.com/62319020/79006530-904b2f00-7b83-11ea-8609-bce9a5cf35b3.JPG)

7. Kemudian memasukkan komponen desain pada **app.component.html** . Berikut perintahnya : 
<mat-toolbar color="primary">
  Aplikasi Buku Alamat
</mat-toolbar>
![](img/md_component_toolbar.png)
Ini gambar tampilan runnya.

![7](https://user-images.githubusercontent.com/62319020/79033308-691e4d00-7bd7-11ea-8c6e-e42a26a612be.JPG)

8. Selanjutnya membuat Desain User Interface (UI). Tampilan desainnya ada tambah alamat, detail, edit, dan hapus.
Tambah Alamat untuk membuat alamat baru kemudian sistem membuka dialog yang berisi formulir data alamat.
Menu detail untuk membuka dialog detail alamat, menu Edit untuk membuka dialog edit data, dan menu delete untuk membuka dialog konfirmasi penghapusan data. Pertama,kita akan tambahkan tombol Buat Alamat yang diletakkan pada sisi kanan Toolbar dengan menambahkan CSS pada file **app.component.css**.
.spacer {
	flex-grow: 1;
}

9. Kemudian menambahkan komponen Button pada **app.module.ts**. 
![9](https://user-images.githubusercontent.com/62319020/79006547-98a36a00-7b83-11ea-943c-66583d7a7e54.JPG)

10. Dan button pada **app.component.html** didalam Toolbar
![10](https://user-images.githubusercontent.com/62319020/79006555-9ccf8780-7b83-11ea-9bef-7fb9c3c0c5dd.JPG)

11. Selanjutnya Membuat Card Daftar Alamat. Adapun komponen yang digunakan adalah Card, List, Icon, dan Button. Pertama memasukkan komponen Card, List, dan Icon kedalam **app.module.ts**
![11](https://user-images.githubusercontent.com/62319020/79006562-9e994b00-7b83-11ea-9b5e-051189840a0f.JPG)

12. Membuat desain card pada **app.component.html**. Kemudian kita mencari gambar lalu simpan di folder src/assets dengan diberi nama avatar.png supaya gambar tersebut muncul sebagai avatar pada list yang akan dibuat.
![12](https://user-images.githubusercontent.com/62319020/79006570-a0630e80-7b83-11ea-982c-3e7866f5f485.JPG)

13. Kemudian menambahkan CSS pada **app.component.css**. CSS .container akan membuat tampilan card yang memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. Perintah yang dimasukkan ke **app.component.css** yaitu : 

 .container{
padding: 50px 100px 50px 100px;
}

14. Selanjutnya membuat List menu. List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah tombol ditekan. Yang terdiri dari : DETAIL, EDIT, dan DELETE. 
Setelah kita menambahkan menu pada list, kita tambahkan kode HTML pada file **app.component.html** dengan menambahkan kode pada **app.module.ts**.
![14](https://user-images.githubusercontent.com/62319020/79006577-a22cd200-7b83-11ea-8965-4ce9eee37454.JPG)

15. Kemudian tambahkan pada **app.component.html** seperti gambar dibawah ini.
![15](https://user-images.githubusercontent.com/62319020/79006583-a8bb4980-7b83-11ea-9799-eb9b144afb57.JPG)

16. Selanjutnya membuat Dialog Penambahan Alamat, Seperti gambar dibawah.
![16](https://user-images.githubusercontent.com/62319020/79006587-ab1da380-7b83-11ea-8e50-72eeb83373b6.png)

17. Untuk menambahkan dialog, pertama tambahkan modul MatDialog, MatFormField, dan MatInput pada **app.module.ts**.
![17](https://user-images.githubusercontent.com/62319020/79006590-ace76700-7b83-11ea-8d03-48cd3aa6b659.JPG)

18. Kemudian membuat component baru untuk membuat desain dialog, melalui terminal yaitu **ng generate component tambah-alamat**

19. Jika sudah membuat component baru dan mengarah pada project angular akan membuat beberapa file secara otomatis seperti gambar berikut.
![19](https://user-images.githubusercontent.com/62319020/79006594-aeb12a80-7b83-11ea-9164-66100bfe0fa1.JPG)

20. Kemudian masukan kode baru ini pada **app.module.ts**
![20](https://user-images.githubusercontent.com/62319020/79006597-b07aee00-7b83-11ea-8f6b-53ca70c2ee67.JPG)

21. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen di atribut EntryComponents yang ada pada **app.module.ts**.
 @NgModule({
 ...
 entryComponents:[
    TambahAlamatComponent
  ]
  ...
  })

22. Selanjutnya membuat desain HTML untuk menambahkan alamat baru pada file **tambah-alamat/tambah-alamat.component.html**.
![22](https://user-images.githubusercontent.com/62319020/79006599-b244b180-7b83-11ea-8b03-76331ca37478.JPG)

23. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada **file app.component.ts**. Perintah ini untuk memanggil halaman TambahAlamatComponent yang akan ditampilkan dalam dialog.

24. Dan menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelumnya. kemudian tambahkan perintah (click)="tambahAlamat()" pada file **app.component.html**.
![24](https://user-images.githubusercontent.com/62319020/79006612-b7a1fc00-7b83-11ea-866b-01223c8eab4f.JPG)

25. Selanjutnya membuat Dialog Detail Alamat yang akan digunakan untuk menampilkan data alamat secara detail. Seperti gambar berikut.
![25](https://user-images.githubusercontent.com/62319020/79006750-09e31d00-7b84-11ea-8490-51d246bed0df.png)

26. Pertama buat komponen baru dengan menuliskan perintah **ng generate component detail-alamat** ini pada terminal.

27. Kedua tambahkan kode HTML dibawah ini pada **detail-alamat.component.html**.
![27](https://user-images.githubusercontent.com/62319020/79006755-0c457700-7b84-11ea-962d-7d69fe6a7ad5.JPG)

28. Ketiga tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file **app.module.ts**. Dan menambahkan komponen DetailAlamatComponent pada **app.component.ts** dengan membuat fungsi untuk membuka dialog.
![28](https://user-images.githubusercontent.com/62319020/79006760-0ea7d100-7b84-11ea-9c66-76eab8969a95.JPG)

29. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu berikut :
 <mat-menu #menu="matMenu">
            <button mat-menu-item (click)="detailAlamat()">Detail</button>
            <button mat-menu-item>Edit</button>
            <button mat-menu-item>Delete</button>
 </mat-menu>

30. Selanjutnya membuat Dialog Konfirmasi Hapus Data dimana fungsi Konfirmasi ini diperlukan ketika pengguna akan menghapus data.
![30](https://user-images.githubusercontent.com/62319020/79006763-10719480-7b84-11ea-8bef-f0f82684b016.png)

31. Pertama membuat komponen dialog-konfirmasi menggunakan perintah ** ng g c dialog-konfirmasi** yang mana perintah ini adalah shortcut untuk membuat komponen baru pada Angular.

32. Kedua, menambahkan DialogKonfirmasiComponent di atribut entryComponents pada file **app.module.ts**. dan import komponen DialogKonfirmasiComponent di **app.component.ts** dengan menambahkan fungsi untuk menampilkan dialog.
![32](https://user-images.githubusercontent.com/62319020/79006767-123b5800-7b84-11ea-8c80-82b8932abe4c.JPG)

33. Ketiga, menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![33](https://user-images.githubusercontent.com/62319020/79006773-136c8500-7b84-11ea-981f-255368c2cdc3.JPG)

34. Keempat, menambahkan fungsi **konfirmasi()** pada **dialog-konfirmasi/dialog-konfirmasi.ts** untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
...
 import { MatDialogRef} from '@angular/material/dialog';
 .
 .
 .
 konfirmasi()
  {
    	this.dialogRef.close(true);
  }
Kondisional if(result == 'true') pada tahap ini adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar.

35. Selanjutnya membuat Dialog Edit Data. Dialog Edit Data prinsipnya sama dengan membuat dialog data baru, oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data.

36. Kemudian kita melakukan komunikasi Angular dengan server, dimana angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Dan kita membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.

37. Kemudian kita membuat API menggunakan Codeigniter, API sendiri digunakan untuk media komunikasi antara aplikasi angular dengan database . Disini kita menggunakan bantuan aplikasi XAMPP agar membantu membuat web service lebih mudah. Karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API ini bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim.

38. Selanjutnya Unduh file dari repositori github **https://github.com/faridsurya/restapi_codeigniter3**. Ekstraksi file aplikasi lalu pindahkan pada folder htdocs di XAMPP. Ubah nama folder tersebut menjadi rest-api. seperti gambar dibawah.
![38](https://user-images.githubusercontent.com/62319020/79006786-19626600-7b84-11ea-8bc9-2af0c8a534f4.JPG)

39. Dan mengatur koneksi HTTP Angular agar terhubung dengan API Codeigniter yaitu Pertama memasang modul HTTP pada **app.module.ts**.
![39](https://user-images.githubusercontent.com/62319020/79006801-1ebfb080-7b84-11ea-9fe6-52882e702578.JPG)

40. Kedua membuat **api.service.ts** dengan menjalankan perintah **ng g service api**. Perintah tersebut akan menciptakan dua file yaitu **api.service.spec.ts** dan **api.service.ts**.

41. Ketiga tuliskan kode dibawah ini ke file ** api.service.ts**.
![41](https://user-images.githubusercontent.com/62319020/79006805-20897400-7b84-11ea-83c7-cc51487470dd.JPG)

42. Keempat membuat fungsi pada **api.service.ts**. dengan kode ini 
 ...
  export class ApiService {
  constructor(private http: HttpClient) { }
  apiUrl:any='http://localhost/rest-api/index.php/api/';
  status()
  {
      return this.http.get(this.apiUrl+'status');
  }
  }

43. Kelima memanggil data pada server melalui komponen **app.component.ts**. Dan tambahkan kode berikut ini pada file **app.component.ts**. 
![43](https://user-images.githubusercontent.com/62319020/79006810-22ebce00-7b84-11ea-8a77-ceafa2926e6b.JPG)

Terdapat 3 bagian kode yang harus ditambahkan pada file **app.component.ts**. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan dan akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api . Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.

44. Jalankan aplikasi Angular dan periksa halaman console pada browser.
![44](https://user-images.githubusercontent.com/62319020/79006820-2717eb80-7b84-11ea-9f02-656f8bf182bb.JPG)

45. Gambar dibawah menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik.
![45](https://user-images.githubusercontent.com/62319020/79006825-28e1af00-7b84-11ea-8ce2-1032fd851f23.png)

46. Kemudian menampilkan Data Server. Pertama kita menyediakan data pada API dan membuat Mysql database, sebelumnya buka aplikasi **Phpmyadmin** melalui browser dengan alamat **localhost/phpmyadmin**. Buatlah database baru dengan nama **buku_alamat**.
![46](https://user-images.githubusercontent.com/62319020/79006831-2aab7280-7b84-11ea-89bf-944df49b225b.png)

47. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat.
![47](https://user-images.githubusercontent.com/62319020/79006833-2d0dcc80-7b84-11ea-912d-b8d8f412f4c9.JPG)

48. Kemudian buka file **application/controllers/Api.php** yang ada pada aplikasi API Codeigniter.
![48](https://user-images.githubusercontent.com/62319020/79006864-3c8d1580-7b84-11ea-8953-f5f905cf0bac.JPG)

49. Selanjutnya menampilkan Data pada Aplikasi Angular, pertama update file **api.service.ts**.
![49](https://user-images.githubusercontent.com/62319020/79006872-40209c80-7b84-11ea-8496-e99e97f6fc2a.JPG)

50. Kedua, Update file **app.component.ts**.
 //Sebelum
  getData()
  {
    this.api.status().subscribe(res=>{
      console.log(res);
    })
  }
 //ganti menjadi
  dataAlamat:any=[];
  getData()
  {
    this.api.baca().subscribe(res=>{
      this.dataAlamat=res;
    })
  }
 
51. Gambar di bawah adalah respon data yang dihasilkan oleh fungsi **getData()**.
![51](https://user-images.githubusercontent.com/62319020/79006881-4151c980-7b84-11ea-8017-daabdae83b04.JPG)

52. Ketiga, update file **app.component.html**. Terdapat kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server.
![52](https://user-images.githubusercontent.com/62319020/79006888-43b42380-7b84-11ea-9af3-d7800aa41df0.JPG)

53. Gambar dibawah merupakan contoh tampilan yang berhasil diambil dari server. 
![53](https://user-images.githubusercontent.com/62319020/79006901-47e04100-7b84-11ea-8205-95a967d7bbcb.png)

54. Selanjutnya menambahkan Data Baru, pertama buka kembali file **api.service.ts**.
![54](https://user-images.githubusercontent.com/62319020/79006905-49aa0480-7b84-11ea-9ca1-96714142d705.JPG)

Terdapat fungsi simpan(data)yang akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class **Api.php**.

55. Kedua, buka file **tambah-alamat.component.ts** dan ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. 
![55](https://user-images.githubusercontent.com/62319020/79006911-4c0c5e80-7b84-11ea-8d1e-a724fdfe1e30.JPG)

56. Kemudian buka **file tambah-alamat.component.html**.
![56](https://user-images.githubusercontent.com/62319020/79006913-4dd62200-7b84-11ea-9456-14f698407ecb.JPG)

57. Selanjutnya menambahkan modul Form pada **app.module.ts**.
import { FormsModule, ReactiveFormsModule } from '@angular/forms';
...
.
.
.
@NgModule({
  ...
  imports: [
    ...
    FormsModule,
    ...
  ],
  ...
})
export class AppModule { }

58. Kemudian membuat List Daftar Alamat Otomatis Diperbarui. Dialog akan ditutup otomatis oleh perintah **this.dialogRef.close(true);**. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file **app.component.ts**.
![58](https://user-images.githubusercontent.com/62319020/79006918-4f9fe580-7b84-11ea-83af-e430c3a7efab.JPG)

59. Selanjutnya menampilkan Data yang akan disimpan yaitu sesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**.
![59](https://user-images.githubusercontent.com/62319020/79006923-52023f80-7b84-11ea-81c0-95fd3c671994.JPG)

60. Dan buka file **app.component.ts**. Data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
![60](https://user-images.githubusercontent.com/62319020/79006928-54649980-7b84-11ea-99b3-89064a9900fb.JPG)

61. Selanjutnya buka file **detail-alamat.component.ts**.
 ![61](https://user-images.githubusercontent.com/62319020/79006933-562e5d00-7b84-11ea-9cb3-dbdbfc540ae8.JPG)

62. Kemudian buka file **detail-alamat.component.html**. {{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data.
![62](https://user-images.githubusercontent.com/62319020/79006938-59c1e400-7b84-11ea-830a-370b621e6a10.JPG)

63. Kemudian memperbarui Data, pertama membuka file **app.component.html** dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
![63](https://user-images.githubusercontent.com/62319020/79006945-5c243e00-7b84-11ea-83c9-5bd6f107acae.JPG)

64. Kedua menyesuaikan kode pada **app.component.ts** untuk menampilkan dialog formulir. 
![64](https://user-images.githubusercontent.com/62319020/79006956-621a1f00-7b84-11ea-954d-0d8d430a2d55.JPG)

65. Ketiga menyesuaikan file **tambah-alamat.component.ts**.
![65](https://user-images.githubusercontent.com/62319020/79006964-647c7900-7b84-11ea-91f8-5afeaa96c3ec.JPG)

66. Keempat menambahkan data baru atau memperbarui data yang sudah ada disesuaikan pada kode pada **app.component.ts**.
![66](https://user-images.githubusercontent.com/62319020/79006971-67776980-7b84-11ea-8ee0-a3f181bf6fad.JPG)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsi tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. 

67. Kemudian menghapus Data, untuk menambahka fungsi penghapusan data dan melakukan modifikasi di **app.component.ts**.
![67](https://user-images.githubusercontent.com/62319020/79006973-69412d00-7b84-11ea-9a08-747ef688cf34.JPG)

68. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data di mat menu Delete.
 <button mat-menu-item (click)="konfirmasiHapus(item.id)">Delete</button>

69. Mendistribusikan Aplikasi ke Website dengan memasukan perintah ini di cmd **ng build --base-href ./**