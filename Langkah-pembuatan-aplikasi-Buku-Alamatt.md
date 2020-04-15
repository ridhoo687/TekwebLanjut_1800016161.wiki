1800016161 Arridho Ramadhan Firdaus
Prak Tekweb Lanjut D
Kelas teori B
Langkah pembuatan aplikasi Buku-Alamat


1.	buat folder Buku-Alamat dengan angular menggunakan perintah ng new buku-alamat
2.	setelah itu kita pasangkan template nya dengan perintah ng add @angular/material
![image](https://user-images.githubusercontent.com/62318150/79073605-b56da800-7d11-11ea-8713-03d689ba8641.png)
3.	lalu di app.module.ts masukan codingan seperti gambar
![image](https://user-images.githubusercontent.com/62318150/79073614-c4545a80-7d11-11ea-864c-73a6b5f59af7.png)
![image](https://user-images.githubusercontent.com/62318150/79073619-cdddc280-7d11-11ea-89d9-05d5836d1f21.png)
4.	lalu di app.component.ts masukan fungsi" seperti dibawah
![image](https://user-images.githubusercontent.com/62318150/79073632-d7ffc100-7d11-11ea-91f9-8be8565ea2b5.png)
![image](https://user-images.githubusercontent.com/62318150/79073641-e221bf80-7d11-11ea-80a5-920b73d37380.png)
5.	app.component.html
![image](https://user-images.githubusercontent.com/62318150/79073663-02517e80-7d12-11ea-8c9a-cfb9f941e25d.png)
![image](https://user-images.githubusercontent.com/62318150/79073665-09788c80-7d12-11ea-85f4-ab86b2a7a81f.png)
6.	app.component.css
![image](https://user-images.githubusercontent.com/62318150/79073671-10070400-7d12-11ea-8203-10538fa1faf6.png)
7.	selanjutnya buat folder tambah-alamat dengan perintah ng g c tambah-alamat dan pada tambah-alamat.component.ts masukan coding dibawah ini
![image](https://user-images.githubusercontent.com/62318150/79073677-18f7d580-7d12-11ea-8559-396db596b86a.png)
8.	pada tambah-alamat.component.html masukan codingan seperti dibawah
![image](https://user-images.githubusercontent.com/62318150/79073689-23b26a80-7d12-11ea-89a9-14e673bb7924.png)
![image](https://user-images.githubusercontent.com/62318150/79073692-2c0aa580-7d12-11ea-8ee0-7e2f34713f24.png)
9.	lalu buat juga folder detail-alamat dengan perintah ng g c detail-alamat dan pada detail-alamat.component.ts masukan coding seperti ini 
![image](https://user-images.githubusercontent.com/62318150/79073694-3167f000-7d12-11ea-8a1e-4654f47088fc.png)
10.	pada detail-alamat.component.html kita isikan seperti dibawah
![image](https://user-images.githubusercontent.com/62318150/79073703-3a58c180-7d12-11ea-9898-79a544bdffe3.png)
11.	buat juga dialog-konfirmasi dengan perintah ng g c dialog-konfirmasi dan pada dialog-konfirmasi.component.ts kita isikan seperti ini
![image](https://user-images.githubusercontent.com/62318150/79073709-417fcf80-7d12-11ea-9f34-214bf0af39d5.png)
12.	dialog-konfirmasi.html
![image](https://user-images.githubusercontent.com/62318150/79073717-4775b080-7d12-11ea-9fd6-7e501e78c619.png)
13.	lalu download folder https://github.com/faridsurya/restapi_codeigniter3 setelah itu extract pada xampp/htdocs dan ubah nama folder extract menjadi rest-api
![image](https://user-images.githubusercontent.com/62318150/79073725-4c3a6480-7d12-11ea-836c-0e204734a85b.png)
14.	lalu codingan dibawah diisikan pada api.service.ts
![image](https://user-images.githubusercontent.com/62318150/79073730-52304580-7d12-11ea-897f-806b523ee37d.png)
15.	lalu bikin database buku_alamat dengan tabel alamat dan sesuaikan kolom seperti ini
![image](https://user-images.githubusercontent.com/62318150/79073735-59575380-7d12-11ea-88fe-ce1729b93f80.png)
16.	jalankan perintah ng build --base-href ./ dan pindahkan folder dist ke xampp/htdocs, ubah nama folder dist menjadi buku-alamatt agar bisa dijalan dibrowser
![image](https://user-images.githubusercontent.com/62318150/79073744-5f4d3480-7d12-11ea-8e2f-2cf25197f16f.png)
17.berikut adalah hasil pembuatan aplikasi buku alamat saya ,
1.	Tambah alamat
![image](https://user-images.githubusercontent.com/62318150/79361570-a97f2180-7f6f-11ea-8b8c-bc0d92be9fcd.png)
2.	Detail alamat
![image](https://user-images.githubusercontent.com/62318150/79361585-b1d75c80-7f6f-11ea-9f5d-9e3d85e3cbe2.png)
3.	Edit alamat
![image](https://user-images.githubusercontent.com/62318150/79361604-b7cd3d80-7f6f-11ea-97cc-51b8ce27bc2d.png)
4.	Hapus alamat
![image](https://user-images.githubusercontent.com/62318150/79361716-e3e8be80-7f6f-11ea-95df-f070d1fb56f6.png)

