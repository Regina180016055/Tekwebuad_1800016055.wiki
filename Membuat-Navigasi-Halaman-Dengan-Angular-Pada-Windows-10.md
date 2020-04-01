# Membuat Navigasi Halaman Dengan Angular Pada Windows
**Navigasi** atau pandu arah adalah penentuan kedudukan (position) dan arah perjalanan baik di medan sebenarnya atau di peta, dan oleh sebab itulah pengetahuan tentang pedoman arah (compass) dan peta serta teknik penggunaannya haruslah dimiliki dan dipahami.Sebagian besar situs web memiliki banyak halaman, misalnya Tentang Kami dan Kontak. Sangat penting untuk mengatur halaman-halaman ini dengan cara yang sesuai untuk situs web. Menambahkan menu navigasi ke situs, yang muncul di bagian atas setiap halaman situs, menawarkan cara yang ampuh untuk membantu pengunjung menemukan jalan untuk menjelajah dengan mudah. 

## Langkah Pembuatan Navigasi Halaman Dengan Cara Otomatis

1. Menjalankan Project angular yang telah dibuat dengan perintah "*ng-serve*" pada cmd.
2. Membuat file html dengan judul "*navigasi-halaman*" akan tetapi dapat juga menggunakan file html sebelumnya yaitu "*halaman-utama*" akan tetapi untuk kali ini membuat yang baru agar lebih tertata filenya.
3. Membuat script html seperti gambar dibawah ini.
4. Membuka 3 file yang ada pada folder app
5. Masuk ke dalam folder project angular (Tekweb1800016055)
6. Kemudian, klik kanan dan pilih "*Git Bash*"
7. Lalu, muncul console dan ketikkan perintah untuk membuat page baru yaitu "*ng generate component pages/home*".
8. Membuka folder app pada folder project angular (Tekweb1800016055) kemudian akan terbuat dengan otomatis folder pages yang berisikan folder home yang telah dibuat sebelumnya.
9. Kemudian, pada file app.module.ts.html akan secara otomatis muncul "*import { HOMEComponent } from './pages/home/home.component';*", dan pada bagian declarations nya tambahkan dengan "*HOMEComponent*".
10. Pada file app-routing.module.ts.html harus menambahkan "*import { HOMEComponent } from './pages/home/home.component';*" di bagian atas, dan menambahkan object baru pada router yaitu " *path:'home',component:HOMEComponent* ".
11. Kemudian, pada file navigasi-utama.html tambahkan " *routerLink="/home"* " setelah perintah *href* pada line *HOME*
12. Jalankan LocalHost pada Google Crome atau sejenisnya, klik navigasi HOME dan akan muncul tulisan " *Tampilan untuk halaman home . . . * " pada bagian bawah.
13. Munculnya tulisan pada bagian bawah saat mengklik home karena adanya script (<router-outlet></router-outlet>) pada file navigasi-uatama.html yang dapat memanggil home.component.html yang dimliki oleh home. Sehingga tulisan bagian bawah tersebut dapat diedit sesuai kebutuhan.

## Langkah Pembuatan Navigasi Halaman Dengan Cara Manual

1. Membuka lokasi file project angular (Tekweb1800016055), kemudian menuju ke folder *..\src\app\pages* , kemudian buat new folder dengan nama student
2. Copy seluruh isi dari folder home ke folder student yang baru saja di buat
3. Kemudian, edit setiap file yang ada 