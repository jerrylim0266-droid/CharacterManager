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
+------------------------------------------------------+
| Character Manager                         9 karakter |
| Karakter: 9       Role: 4                             |
| Rata-rata level: 4.2          Level tertinggi: 8      |
+------------------------------------------+-----------+
| Daftar karakter (JScrollPane)            | Legenda   |
| kartu 1                                  | WARRIOR   |
| kartu 2                                  | MAGE      |
| ...                                      | ARCHER    |
|                                          | HEALER    |
+------------------------------------------+-----------+
| Total: 9 karakter | Siap                       v0.5 |
+------------------------------------------------------+
```

# Screenshot hasil pengujian

Screenshot ukuran awal dan saat jendela dilebarkan berasal dari hasil aplikasi yang sudah dikirim.

![Ukuran awal](images/TP12-ukuran-awal.png)

![Jendela dilebarkan](images/TP12-jendela-dilebarkan.png)

![Jendela dikecilkan sampai scrollbar terlihat](images/TP12-scrollbar-terlihat.png)

# Pengamatan resize

| Kondisi | Prediksi | Hasil Pengamatan |
|---|---|---|
| Ukuran awal | Header, statistik, legenda, dan status terlihat. Daftar dapat digulir jika kartu melebihi viewport. | Aplikasi membuka jendela normal dengan header, statistik, form, daftar kartu, legenda, dan status terlihat. |
| Jendela dilebarkan | Panel `CENTER` mengambil ruang tambahan. Kartu tetap tersusun dalam satu kolom dan area daftar menjadi lebih lebar. | Saat ukuran jendela ditambah, wilayah `CENTER` mengikuti ruang tambahan tanpa mengubah susunan kartu menjadi beberapa kolom. |
| Jendela dikecilkan | Panel `CENTER` menyempit dan scrollbar daftar terlihat. Ukuran minimum menjaga tata letak tetap terbaca. | Saat jendela mendekati ukuran minimum, kartu yang tidak muat dapat diakses melalui scrollbar vertikal `JScrollPane`. |

`JFrame` menggunakan `BorderLayout` sebagai kerangka utama, dengan header di `NORTH`, form di `WEST`, daftar di `CENTER`, legenda di `EAST`, dan status di `SOUTH`. Header merupakan panel bersarang: baris judul menggunakan `BorderLayout`, lalu panel statistik `GridLayout(2, 2)` diletakkan di bawahnya. Daftar satu kolom disusun dalam `GridLayout(0, 1)`, ditempatkan di `NORTH` sebuah panel pembungkus, lalu panel itu dimasukkan ke `JScrollPane`. Legenda memakai `BoxLayout.Y_AXIS`, sedangkan status memakai `BorderLayout` agar teks status berada di sisi kiri dan versi berada di sisi kanan.

Panel statistik dipilih agar empat nilai mempunyai sel berukuran seragam dan mudah dibandingkan dalam bentuk dua baris dan dua kolom. `FlowLayout` ditolak untuk statistik karena lebar tiap label berbeda dan alirannya dapat berpindah baris saat jendela berubah ukuran; `GridLayout` membuat susunan ringkas lebih konsisten.

# Jawaban Bagian D — Analisis Layout TP12

**Mengapa menggunakan `BorderLayout` pada `JFrame`?**  
`BorderLayout` cocok untuk membagi jendela menjadi lima wilayah. Header, form, daftar, legenda, dan status mempunyai peran yang jelas sehingga tidak perlu menghitung koordinat absolut. Setiap wilayah juga dapat menyesuaikan ukuran saat jendela dilebarkan atau dipersempit.

**Mengapa daftar memakai `JScrollPane`?**  
Daftar karakter dapat bertambah. `JScrollPane` menyediakan viewport tetap dan scrollbar vertikal jika tinggi kartu melebihi ruang yang tersedia. Hal ini menjaga ukuran jendela tetap stabil dan membuat semua kartu tetap dapat diakses.

**Mengapa kartu memakai `GridLayout(0, 1)`?**  
Kartu harus tetap tersusun satu kolom. Dengan `GridLayout(0, 1)`, jumlah baris menyesuaikan jumlah kartu secara otomatis, sedangkan jumlah kolom tetap satu.

**Mengapa legenda memakai `BoxLayout.Y_AXIS`?**  
Legenda merupakan daftar role vertikal dengan jarak tetap. `BoxLayout.Y_AXIS` mempertahankan urutan komponen dari atas ke bawah dan `VerticalGlue` mendorong isi ke bagian atas panel.

**Mengapa statistik memakai `GridLayout(2, 2)`?**  
Empat indikator mempunyai makna ringkas yang perlu dibandingkan. `GridLayout(2, 2)` memberi dua baris dan dua kolom berukuran seragam. `GridLayout` lebih konsisten daripada `FlowLayout`, yang dapat memindahkan label ke baris lain sesuai lebar tersedia.

**Perbedaan `GridLayout` dan `BoxLayout`:**  
`GridLayout` membagi ruang menjadi sel grid yang seragam. `BoxLayout` menyusun komponen secara berurutan pada satu sumbu dan memperbolehkan jarak, penggeli, atau komponen memanjang mengikuti aturan layout tersebut.

**Mengapa memanggil `revalidate()` dan `repaint()`?**  
`refreshList()` menghapus kartu lama dan menambahkan kartu baru. `revalidate()` meminta Swing menghitung ulang layout, sedangkan `repaint()` meminta panel digambar ulang dengan isi terbaru.

## Analisis tambahan Bagian D

Penggunaan `setLayout(null)` dan `setBounds` terlihat mudah pada awal pengembangan karena posisi komponen dapat ditentukan satu per satu dalam koordinat piksel. Namun, pendekatan tersebut bermasalah pada aplikasi nyata. Ukuran teks, font, resolusi layar, tampilan tinggi DPI, sistem operasi, serta panjang data dapat membuat posisi tidak sesuai dengan prediksi. Saat jendela diperbesar atau diperkecil, komponen tidak mengikuti perubahan ukuran secara otomatis. Akibatnya, label dapat bertumpuk, terpotong, atau meninggalkan area kosong. Layout Manager menghindari masalah itu dengan menghitung posisi komponen menggunakan aturan dan ukuran komponen. Konsep _preferred size_ sangat penting karena tiap komponen meminta ukuran alami yang paling sesuai bagi isinya. Layout Manager membandingkan preferred size, ukuran minimum, ukuran maksimum, serta ruang jendela yang tersedia, lalu menentukan tata letak yang wajar.

Layout default `JPanel` adalah `FlowLayout`, sedangkan content pane `JFrame` secara umum menggunakan `BorderLayout`. Jika dua komponen ditambahkan melalui `frame.add(a, BorderLayout.CENTER)` lalu `frame.add(b, BorderLayout.CENTER)`, wilayah `CENTER` tidak dapat menampilkan dua komponen secara bersamaan. Komponen kedua akan menggantikan komponen pertama atau salah satu tidak tampil sesuai urutan dan penanganan container. Untuk menampilkan keduanya, program perlu memasukkannya ke panel pembungkus atau memilih kombinasi layout lain. Pada tugas ini, susunan dibuat secara eksplisit agar perilaku container dapat diprediksi.

Lima wilayah `BorderLayout` memiliki perilaku berbeda saat jendela membesar. `NORTH` dan `SOUTH` umumnya mengambil tinggi alami dan lebarnya mengikuti ukuran container. `EAST` dan `WEST` mengambil lebar alami dan tingginya mengikuti ruang tengah. `CENTER` mengambil seluruh sisa ruang, sehingga panel daftar menjadi wilayah yang paling berkembang. Karena itu, daftar karakter ditempatkan di `JScrollPane`. Kartu ditaruh di `NORTH` dari panel pembungkus yang berada di dalam scroll pane agar kartu tidak mencoba membesar secara vertikal untuk mengisi seluruh viewport. Dengan susunan ini, kartu tetap berurutan satu kolom dan isi yang melebihi viewport dapat digulir.

`GridLayout` dan `BoxLayout` digunakan untuk kebutuhan yang berbeda. Statistik empat nilai memakai `GridLayout(2, 2)` karena informasi perlu disusun dalam dua baris dan dua kolom dengan pembagian ruang yang seragam. `FlowLayout` ditolak untuk statistik karena lebar label dapat berbeda dan komponen dapat berpindah baris secara tidak diinginkan saat ruang menyempit. Untuk daftar kartu, `GridLayout(0, 1)` dipakai agar jumlah baris mengikuti jumlah karakter sementara kolom tetap satu. Sementara itu, legenda memakai `BoxLayout.Y_AXIS` karena komponen harus tersusun vertikal mengikuti urutan role. `VerticalStrut` memberi jarak tetap dan `VerticalGlue` menjaga item tetap naik ke atas.

Seluruh kode layout ditempatkan pada package `view` karena layout adalah keputusan presentasi, bukan aturan data atau perilaku domain. `MainWindow` dan `CharacterFormPanel` mengatur komponen Swing, sedangkan `Character` serta `CharacterManager` tetap mengelola nama, role, level, validasi, dan koleksi karakter. Pemisahan ini mempermudah penggantian tampilan. Sebagai contoh, daftar `JLabel` dapat diganti dengan `JTable` pada package `view` untuk menampilkan tabel nama, role, dan level. Model tidak perlu berubah karena View tetap membaca karakter melalui method Model yang tersedia. Pemisahan tersebut mengurangi dampak perubahan karena perbaikan tampilan tidak perlu mengubah aturan bisnis.

Ketika isi kartu berubah setelah jendela ditampilkan, `refreshList()` menghapus kartu lama dan menambah kartu baru. `cardsPanel.revalidate()` meminta Layout Manager menghitung ulang preferred size serta susunan komponen dengan data terbaru. `cardsPanel.repaint()` meminta Swing menggambar ulang tampilan karena perubahan data telah memengaruhi isi komponen. Tanpa `revalidate()`, posisi atau ukuran panel dapat tetap lama meskipun data berubah. Tanpa `repaint()`, tampilan tidak selalu segera memperlihatkan perubahan meskipun layout sudah dihitung. Kedua pemanggilan memberi pembaruan yang konsisten pada daftar karakter.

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
