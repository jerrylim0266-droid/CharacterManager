# Character Manager — TP3 (Java Visual SIH-6406)

Character Manager adalah aplikasi Java sederhana untuk membuat dan mengelola karakter game menggunakan konsep pemrograman berorientasi objek. Aplikasi ini memodelkan nama, jenis, level, HP, attack, dan mana karakter, serta menyediakan pemeriksaan status hidup melalui method `isAlive()`.

# Hasil Program terminal

Berikut screenshot hasil eksekusi aplikasi:

![Hasil eksekusi Character Manager](images/Screenshot%20MainWindow.png)

# Fitur Analitik Rancangan Sendiri -TP5

Fitur tambahan yang dibuat adalah `renameCharacter(oldName, newName)` pada
`CharacterManager`. Method ini mengganti nama karakter yang sudah terdaftar,
tetapi hanya jika karakter dengan nama lama ditemukan dan nama baru tidak
kosong serta belum digunakan oleh karakter lain. Jika validasi gagal, method
mengembalikan `false` dan data karakter tidak diubah; jika berhasil,
mengembalikan `true`.

Fitur ini berguna untuk memperbarui nama karakter tanpa menghapus lalu membuat
karakter baru, sehingga tipe, level, dan atribut lainnya tetap dipertahankan.
Encapsulation tetap terjaga karena method bekerja langsung pada koleksi internal
`CharacterManager` tanpa mengembalikan atau mengekspos `ArrayList` tersebut.
Pengujiannya di `Main.java` menunjukkan bahwa penggantian nama Merlin menjadi
Arjuna ditolak karena nama Arjuna sudah dipakai, sedangkan penggantian Merlin
menjadi Gandalf berhasil.

# MainWindow v0.4, Data Dinamis & Analisis MVC -TP8

# Screenshot MainWindow

Screenshot berikut menunjukkan tampilan sebelum refactor v0.4; versi saat ini
menampilkan daftar karakter sebagai kartu berwarna dan tidak menampilkan
rata-rata level.

![MainWindow menampilkan 5 karakter dan rata-rata level 4,4](images/MainWindow-TP8.png)

# Aliran Data dan MVC

`Main.java` membuat data karakter melalui `CharacterManager`, lalu mengirim
manager tersebut ke `MainWindow`. Form menambahkan data melalui manager,
sementara jendela memperbarui daftar setelah karakter berhasil disimpan. Model
mengelola data, sedangkan view bertugas menampilkan data; GUI dijalankan di
Event Dispatch Thread menggunakan `SwingUtilities.invokeLater()`.


# Karakter Tambahan

- Luna — `HEALER`, level 2: dipilih sebagai karakter pendukung dengan level
  lebih rendah agar variasi level terlihat dan memengaruhi rata-rata.
- Jerry — `WARRIOR`, level 8: dipilih sebagai karakter petarung level
  tinggi untuk menambah variasi level dan tipe karakter.


# TP10 — AppTheme, Properti Swing, dan MVC

# Perbandingan tampilan

Sebelum (MainWindow v0.3):

![MainWindow v0.3 sebelum penerapan tema](images/MainWindow-TP8.png)

Sesudah (MainWindow v0.4):

![MainWindow v0.4 dengan AppTheme](images/Screenshot%20MainWindow-TP10.v4.0.png)

Warna disimpan di `AppTheme` karena warna adalah keputusan presentasi, bukan data karakter. Dengan begitu, `Character` tetap bisa dipakai tanpa bergantung pada AWT atau Swing, sementara View dapat mengganti palet tanpa mengubah Model. Arah dependensi tetap satu arah: View membaca `CharacterType` dari Model untuk memilih warna, tetapi Model tidak mengenal View. Pemusatan ini juga mencegah aturan tampilan yang sama tersebar dan berbeda-beda di banyak komponen.

# Hasil run v0.4

Program berhasil menampilkan enam karakter. Level 5 ke atas ditampilkan dengan
teks emas tebal, sedangkan warna kartu mengikuti role masing-masing.

```text
Daftar Karakter (6)
Arjuna     | WARRIOR | Lv.5 | HP:150 | ATK:35
Merlin     | MAGE    | Lv.3 | HP:130 | ATK:25
Athena     | ARCHER  | Lv.4 | HP:140 | ATK:30
Gatotkaca  | WARRIOR | Lv.7 | HP:170 | ATK:45
Morgana    | MAGE    | Lv.1 | HP:110 | ATK:15
Luna       | HEALER  | Lv.2 | HP:120 | ATK:20
```

![Hasil run MainWindow v0.4](images/Screenshot%20MainWindow-TP10.v4.0.png)

# dua porpeti tambahan

- Tooltip detail menampilkan role, HP, dan ATK ketika kartu disorot, sehingga informasi tambahan tersedia tanpa membuat daftar lebih padat.
- Border sesuai role mengulang kode warna role pada tepian kartu, sehingga jenis karakter tetap mudah dibedakan dan tampil konsisten.

# TP12 — Layout Adaptif dan Pengamatan Resize

# Wireframe

```text
+------------------------------------------------------------------+
| Character Manager v0.6                               9 karakter  |
| Karakter: 9  | Role: 4  | Rata-rata level: 4.2  | Level tertinggi: 8 |
+------------------+-----------------------------------+-----------+
| Form Tambah      | Daftar karakter (JScrollPane)     | Legenda   |
| Nama             | kartu 1                           | WARRIOR   |
| Role             | kartu 2                           | MAGE      |
| Level            | ...                               | ARCHER    |
| Simpan           |                                   | HEALER    |
+------------------+-----------------------------------+-----------+
| Total: 9 karakter | Siap                                      v0.5 |
+------------------------------------------------------------------+
```

# Screenshot Pengujian TP12

Ketiga screenshot berikut diambil dari build terbaru yang menampilkan form di `WEST`. Screenshot pertama menunjukkan ukuran awal, screenshot kedua jendela diperlebar, dan screenshot ketiga daftar digulir hingga scrollbar terlihat. Judul jendela menampilkan `v0.6`, sedangkan status bar tetap menampilkan `v0.5` sebagai penanda versi TP12.

![Ukuran awal](images/TP12-ukuran-awal.png)

![Jendela dilebarkan](images/TP12-jendela-dilebarkan.png)

![Jendela dikecilkan sampai scrollbar terlihat](images/TP12-scrollbar-terlihat.png)

# Pengamatan resize

| Kondisi | Prediksi | Hasil Pengamatan |
|---|---|---|
| Ukuran awal | Header, statistik, form, legenda, status, dan daftar terlihat; scrollbar muncul jika semua kartu tidak muat. | Form, statistik, daftar, legenda, dan status terlihat. Sembilan kartu melebihi tinggi area daftar sehingga scrollbar vertikal tersedia. |
| Jendela dilebarkan | `CENTER` mengambil ruang tambahan; kartu tetap satu kolom. | Area daftar melebar dan sembilan kartu tetap tersusun satu kolom; seluruh kartu terlihat pada screenshot. |
| Jendela dikecilkan | `CENTER` menyempit dan scrollbar muncul; kartu yang tidak muat dapat diakses dengan menggulir. | Setelah jendela diperbesar lalu dikembalikan ke ukuran lebih kecil, scrollbar vertikal terlihat dan daftar dapat digulir untuk melihat kartu lainnya. |

Jendela menggunakan `BorderLayout`: header berada di `NORTH`, form di `WEST`, daftar berscroll di `CENTER`, legenda di `EAST`, dan status di `SOUTH`. Di dalam header, baris judul memakai `BorderLayout` dan empat statistik disusun dalam `GridLayout(2, 2)`. Kartu memakai `GridLayout(0, 1)` di dalam panel pembungkus yang ditempatkan pada `NORTH` sebuah `JScrollPane`, sehingga daftar tetap satu kolom dan dapat digulir. Panel statistik dipilih karena selnya seragam; `FlowLayout` ditolak karena label dapat berpindah baris ketika lebar jendela berubah.

Judul jendela `v0.6` menandai versi aplikasi terbaru yang sudah memiliki form, sedangkan label status `v0.5` dipertahankan sesuai target Mini-Challenge TP12.


# TP14 — Validasi Form dan Mini-Challenge

# Screenshot hasil pengujian

![Error nama kosong](images/TP14-nama-kosong.png)

![Error nama duplikat](images/TP14-nama-duplikat.png)

![Sukses dengan kartu baru](images/TP14-kartu-baru.png)

# Aturan validasi tambahan

- Nama tidak boleh memiliki dua spasi berurutan (View). Aturan ini
  menyangkut format masukan dari form dan memberi umpan balik langsung sebelum
  data diserahkan ke Model. Input tetap di-`trim()` lebih dahulu.
- Daftar maksimal 20 karakter (Model / `CharacterManager`). Batas koleksi
  harus berlaku untuk semua pemanggil `addCharacter()`, bukan hanya form.
  Jika batas tercapai, Model melempar `IllegalArgumentException` agar form
  menampilkan pesan Model yang sama seperti aturan level Mage.

# Aturan Mini-Challenge

Karakter `MAGE` tidak boleh memiliki level di atas 60. Aturan ini berada pada
Model (`Character`) agar tetap berlaku walaupun objek dibuat di luar GUI.
Konstruktor menolak input tersebut dengan `IllegalArgumentException`; form
yang sudah menangani exception Model menampilkan pesannya tanpa validasi Mage
khusus di View. `setLevel()` juga menerapkan batas yang sama.

# Tabel uji validasi

Pengujian dilakukan pada form dan Model. Hasil nyata berikut adalah hasil
verifikasi implementasi, bukan klaim screenshot pengujian manual.

| Input | Hasil diharapkan | Hasil nyata | Lapisan yang menangkap | Catatan/perbaikan |
|---|---|---|---|---|
| `MAGE`, level 60 | Diterima | Diterima | Model | Sesuai harapan; tidak perlu perbaikan. |
| `MAGE`, level 61 | Ditolak; pesan level Mage maksimal 60 | Ditolak; pesan sesuai | Model | Sesuai harapan; pesan Model tampil di form. |
| `WARRIOR`, level 99 | Diterima | Diterima | Model | Sesuai harapan; tidak perlu perbaikan. |
| `WARRIOR`, level 0 | Ditolak; level harus 1–99 | Ditolak; pesan sesuai | Model | Sesuai harapan; tidak perlu perbaikan. |
| Nama `Ari  Jaya` | Ditolak; spasi berurutan | Ditolak; pesan sesuai | View | Sesuai harapan; tidak perlu perbaikan. |
| Nama `Ari3` | Ditolak; karakter selain huruf/spasi | Ditolak; pesan sesuai | View | Sesuai harapan; tidak perlu perbaikan. |
| Nama kosong | Ditolak; nama wajib diisi | Ditolak; pesan sesuai | View | Sesuai harapan; tidak perlu perbaikan. |
| Nama duplikat `Arjuna` | Ditolak; nama sudah dipakai | Ditolak; pesan sesuai | View | Sesuai harapan; tidak perlu perbaikan. |
| Spasi luar pada `  Arjuna  `, jika belum terdaftar | Diterima sebagai `Arjuna` | Diterima sebagai `Arjuna` | View (`trim()`), lalu Model | Sesuai harapan; input dibersihkan dengan `trim()`. |
| Penambahan karakter ke-20 | Diterima | Diterima | Model (`CharacterManager`) | Sesuai harapan; tidak perlu perbaikan. |
| Penambahan karakter ke-21 | Ditolak; daftar maksimal 20 | Ditolak; pesan sesuai | Model (`CharacterManager`) | Sesuai harapan; pesan Model tampil di form. |

# Kompromi implementasi sementara

Form memakai `ActionListener` sederhana pada tombol Simpan dan aksi Enter di
field nama agar alur dapat diuji tanpa pola event yang lebih kompleks. Setelah
validasi, form memanggil `CharacterManager` secara langsung tanpa controller
atau service perantara. Pilihan ini mengurangi kode untuk aplikasi pembelajaran
kecil, tetapi membuat form lebih bergantung pada API manager dan lebih sulit
diuji terisolasi. Jika aplikasi berkembang, alur tersebut dapat dipindahkan ke
controller dan dependency manager dapat diabstraksikan.

# Struktur Folder Project

```text
CharacterManager/
├── README.md
├── images/
│   ├── Screenshot MainWindow.png
│   ├── MainWindow-TP8.png
│   ├── Screenshot MainWindow-TP10.v4.0.png
│   ├── screenshot output CRUD.png
│   ├── TP12-ukuran-awal.png
│   ├── TP12-jendela-dilebarkan.png
│   ├── TP12-scrollbar-terlihat.png
│   ├── TP14-nama-kosong.png
│   ├── TP14-nama-duplikat.png
│   └── TP14-kartu-baru.png
└── src/
    ├── Main.java
    └── com/
        └── unpri/
            └── charactermanager/
                ├── model/
                │   ├── Character.java
                │   ├── CharacterManager.java
                │   └── CharacterType.java
                └── view/
                    ├── AppTheme.java
                    ├── CharacterFormPanel.java
                    └── MainWindow.java
```
# Identitas Mahasiswa 

- Nama Lengkap:JERRY LIM
- NIM:253303621237

- Google Docs — TP3 Bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1QCCENsT26y548l06515b_NNMhOVXbDBsuPcFhBB3kfo/edit?usp=sharing)

- Google Docs — TP5 Bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1U4AAVVxghHRqwvg9p-WrIZhaKMxz98BZm47wv41bs3c/edit?usp=sharing)

- Google Docs — TP8 Bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1lkHuX0GrZKFleA6RWSVx6Ncd8AULnxsUxsS6v9YgOO0/edit?usp=sharing)

- Google Docs — TP10 Bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1BN0ADzrpbspCdLpf3GC0eMQ7rpXkaZK-UzuvVE7buAY/edit?usp=sharing)

- Google Docs — TP12 bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1b9nhzCemmz9y30Uf0B_O22DC56GGbE1eh-lrj8qH7Hc/edit?usp=sharing)

- Google Docs — TP14 Bagian D:[Buka dokumen Google Docs](https://docs.google.com/document/d/1EOytc7nY-HM6d2qAgXP2oD-FiTxCfIzZ4Uves9aNHME/edit?usp=sharing)
