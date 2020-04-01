Langkah – langkah Membuat Navigasi Pada Angular
1. Megedit halaman_utama.html buat list baru yaitu HOME, STUDENT dan TEACHER
2. Membuat halaman HOME melalui Git Bush dari folder project, kemudian menjalankan perintah ng g component pages/home. /home disini adalah nama directory untuk menyimpan file-file seperti (.html),(.scss),(.ts) dan (.spec.ts) dari halaman HOME, file-file ini nantinya akan terbuat secara otomatis. 
![gambar](https://user-images.githubusercontent.com/62318660/78134452-62127480-744a-11ea-82d7-15eaf8d10f07.png)


3. Merouting list HOME yang telah dibuat agar dapat menampilkan isi dari home.component.html , home.component.html ini adalah sebagai file index/halaman utama dari halaman HOME kurang lebih seperti itu. Cara routingnya adalah dengan membuat objek di app-routing-module.ts yang memuat tentang home.component.html. Seperti pada gambar berikut ini.
 

4. Kemudian menambahkan tag <router-outlet></router-outlet> pada halaman_utama.html dari project yang dibuat dan menambahkan routerLink=”/home” pada tag <a></a>. Seperti gambar berikut ini. Tag <router-outlet></router-outlet> berguna untuk menampilkan hasil/isi dari home.component.html sedangkan /home pada tag <a></a> berfungsi sebagai link menuju directory home.

 

Hasil 
 

Itu tadi adalah pembuatan halaman secara otomatis, sebenarnya dalam pembuatan halaman terdapat 2 cara yaitu otomatis dan manual namun kali ini tidak menggunakan cara manual karena dapat memakan waktu yang cukup lama.

5. Membuat halaman STUDENT dan TEACHER secara otomatis dengan menggunakan langkah-langkah yang sama seperti langkah 2-4, yang membedakannya adalah nama directorynya.

App-routing-module.ts
 

App.module.ts
 

Halaman_utama.html
 


