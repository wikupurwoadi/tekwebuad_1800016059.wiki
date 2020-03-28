Langkah-Langkah Installasi Angular
1. Install Angular cli melalui terminal untuk Ubuntu OS dan cmd untuk Windows OS dengan menjalankan perintah `npm install -g @angular/cli` kemudian tunggu hingga proses selesai

  
2. Cek versi angular cli yg terinstall dengan menjalankan perintah `ng versio
![angular_terinstall](https://user-images.githubusercontent.com/62318660/77820215-278b9d80-7113-11ea-9c55-a49adb63a95a.PNG)

3. Selanjutnya membuat aplikasi project baru. Sebelum membuat aplikasi project baru, siapkan terlebih dahulu folder LOCAL_PROJECT sebagai wadah untuk membuat aplikasi project baru ini. Setelah membuat folder diatas langkah selanjutnya adalah masuk ke folder tsb melalui cmd dan menjalankan perintah `ng new (nama aplikasi)` untuk membuat aplikasi. Kemudian akan muncul pertanyann “would yoi like to add angular routing?” Ketik y karena nantinya kita akan menavigasi aplikasi tersebut. Untuk stylesheet format nya pilih SCSS karena pada dasarnya SCSS sama dengan CSS namun kali ini kita akan memilih SCSS. Kemudian tunggu hingga proses selesai.

4. Proses installasi telah selesai. Selanjutnya masuk ke aplikasi web yang telah dibuat melalui cmd kemudian jalankan perintah `ng serve` yang nantinya system akan membuat server untuk aplikasi tersebut dan men-develop file-file yang berkaitan dengan aplikasi web tersebut.

5. Diatas tertera bahwa “Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/” untuk membuka aplikasi web telah dibuat kita bisa mengaksesnya melalui alamat url tsb.

6. Membuat file baru dengan nama “halaman_utama.html” kemudian simpan pada folder LOCAL_PROJECTS yang nantinya file ini dihunakan untuk mengisi aplikasi web yang telah dibuat. Dengan isi sebagai berikut.

7. Membuka folder LOCAL_PROJECTS kemduian buka file app.component.ts menggunakan software text editor. Selanjutnya mengganti file _app.component.html_ , perhatikan pada baris 5 _templateUrl:_ menjadi _halaman_utama.html_ atau sesuai dengan file .html yang telah dibuat.

8. Aplikasi web telah berubah
 

Langkah-Langkah Mengupload Project ke Git Hub

1. Sebelumnya install Git Bash terlebih dahulu
2. Klik kanan pada folder project, kemudian pilih Git Bash Here maka akan muncul command line dari Git Bash
3. Mensingkronisasi Git Bash dengan akun Git Hub kita dengan cara jalankan perintah `git config  –global user.name “”username github”` dan perintah `git config –global user.email “alamat email Github”`. Selanjutnya lakukan inisialisasi dengan perintah `git init`.
4. Menambahkan project dengan cara menjalankan perintah `git add .` .
5. Menjalankan perintah `git commit -m` sebagai penanda update.
6. Meremote dengan perintah `git remote add origin (url repository)` kemudian Mengupload project dengan cara menjalankan perintah git push origin master. Jika masih terdapat error jalankan perintah `git push origin master –force`.

 


