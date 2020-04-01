# Langkah-Langkah Installasi Angular

1. Install Angular cli melalui terminal untuk Ubuntu OS dan cmd untuk Windows OS dengan menjalankan perintah `npm install -g @angular/cli` kemudian tunggu hingga proses selesai

   ![gambar](https://user-images.githubusercontent.com/62318660/78137006-c0d9ed00-744e-11ea-8b2b-4fd2499aee4f.png)

2. Cek versi angular cli yg terinstall dengan menjalankan perintah `ng versio
   ![gambar](https://user-images.githubusercontent.com/62318660/78138689-8cb3fb80-7451-11ea-97ce-4c56aa4dad4a.png)

3. Selanjutnya membuat aplikasi project baru. Sebelum membuat aplikasi project baru, siapkan terlebih dahulu folder LOCAL_PROJECT sebagai wadah untuk membuat aplikasi project baru ini. Setelah membuat folder diatas langkah selanjutnya adalah masuk ke folder tsb melalui cmd dan menjalankan perintah `ng new (nama aplikasi)` untuk membuat aplikasi. Kemudian akan muncul pertanyann “would yoi like to add angular routing?” Ketik y karena nantinya kita akan menavigasi aplikasi tersebut. Untuk stylesheet format nya pilih SCSS karena pada dasarnya SCSS sama dengan CSS namun kali ini kita akan memilih SCSS. Kemudian tunggu hingga proses selesai.

   ![gambar](https://user-images.githubusercontent.com/62318660/78139901-64c59780-7453-11ea-9c23-088d44ee3869.png)

4. Proses installasi telah selesai. Selanjutnya masuk ke aplikasi web yang telah dibuat melalui cmd kemudian jalankan perintah `ng serve` yang nantinya system akan membuat server untuk aplikasi tersebut dan men-develop file-file yang berkaitan dengan aplikasi web tersebut.

   ![gambar](https://user-images.githubusercontent.com/62318660/78140574-6ba0da00-7454-11ea-98b0-f8d60049b2d3.png)

5. Diatas tertera bahwa “Angular Live Development Server is listening on localhost:4200, open your browser on http://localhost:4200/” untuk membuka aplikasi web telah dibuat kita bisa mengaksesnya melalui alamat url tsb.

   ![gambar](https://user-images.githubusercontent.com/62318660/78140604-79eef600-7454-11ea-8068-0a2d174486ee.png)

6. Membuat file baru dengan nama “halaman_utama.html” kemudian simpan pada folder LOCAL_PROJECTS yang nantinya file ini dihunakan untuk mengisi aplikasi web yang telah dibuat. Dengan isi sebagai berikut.

   ![gambar](https://user-images.githubusercontent.com/62318660/78140671-912de380-7454-11ea-9544-808fcccc70e4.png)

7. Membuka folder LOCAL_PROJECTS kemduian buka file app.component.ts menggunakan software text editor. Selanjutnya mengganti file _app.component.html_ menjadi _halaman_utama.html_ atau sesuai dengan file .html yang telah dibuat pada baris 5 _templateUrl:_ .

   ![gambar](https://user-images.githubusercontent.com/62318660/78140699-9c810f00-7454-11ea-8d76-983249bfa3e7.png)

8. Aplikasi web telah berubah

   ![gambar](https://user-images.githubusercontent.com/62318660/78140915-eff35d00-7454-11ea-9d83-f779cc87a377.png)

# Langkah-Langkah Mengupload Project ke Git Hub

1. Sebelumnya install Git Bash terlebih dahulu
2. Klik kanan pada folder project, kemudian pilih Git Bash Here maka akan muncul command line dari Git Bash

   ![gambar](https://user-images.githubusercontent.com/62318660/78141064-25984600-7455-11ea-812d-1fd58db96825.png)

3. Mensingkronisasi Git Bash dengan akun Git Hub kita dengan cara jalankan perintah `git config  –global user.name “”username github”` dan perintah `git config –global user.email “alamat email Github”`. Selanjutnya lakukan inisialisasi dengan perintah `git init`.

   ![gambar](https://user-images.githubusercontent.com/62318660/78141154-45c80500-7455-11ea-9f9d-fa6cff07e7ba.png)

4. Menambahkan project dengan cara menjalankan perintah `git add .` .

   ![gambar](https://user-images.githubusercontent.com/62318660/78141194-55dfe480-7455-11ea-9e9b-b2e788799e70.png)

5. Menjalankan perintah `git commit -m` sebagai penanda update.

   ![gambar](https://user-images.githubusercontent.com/62318660/78141326-8c1d6400-7455-11ea-81f8-64fa2d8ef97c.png)

6. Meremote dengan perintah `git remote add origin (url repository)` kemudian Mengupload project dengan cara menjalankan perintah `git push origin master`. Jika masih terdapat error jalankan perintah `git push origin master –force`.

   ![gambar](https://user-images.githubusercontent.com/62318660/78141332-8f185480-7455-11ea-95e9-0c2ab26d51e6.png)


 


