# Membuat Navigasi Halaman Dengan Angular Pada Windows
**Navigasi** atau pandu arah adalah penentuan kedudukan (position) dan arah perjalanan baik di medan sebenarnya atau di peta, dan oleh sebab itulah pengetahuan tentang pedoman arah (compass) dan peta serta teknik penggunaannya haruslah dimiliki dan dipahami.Sebagian besar situs web memiliki banyak halaman, misalnya Tentang Kami dan Kontak. Sangat penting untuk mengatur halaman-halaman ini dengan cara yang sesuai untuk situs web. Menambahkan menu navigasi ke situs, yang muncul di bagian atas setiap halaman situs, menawarkan cara yang ampuh untuk membantu pengunjung menemukan jalan untuk menjelajah dengan mudah. 

## Langkah Pembuatan Navigasi Halaman Dengan Cara Otomatis

1. Menjalankan Project angular yang telah dibuat dengan perintah "*ng-serve*" pada cmd.
![WhatsApp Image 2020-04-01 at 17 34 33](https://user-images.githubusercontent.com/62317330/78143657-259e4300-7461-11ea-91d8-9962efa17e1f.jpeg)
2. Membuka file *halaman-utama.html* lalu membuat script html seperti gambar dibawah ini.
![WhatsApp Image 2020-04-01 at 21 43 20](https://user-images.githubusercontent.com/62317330/78144176-d99fce00-7461-11ea-9635-965d4bfd1306.jpeg)

4. Membuka 3 file yang ada pada folder app, yaitu : 
![WhatsApp Image 2020-04-01 at 21 45 18](https://user-images.githubusercontent.com/62317330/78144425-2d121c00-7462-11ea-873c-cf7153c92f2d.jpeg)

5. Masuk ke dalam folder project angular (Tekweb1800016055). Kemudian, klik kanan dan pilih "*Git Bash*"
![WhatsApp Image 2020-04-01 at 21 47 41 (1)](https://user-images.githubusercontent.com/62317330/78146310-92670c80-7464-11ea-90e4-4d13f74f7aaa.jpeg)

7. Lalu, muncul console dan ketikkan perintah untuk membuat page baru yaitu "*ng generate component pages/home*".
![WhatsApp Image 2020-04-01 at 19 23 16](https://user-images.githubusercontent.com/62317330/78146054-3ac8a100-7464-11ea-8dc5-6129aa559d28.jpeg)

8. Membuka folder app pada folder project angular (Tekweb1800016055) kemudian akan terbuat dengan otomatis folder pages yang berisikan folder home yang telah dibuat sebelumnya.
![image](https://user-images.githubusercontent.com/62317330/78146738-28029c00-7465-11ea-9366-3781ec05332a.png)

9. Kemudian, pada file app.module.ts.html akan secara otomatis muncul "*import { HOMEComponent } from './pages/home/home.component';*", dan pada bagian declarations nya tambahkan dengan "*HOMEComponent*".
![image](https://user-images.githubusercontent.com/62317330/78152774-dd851d80-746c-11ea-9529-67c5e8c56571.png)

10. Pada file app-routing.module.ts.html harus menambahkan "*import { HOMEComponent } from './pages/home/home.component';*" di bagian atas, dan menambahkan object baru pada router yaitu " *path:'home',component:HOMEComponent* ".
![image](https://user-images.githubusercontent.com/62317330/78153129-54221b00-746d-11ea-9ca9-534d6299f5d8.png)

11. Kemudian, pada file navigasi-utama.html tambahkan " *routerLink="/home"* " setelah perintah *href* pada line *HOME*
![image](https://user-images.githubusercontent.com/62317330/78153267-7320ad00-746d-11ea-902f-2caf1136f9d0.png)

12. Jalankan LocalHost pada Google Crome atau sejenisnya, klik navigasi HOME dan akan muncul tulisan " *Tampilan untuk halaman home . . . * " pada bagian bawah.
![image](https://user-images.githubusercontent.com/62317330/78154619-09090780-746f-11ea-9a4f-731a7994a76b.png)

13. Munculnya tulisan pada bagian bawah saat mengklik home karena adanya script (<router-outlet></router-outlet>) pada file navigasi-uatama.html yang dapat memanggil home.component.html yang dimliki oleh home. Sehingga tulisan bagian bawah tersebut dapat diedit sesuai kebutuhan.
![image](https://user-images.githubusercontent.com/62317330/78154669-1b834100-746f-11ea-9c8c-83de730c0776.png)

## Langkah Pembuatan Navigasi Halaman Dengan Cara Manual

1. Membuka lokasi file project angular (Tekweb1800016055), kemudian menuju ke folder *..\src\app\pages* , kemudian buat new folder dengan nama student
![image](https://user-images.githubusercontent.com/62317330/78154860-54bbb100-746f-11ea-9296-fe8df54c2134.png)

2. Copy seluruh isi dari folder home ke folder student yang baru saja di buat
![image](https://user-images.githubusercontent.com/62317330/78154962-7452d980-746f-11ea-87ac-456a736c8c26.png)

3. Kemudian, edit setiap file dan isi script file yang ada sesuai dengan nama file yang ada (dengan nama student), disesuaikan dengan gambar screenshot sebelumnya. Kemudian lakukan langkah 10-13 pada materi langkah pembuatan navigasi halaman dengan cara otomatis. Hasil akhir akan sama seperti cara otomatis 👍 

**Langkah terakhir adalah kirim ke github dengan cara yang sama seperti langkah yang ada pada materi** [Instalasi Angular](https://github.com/Regina180016055/Tekwebuad_1800016055/wiki/Instalasi-Angular-pada-Windows-10).

**Sekian dulu, terimakasih atas sega bantuannya** 👍 
