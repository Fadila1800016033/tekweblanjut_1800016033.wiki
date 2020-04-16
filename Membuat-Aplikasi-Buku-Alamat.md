# 1.Membuat project Angular baru
 Yaitu dengan menggunakan CMD / GitBush dengan menuliskan perintah seperti berikut :
“ ng new buku-alamat “ setelah menuliskan perintah tersebut maka akan muncul output yang berisi apakah kita akan menambahkan Angular routing jika iya maka kita hanya perlu menjawab Y jika tidak N, setelah itu maka kita akan disuruh memilih ppengaturan style design  CSS,SCSS,SASS,LESS,STYLUS 
 
![1](https://user-images.githubusercontent.com/62318507/79403314-c2f88b80-7fb8-11ea-9e78-dc945ecf3f04.PNG)

![IMG-20200406-WA0072](https://user-images.githubusercontent.com/62318507/79418160-18935f00-7fde-11ea-8ca3-479a8a3641d7.jpg)  

Jika terjadi error seperti pada gambar 2 maka tuliskan perintah “ ng cache clean –force “ kemudian tulis ulang perintah untu membuat project baru,pastikan saat membuat project baru perangkat anda terhubung dengan internet.

# 2.Memasang Angular Tamplate 
Yaitu dengan menuliskan perintah “ ng add @angular/material “ pada CMD / GitBush,pastikan sebelum menuliskan perintah tersebut kita sudah masuk ke folder project kita yaitu dengan menuliskan perintah “ cd buku-alamat “.
Jika sudah maka akan muncul output seperti pada gambar 4,pada output tersebut kita dapat memilih warna tamplate yang akan kita gunakan

![IMG-20200406-WA0069](https://user-images.githubusercontent.com/62318507/79417969-a753ac00-7fdd-11ea-822b-78d4f1c50df5.jpg) 

# 3.Memasang Tamplate pada Project 
1) Masukan modul komponen Material Design kedalam modul app.module.ts buka file app.module.ts  dan import modul material design seperti pada kode program pada gambar 6.

![6](https://user-images.githubusercontent.com/62318507/79403799-14554a80-7fba-11ea-8384-516cd839d1ce.PNG)

2) Masukan komponen design pada  app.component.html seperti pada gambar 7

![7](https://user-images.githubusercontent.com/62318507/79403823-26cf8400-7fba-11ea-88f2-96b8e4ac0a0d.PNG)

Jika kita ingin melihat tampilan project kita terlebih dahulu kita harus menuliskan perintah “ ng serve ” pastikan kita sudah masuk ke dalam folder project kita,setelah itu buka penjelajahan yang ada pada perangkat anda kemudian tuliskan localhost:4200 untuk membuka project yang kita buat.

# 4.Membuat Toolbar 
1) Tambahkan CSS pada file app.component.css dengan kode berikut :

![8](https://user-images.githubusercontent.com/62318507/79403846-44045280-7fba-11ea-8ec9-b110b1763fc3.PNG)

2) Tambahkan modul komponen Button pada app.module.ts yaitu dengam mengimport MatToolbarModule dan MatButtonModule seperti gambar 9

![9](https://user-images.githubusercontent.com/62318507/79403940-79a93b80-7fba-11ea-9d1d-52f8294ca10f.PNG)

3) Tambahkan button pada app.component.html didalam toolbar yaitu dengan menuliskan kode seperti gambar 10

![10](https://user-images.githubusercontent.com/62318507/79403991-9e9dae80-7fba-11ea-8bd0-139e1ca65bb6.PNG)


# 5.Membuat Card Daftar Alamat 
1) Import komponen Card,List, dan Icon kedalam file app.module.ts seperti pada gambar 11

![11](https://user-images.githubusercontent.com/62318507/79404005-b07f5180-7fba-11ea-97c2-d8fb4fdf690a.PNG)

2) Membuat design card pada aap.componnet.html  seperti pada gambar 12. Gambar pada matlist Avatar akan mengarah / mengambil file dari folder buku-alamat  src  assets jadi pastikan gambar tersebut sudah tersimpan pada folder tersebut dan pemanggilan nama harus di sesuaikan dengan nama file gambar tersebut.

![12](https://user-images.githubusercontent.com/62318507/79404028-c42ab800-7fba-11ea-9e55-e4b95af86786.PNG)

3) Menambahkan kode CSS seperti pada gambar 13 pada file app.component.css

![13](https://user-images.githubusercontent.com/62318507/79404064-dc023c00-7fba-11ea-9f9d-c90e31ff8e3e.PNG)

Jika sudah berhasil maka tampilan aplikasi buku alamat akan seperti berikut 

# 6.Membuat List Menu (Detail,Edit,Delet)
1) Mengimport MatMenuModule pada file app.module.css(14)

![14](https://user-images.githubusercontent.com/62318507/79404109-f6d4b080-7fba-11ea-82b1-85b933b39201.PNG)

2) Menambahkan item Edit,Detail dan Delete pada file app.componnet.html seperti pada gambar berikut (15)

![15](https://user-images.githubusercontent.com/62318507/79404185-208dd780-7fbb-11ea-94f4-e289560dffec.PNG)

# 7.Dialog Penambahan Alamat 
1) Mengimport MatDialogModule,MatFormFieldModule, dan MatInputModule pada file app.module.ts 

![16](https://user-images.githubusercontent.com/62318507/79404246-49ae6800-7fbb-11ea-879b-3561c2f450a5.PNG)

2) Membuat componnet baru untuk mendesign dialog tambah alamat dengan menuliskan perintah  “ ng generate componnet tambah-alamat “ pada CMD / GitBush. Jika succes maka akan muncul output seperti berikut (17)

![17](https://user-images.githubusercontent.com/62318507/79405565-f9390980-7fbe-11ea-8c85-7fe22d343acd.PNG)

3) Pada saat komponen baru dibuat secara otomatis sistem Angular juga menambahkan kode baru pada file app.module.ts seperti gambar dibawah.(18)

![18](https://user-images.githubusercontent.com/62318507/79415933-b6842b00-7fd8-11ea-955d-e4e386f6acdb.PNG) 

4) Karena komponen tersebut akan ditampilkan sebagai Dialog kita perlu menambahkan komponen pata atribut entryComponent  yang ada pada file app.module.ts seperti gambar dibawah(19)

![19](https://user-images.githubusercontent.com/62318507/79415934-b71cc180-7fd8-11ea-99e4-23389ee12427.PNG) 

5) Membuat design HTML untuk tampilan dialog tambah alamat dengan menuliskan kode di bawah pada file tambah-alamat.component.html (20)

![20](https://user-images.githubusercontent.com/62318507/79415938-b84dee80-7fd8-11ea-92bc-34b0f8942bd0.PNG) 

6) Menambahkan kode perintah untuk menampilkan dialog tambah alamat pada file app.component.ts(21)

![21](https://user-images.githubusercontent.com/62318507/79415945-b97f1b80-7fd8-11ea-9b97-d833ac447357.PNG) 

7) Nemambahkan trigger pada tombol tambah alamat yang ada pada toolbar untuk memanggil fungsi yang kita buat sebelumnya yaitu buatAlamat() seperti pada gambar berikut (22)

![22](https://user-images.githubusercontent.com/62318507/79415956-bdab3900-7fd8-11ea-805c-9d073516d188.PNG) 

Jika sudah berhasil ketika kita mengklik tambah alamat yang ada di sebelah kanan toolbar maka akan muncul dialog baru seperti gambar berikut.(23)

![23](https://user-images.githubusercontent.com/62318507/79415958-bedc6600-7fd8-11ea-94a1-c97c5665b3d6.PNG) 

# 8.Membuat Dialog Detail Alamat 
1) Membuat component baru dengan menuliskan perintah  “ ng generate componnet detail-alamat “  pada CMD / GitBush (24)

![24](https://user-images.githubusercontent.com/62318507/79415967-c26fed00-7fd8-11ea-8579-2b7557436e1f.PNG) 

2) Tambahkan kode seperti gambar 24 pada file detail.alamat.componnet.html yang berfungsi mendesign tampilan dialog pada detail alamat.(25)

![25](https://user-images.githubusercontent.com/62318507/79415968-c3088380-7fd8-11ea-82ba-2624ff9d948e.PNG) 

3) Tambahkan componnet DetailAlamatComponet pada entryComponent  pada file app.module.ts .(26)

![26](https://user-images.githubusercontent.com/62318507/79416245-75d8e180-7fd9-11ea-8d77-cb4699353cc2.PNG) 

4) Tambahkan juga komponen DetailAlamatComponent pada file app.componnet.ts serta buat fungsi yang berfungsi untuk membuaka diaog detail alamat tersebut seperti gamabar dibawah (27)

![27](https://user-images.githubusercontent.com/62318507/79416246-76717800-7fd9-11ea-8a5c-5cc1c664942d.PNG) 

5) Kemudian panggil fungsi yang telah kita buat pada item detail yang ada pada file app.component.html seperti gambar dibawah(28)

![28](https://user-images.githubusercontent.com/62318507/79416251-77a2a500-7fd9-11ea-9a91-b909e14a775c.PNG) 

# 9.Membuat Dialog Konfirmasi Hapus
1) Langkah pertama yaitu dengan membuat komponen dialog konfirmasi denagn menuliskan perintah “ ng g c dialog konfirmasi” pada CMD atau GitBash (29)

![29](https://user-images.githubusercontent.com/62318507/79416258-7a04ff00-7fd9-11ea-922d-97c143652126.PNG)

2) Kemudian menambahkan DialogKonfirmasiComponent pada atribut entryComponent yang tedapat pada file app.module.ts , kemudian import DialogKonfirmasiComponent pada file app.componnet.ts, kemudian buatlah fungsi konfirmasiHapus() untuk menampilakn dialog.(30)

![30](https://user-images.githubusercontent.com/62318507/79416261-7b362c00-7fd9-11ea-86d5-9dac7cb584a3.PNG) 

3) Tambahkan kode pada dialog-konfirmasi/dialog-konfirmasi.html sesuai dengan kebutuhan dialog hapus tersebut.(31)

![31](https://user-images.githubusercontent.com/62318507/79416264-7bcec280-7fd9-11ea-81a9-1d60c7b15dca.PNG) 

4) Tambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol true.(32)

![32](https://user-images.githubusercontent.com/62318507/79416266-7c675900-7fd9-11ea-8bd3-b39e214ed21d.PNG) 

# 10.Membuat API menggunakan Codeigniter (Instalasi)
1) Agar mempermudah penginstalasi Codeigniter dapat dilakukan dengan mengunduh folder pada link https://github.com/faridsurya/restapi_codeigniter3 kemudian mengekstraknya,mengubah nama folder tersebut menjadi rest-api kemudian pindahkan folder tersebut ke dalam folder htdoc yang berada dalam folder xampp(33)

![33](https://user-images.githubusercontent.com/62318507/79416269-7d988600-7fd9-11ea-8c3f-124140ff64fa.PNG) 

# 11.Mengatur Koneksi HTTP Angular 
1) Yang pertama dilakukan yaitu meng import HttpClientModule pada file app.modul.ts(34)

![34](https://user-images.githubusercontent.com/62318507/79416272-7ec9b300-7fd9-11ea-8b57-f581a3dbe9af.PNG) 

2) Selanjutnya yaitu membuat komponen / file api service dengan menuliskan perintah “ ng g service api “ pada CMD / GitBash jika sukses maka akan terdapat output seperti pada gambar dibawah (35)

![35](https://user-images.githubusercontent.com/62318507/79416275-7ffae000-7fd9-11ea-8396-125f158582d1.PNG) 

3) perintah yang dituliskan akan menghasilkan 2 file yaitu api.service.ts dan api.service.spec.ts. kemudian tuliskan kode pada gambar dibawah ke file api.service.ts (36)

![36](https://user-images.githubusercontent.com/62318507/79416459-f39ced00-7fd9-11ea-9621-6f65da9e9b01.PNG) 

4) Setelah itu buat fungsi status() pada file api.service.ts seperti gambar di bawah (37)

![37](https://user-images.githubusercontent.com/62318507/79416460-f4358380-7fd9-11ea-9c0b-d3c866dbb1ed.PNG) 

5) Selanjutnya memanggil data pada server melalui file app.component.ts dengan menambahkan kode seperti gambar dibawah (38)

![38](https://user-images.githubusercontent.com/62318507/79416463-f566b080-7fd9-11ea-9d32-15971eb1b73d.PNG) 

6) Kemudian jalankan Aplikasi Buku Alamat tersebut masuk ke inspect fokus ke Network kemudian apakah status nya sudah jalan atau belum. Jangan lupa hidupkan XAMPP Apache dan MySql terlebih dahulu agar statusnya bisa muncul (39)

![39](https://user-images.githubusercontent.com/62318507/79416466-f7307400-7fd9-11ea-993f-a081b94a79a7.PNG) 

# 12.Menyediakan Data API 
1) Pertama yaitu membuat mysql data,untuk membuatnya dapat diakukan mengunakan phpmyadin atau mengunakan sqlYog. Buatlah Database dengan nama buku_alamat. Jika sudah buat lah tabel pada database tersebut dengan nama alamat, kemudian buat lah struktur tersebut seperti pada gambar dibawah (40)

![40](https://user-images.githubusercontent.com/62318507/79416467-f7c90a80-7fd9-11ea-822b-82dd0d584682.PNG) 

2) Jika sudah buatlah satu data dari tabel alamat tersebut dengan menggunkan perintah INSERT INTO (41)

![41](https://user-images.githubusercontent.com/62318507/79416469-f992ce00-7fd9-11ea-9528-e1be420d63d8.PNG) 

3) Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. (42)

![42](https://user-images.githubusercontent.com/62318507/79416473-fac3fb00-7fd9-11ea-80a8-13cb6acfeb45.PNG) 

# 13.Menampilkan Data pada Aplikasi Angular 
1) Update file api.service.ts sehingga seperti pada gambar di bawah (43)

![43](https://user-images.githubusercontent.com/62318507/79416475-fb5c9180-7fd9-11ea-8a82-d25e99061f20.PNG) 

2) Update file app.component.ts seperti pada gambar di bawah (44)

![44](https://user-images.githubusercontent.com/62318507/79416477-fbf52800-7fd9-11ea-86c2-9b00852386cd.PNG) 

3) Kemudian jalankan Aplikasi Buku Alamat tersebut masuk ke Inspect dan fokus Network kemudian buka baca  jika hasilnya sudah seperti pada gambar di bawah berarti sudah berhasil. (45)

![45](https://user-images.githubusercontent.com/62318507/79416482-fd265500-7fd9-11ea-9c89-f1339a5e7db7.PNG) 

4) Update file app.component.html sehingga seperti gambar di bawah (46)

![46](https://user-images.githubusercontent.com/62318507/79416486-fe578200-7fd9-11ea-839e-41e317f65b34.PNG) 

Jalankan kembali Aplikasi Buku Alamat nya maka hasilnya akan seperti berikut (47)

![47](https://user-images.githubusercontent.com/62318507/79416487-ff88af00-7fd9-11ea-8c55-2c65fbe116e6.PNG) 

# 14.Menambahkan Data Baru 
1) Buka file api.service.ts dan sesuaikan kodenya seperti pada gambar dibawah (48)

![48](https://user-images.githubusercontent.com/62318507/79416488-00b9dc00-7fda-11ea-8100-a20444a028b7.PNG) 

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php
2) Selanjutnya buka file tambah-alamat.component.ts sesuaikan seperti gambar di bawah (49)

![49](https://user-images.githubusercontent.com/62318507/79416493-044d6300-7fda-11ea-848a-681ea7def8e9.PNG) 

3) Buka file tambah-alamat.component.html dan sesuaikan seperti gambar berikut(50) 

![50](https://user-images.githubusercontent.com/62318507/79416502-08798080-7fda-11ea-9d39-a99371eb85f4.PNG) 

4) Kemudian import FormModule seperti pada gambar berikut (51)

![51](https://user-images.githubusercontent.com/62318507/79417191-85592a00-7fdb-11ea-8b52-087da05513d2.PNG) 

# 15.Membuat List Daftar Alamat Otomatis Diperbarui 
1) Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini: (52)

![52](https://user-images.githubusercontent.com/62318507/79417192-85f1c080-7fdb-11ea-8529-d7991de4a19b.PNG) 

# 16.Menampilkan Data 
1) Update file app.componnet.html yaitu dengan menyesuaikan tringger pada tombol detail yang berada pada file app.componnet.html(53)

![53](https://user-images.githubusercontent.com/62318507/79417194-87bb8400-7fdb-11ea-85de-debd8b63269b.PNG) 

2) Buka file app.componnet.ts dan sesuaikan dengan gambar berikut (54)

![54](https://user-images.githubusercontent.com/62318507/79417197-8ab67480-7fdb-11ea-9535-64a82e902d3b.PNG) 

3) Buka file detail-alamat.component.ts dan sesuaikan kodenya sepeti gambar berikut (55)

![55](https://user-images.githubusercontent.com/62318507/79417247-aae63380-7fdb-11ea-9149-7822360ba7b7.PNG) 

4) Buka file detail-alamat.componnet.html dan sesuaikan dengan gambar berikut (56)

# 17.Memperbarui Data 
1) buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). (57)

![57](https://user-images.githubusercontent.com/62318507/79417208-91dd8280-7fdb-11ea-992a-6baf81578789.PNG) 

2) Sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut(58)

![58](https://user-images.githubusercontent.com/62318507/79417213-943fdc80-7fdb-11ea-842d-9a284ced3a69.PNG) 

3) Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini: (59) 

![59](https://user-images.githubusercontent.com/62318507/79417217-96a23680-7fdb-11ea-8246-80689f70d51b.PNG) 

4) Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini: (60)

![60](https://user-images.githubusercontent.com/62318507/79417212-943fdc80-7fdb-11ea-8d8c-6a004593f426.PNG) 

# 18.Menghapus Data 
1) Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut(61)

![61](https://user-images.githubusercontent.com/62318507/79417216-9609a000-7fdb-11ea-9d0e-edbbcb5d4a1a.PNG) 

Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.(62)

![62](https://user-images.githubusercontent.com/62318507/79417219-99049080-7fdb-11ea-9a4e-0669d3fd2473.PNG) 

2) Jika terjadi error seperti gamabar berikut maka coba cek kembali apakah sudah ada fungsi ubah dan hapus pada api.service.ts jika belum maka kita perlu membuatnya seperti berikut (63,64)

![500001500149_177122](https://user-images.githubusercontent.com/62318507/79417968-a6bb1580-7fdd-11ea-816a-2f7579441332.jpg) 

![64](https://user-images.githubusercontent.com/62318507/79417799-42985180-7fdd-11ea-9059-1052bf466db0.PNG) 

# 19.Mendistibusikan Aplikasi Ke Website 
1) Tulis perintah “ ng build –base-href ./ “ pada CMD / GitBush masing masing output perintah tersebut akan menghasilkan folder dist pada Aplikasi Angular kalian, pindahkan folder dist tersebut ke folder htdoc yang berada di dalam folder xampp kemudian rubah folder dist tersebut menjadi buku-alamat (64,65)

![last1](https://user-images.githubusercontent.com/62318507/79417836-5f348980-7fdd-11ea-84e3-92b6860cfb39.PNG) 

![63](https://user-images.githubusercontent.com/62318507/79417834-5e9bf300-7fdd-11ea-90fe-f34639abaf17.PNG) 

2) Buka chrome kalian tuliskan localhost/buku-alamat jika nerhasil maka hasilnya akan seperti gambar berikut. (66)

![last2](https://user-images.githubusercontent.com/62318507/79417830-5c399900-7fdd-11ea-839c-3d114dc9cae8.PNG) 

Jangan lupa hidupkan XAMPP Apache dan MySql sebelum membuka localhost tersebut.



# Cara Mempush Data Ke Github 

1) Buka folder yang ingin di push kemudian klik kanan pilih GitBush Here 

2) Setelah itu tuliskan perintah git init untuk menginisialisasi 

![git1](https://user-images.githubusercontent.com/62318507/79426355-43d17a80-7fed-11ea-8635-19e36b7d7431.PNG)

3) Kemudian tuliskan perintah git status untuk melihat file apa saja yang belum di push 

![git2](https://user-images.githubusercontent.com/62318507/79426360-4502a780-7fed-11ea-9772-a0035288e624.PNG)

4) Kemudian tuliskan perintah git add . untuk memsukan file yang belum terpush 

![git3](https://user-images.githubusercontent.com/62318507/79426363-46cc6b00-7fed-11ea-95a8-9a03625aa26f.PNG)

5) Setelah itu tuliskan perintah git commit -m "nama comit" 

![git4](https://user-images.githubusercontent.com/62318507/79426375-492ec500-7fed-11ea-84bb-2ffe73e42e03.PNG)

6) kemudian https://github.com/Fadila1800016033/tekweblanjut_1800016033 

![git5](https://user-images.githubusercontent.com/62318507/79426378-49c75b80-7fed-11ea-9334-9cced9609889.PNG)

7) Setelah itu baru push file tersebut jika berhasil maka akan seperti gambar berikut 

![git6](https://user-images.githubusercontent.com/62318507/79426403-5055d300-7fed-11ea-87a5-c1fa646ccc19.PNG)
