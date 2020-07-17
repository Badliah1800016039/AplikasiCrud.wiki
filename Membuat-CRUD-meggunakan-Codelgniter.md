Sebelumnya kita membuat Login_Form dengan CodeIgniter, sekarang kita lanjutkan untuk membuat halaman User yang didalamnya memuat CRUD yaitu Create, Read, Update, dan Delete. Kita akan menggunakan database yang sebelumnya sudah dibuat. Untuk tampilan dari halaman user akan memuat tombol untuk tambah data, edit, delete, dan logout, kemudian apabila tombol delete di klik akan menampilkan dialog konfirmasi sebelum data dihapus.

_1. Fungsi untuk menampilkan Data_

Membuat fungsi untuk menampilkan data. Membuat fungsi untuk menampilkan data yang ada di database. Kita buka model M_user kemudian tambahkan fungsi get_user berikut.

![Capture1](https://user-images.githubusercontent.com/62325591/87803224-0c9a8180-c807-11ea-8f6e-1ba280ce8710.PNG)

_2. Membuat Controller User_

Selanjutnya buat controller untuk menampilkan view, buat dengan nama User, kemudian tambahkan kodenya

![Capture2](https://user-images.githubusercontent.com/62325591/87803230-0dcbae80-c807-11ea-9eb5-6c44f3a0c44a.PNG)

_3. Membuat Halaman User View_

Lalu membuat halaman untuk menampilkan datanya, di folder Views buatlah file dengan nama user_views tambahkan kodenya.
Kode dibawah menggunakan Framework Bootstrap untuk menyusun halaman, lalu disitu sudah menambahkan button tambah data, edit, log out dan delete. Kemudian kita menambahkan fungsi pada kode javascript untuk memunculkan dialog konfirmasi apabila menekan button hapus.

![Capture3 1](https://user-images.githubusercontent.com/62325591/87803231-0dcbae80-c807-11ea-9e98-b7a1018a6131.PNG)

![Capture3 2](https://user-images.githubusercontent.com/62325591/87803232-0e644500-c807-11ea-9ed5-fc04a5516d0b.PNG)

_4. Membuat Halaman Tambah Data_

Sama seperti sebelumnya kita akan membuat view untuk menampilkan form tambah data, kita juga menggunakan bootstrap disini. Oke tambahkan kode berikut ini.

![Capture4](https://user-images.githubusercontent.com/62325591/87803233-0efcdb80-c807-11ea-90a7-d3283af68a3c.PNG)

_5. Membuat Halaman Edit Data_

Sama seperti sebelumnya kita buat file di dalam folder Views untuk menampilkan view edit data, tambahkan kode berikut ini.

![Capture5](https://user-images.githubusercontent.com/62325591/87803234-0f957200-c807-11ea-9beb-6967bbe6bbac.PNG)

_6. Membuat fungsi pada data pada model_

buka model yang sudah kita buat tadi yaitu M_user, kemudian disini kita akan membuat fungsi saveUser untuk menyimpan data user. Kita menggunakan query builder CI 4 seperti berikut, tambahkan kode ini.

![Capture6](https://user-images.githubusercontent.com/62325591/87803236-0f957200-c807-11ea-8df1-9bb541a6dc22.PNG)

_7. Membuat fungsi untuk menghapus data pada model_

Masih di dalam model M_user tambahkan fungsi untuk menghapus data berikut

![Capture7](https://user-images.githubusercontent.com/62325591/87803237-102e0880-c807-11ea-8787-7a80ec2c81d7.PNG)

_8. Membuat fungsi untuk update_

Tambahkan satu fungsi lagi di M_user untuk melakukan update data

![Capture8](https://user-images.githubusercontent.com/62325591/87803239-10c69f00-c807-11ea-82ca-a07855051c20.PNG)

_9. Membuat fungsi tambah data_

Masuk kedalam controller user kemudian tambahkan fungsi berikut

![Capture9](https://user-images.githubusercontent.com/62325591/87803243-10c69f00-c807-11ea-9b0c-620c8eeb3979.PNG)

_10. Membuat fungsi Delete_

Masih di dalam controller, kita buat fungsi delete untuk menghapus data apabila tombol delete di klik pada halaman user yang tadi sudah kita arahkan.

![Capture10](https://user-images.githubusercontent.com/62325591/87803244-115f3580-c807-11ea-82e9-225c2d1aa585.PNG)

_11. Membuat fungsi edit dan update data_

Kemudian kita buat fungsi lagi di dalam controller user untuk edit dan hapus data, tambahkan kode berikut.

![Capture11](https://user-images.githubusercontent.com/62325591/87803247-11f7cc00-c807-11ea-9a09-4b1f78ecfdef.PNG)

_12. Redirect dari login ke user_

Terakhir kita akan redirect ke halaman user apabila berhasil login, kita hanya tinggal mengganti viewnya saja ketika login berhasil.

![Capture12](https://user-images.githubusercontent.com/62325591/87803249-11f7cc00-c807-11ea-9e01-e3c84590e876.PNG)

_13. Maka akan muncul hasil_

    - muncul halaman login

![Capture13](https://user-images.githubusercontent.com/62325591/87803252-12906280-c807-11ea-86c1-c96dd21fab86.PNG)

    - Lalu akan menampilkan halaman user ketika berhasil login dan menampilkan data user 
    - Jika ingin menambah data klik tombol tambah data, maka akan mengarah ke halaman untuk menambah data user
    - kemudian tekan save maka akan kembali ke halaman data user
    - Jika ingin menghapus data, maka akan tampil dialog konfirmasi ketika tombol delete di klik 
    - Klik tombol edit bila ingin mengedit data dan kemudian save kembali.

