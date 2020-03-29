# Proses Instalasi Angular

**Angular** adalah sebuah framework javascript yang memungkinkan kita membuat reaktif Single Page Aplication (SPA). Single Page Aplication yaitu aplikasi yang berjalan hanya pada satu halaman, tidak membutuhkan reload page meskipun nampak di url berpindah halaman.Terdapat perbedaan versi yang sangat menjurang di angular, yaitu versi Angular 1 atau AngularJS, Angular 2 dan Angular 4 atau Angular (tidak menggunakan JS).

## Cara Instalasi Angular

1. Melakukan instalasi Node.Js terlebih dahulu (caranya ada pada tugas sebelumnya [Cara instalasi Node.Js](https://github.com/Regina180016055/Tekwebuad_1800016055/wiki/Instalasi-NodeJS-pada-Windows-10) )

2. Buka cmd, masuk ke dalam folder atau lokasi tempat ingin di install angular, lalu masukkan perintah "*npm install -g @angular/cli*", kemudian tunggu proses instalasi berlangsung hingga selesai.
![](![WhatsApp Image 2020-03-28 at 13 59 21](https://user-images.githubusercontent.com/62317330/77816299-b6d98680-70fc-11ea-9ad9-8df243bf079e.jpeg))

3. Setelah selesai proses instalasi angular, cek angular apakah sudah terinstal dengan mengetik perintah " *ng --version* "
![](![WhatsApp Image 2020-03-28 at 19 08 28](https://user-images.githubusercontent.com/62317330/77821789-d76b0600-7127-11ea-8c8b-ffa6a3c84e8b.jpeg))

3. Sebelum membuat project angular, pada windows terlebih dahulu membuka *run*-lalu ketik *appdat*a- lalu buka folder *roaming* -buka folder *npm*- lalu klik url lokasi saat ini. Kemudian, cari *edit the system enviroment variables*  di windows eksplorer- klik *enviroment variables* - klik 2 kali *path*- lalu klik *new* - kemudian copy url lokasi tadi. Dilanjutkan dengan membuka folder *npm* pada- klik *node_moduls/@angular/cli/bin* - lalu copy url lokasi saat ini. kemudian copy url dengan proses yang sama seperti sebelumnya. Dengan begitu akan bisa membuat new angular.
![](![WhatsApp Image 2020-03-28 at 16 09 12](https://user-images.githubusercontent.com/62317330/77818638-ef825b80-710e-11ea-955a-7d7683b3a52f.jpeg))

3. Kemudian membuat new angular atau project angular yang baru dengan mengetikkan perintah " *ng new* " [nama project tanpa simbol dan disertai dengan angka] lalu klik enter, muncul tawaran untuk merouting angular dan klik y atau yes, lalu muncul pilihan bahasa yang digunakan salah satunya ada css, scss, dll yang pada dasarnya semua bahasa tersebut sama dan tidak jauh berbeda, namun kali ini pilih bahasa scss kemudian enter dan tunggu proses pembuatan atau create project.
![](![WhatsApp Image 2020-03-28 at 14 08 03](https://user-images.githubusercontent.com/62317330/77816489-ea68e080-70fd-11ea-82bc-6ef2ed538f23.jpeg))

4. Langkah selanjutnya yaitu, menggunakan project yang telah dibuat dengan mengetikkan perintah " *ng serve* " pada cmd.
![](![WhatsApp Image 2020-03-28 at 14 13 44](https://user-images.githubusercontent.com/62317330/77816542-63683800-70fe-11ea-9f10-4e7f7c79e359.jpeg))

5. Kemudian, buka local host untuk membuka tampilan project yang telah dibuat. Alamat local host dapat dilihat pada hasil akhir dari proses ng serve. (local host :  http://localhost:4200/)
![](![WhatsApp Image 2020-03-28 at 14 17 36](https://user-images.githubusercontent.com/62317330/77816628-0caf2e00-70ff-11ea-8562-cf8946a6cd17.jpeg))

6. Lalu, muncul tampilan seperti gambar dibawah.
![](![WhatsApp Image 2020-03-28 at 14 20 27](https://user-images.githubusercontent.com/62317330/77816666-5f88e580-70ff-11ea-8dd2-cf013dd55b02.jpeg))

7. Untuk mengembangkan project yang telah dibuat atau untuk mengedit dan menambahkan design dan lain sebagainya pada project, maka buka folder project pada lokasi yg telah ditentukan (buka folder Tekweb1800016055 di local disk c/matriks), lalu buka folder *src* dan dilanjutkan dengan membuka folder *app*, kemudian buka file ketiga file yaitu: app.component.ts, app.component.html, dan app.module.ts.
![](![WhatsApp Image 2020-03-28 at 15 41 39](https://user-images.githubusercontent.com/62317330/77818118-e8f1e500-710a-11ea-92bb-9a6aa87a7f38.jpeg))

8. Selanjutnya, buat file html dengan nama halaman-utama.html yang disimpan pada folder app.
![](![WhatsApp Image 2020-03-28 at 15 45 19](https://user-images.githubusercontent.com/62317330/77818148-28b8cc80-710b-11ea-8f64-f8b4bbf039c8.jpeg))

9. Kemudian, buka file app.component.ts yg telah dibuka sebelumnya, lalu ubahlah tujuan file pada (tamplateURL:) dengan menuliskan file halaman-utama.html yang telah dibuat sebelumnya.
![](![WhatsApp Image 2020-03-28 at 15 49 28](https://user-images.githubusercontent.com/62317330/77818228-c3191000-710b-11ea-898e-332a11faa150.jpeg))

10. Hasil edit akan ditampilkan pada localhost secara otomatis.
![](![WhatsApp Image 2020-03-28 at 15 52 14](https://user-images.githubusercontent.com/62317330/77818270-20ad5c80-710c-11ea-9208-a211a9e40e6a.jpeg))


## Cara Memasukkan Project Angular yang Telah Dibuat Ke Dalam Github dengan Menggunakan Github Dekstop

1. Download Git, kemudian install

2. Download Github Dekstop, kemudian install

3. Kemudian, buka Github dekstop lalu sign in ke akun github yang dimiliki

4. Pilih menu clone

![](![WhatsApp Image 2020-03-29 at 10 57 56](https://user-images.githubusercontent.com/62317330/77839082-64f03980-71ac-11ea-8231-77a9fef1286a.jpeg))

5. Pilih resposity yang ingin di clone, lalu klik clone

6. Kemudian, masuk ke dalam folder project angular yang ingin di clone (Tekweb1800016055) di windows eksplorer, lalu copy semua data yang ada
![](![WhatsApp Image 2020-03-28 at 17 20 11](https://user-images.githubusercontent.com/62317330/77839146-d7611980-71ac-11ea-92df-d325358dcec0.jpeg))

7. Senajutnya, buka Documents - Github - Tekweb1800016055 , kemudian paste data yang telah di copy
![](![WhatsApp Image 2020-03-29 at 11 04 19](https://user-images.githubusercontent.com/62317330/77839178-10998980-71ad-11ea-8882-26b3436650d6.jpeg))

8. Kemudian, buka kembali github dekstop dan summary mengisi pesan commit (isinya bebas saja)
![](![WhatsApp Image 2020-03-29 at 11 05 55](https://user-images.githubusercontent.com/62317330/77839202-4a6a9000-71ad-11ea-9ebe-d08103302a51.jpeg))

9. Lalu, klik commit - klik publish branch
![](![WhatsApp Image 2020-03-29 at 11 09 27](https://user-images.githubusercontent.com/62317330/77839272-c9f85f00-71ad-11ea-92e1-0fa92526018d.jpeg))

10. Terakhir, cek hasil upload project pada akun Github di repository tempat upload
![](![WhatsApp Image 2020-03-29 at 11 11 16](https://user-images.githubusercontent.com/62317330/77839312-0926b000-71ae-11ea-9542-a73438690bc1.jpeg))

