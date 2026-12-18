# Deskripsi TP8
TP8 merupakan pengembangan lanjutan dari proyek Character Manager dengan menerapkan konsep Graphical User Interface (GUI) menggunakan Java Swing. Program menampilkan daftar karakter secara dinamis melalui jendela aplikasi serta menyediakan informasi jumlah karakter dan rata-rata level.

## Part A — GUI Character Manager
Fitur yang dikembangkan:

Membuat jendela aplikasi menggunakan JFrame.
Menampilkan judul aplikasi Character Manager.
Menampilkan daftar karakter menggunakan JLabel.
Menggunakan JPanel untuk mengatur tata letak komponen.
Menggunakan JScrollPane agar daftar karakter dapat digulir.
Menampilkan data karakter secara dinamis menggunakan perulangan.
Menjalankan GUI menggunakan SwingUtilities.invokeLater().
Part B — Penambahan Karakter dan Statistik
Program menampilkan enam karakter:

Aragorn — WARRIOR
Merlin — MAGE
Legolas — ARCHER
Luna — HEALER
Thor — WARRIOR
Gandalf — MAGE
Dua karakter baru yang ditambahkan adalah:

Thor: Karakter bertipe WARRIOR dengan level 6.
Gandalf: Karakter bertipe MAGE dengan level 7.
### Daftar Karakter Baru & Alasan Pemilihan

1. **Thor (Tipe: `WARRIOR` | Level: `6`)**
   * **Alasan Pemilihan:** Tipe `WARRIOR` dipilih karena karakter Thor identik dengan pertarungan jarak dekat dan kekuatan fisik yang dominan. Level `6` diberikan sebagai representasi karakter petarung yang sudah berpengalaman, sekaligus untuk menguji perubahan perhitungan rata-rata level saat karakter dengan level menengah-atas ditambahkan ke dalam daftar.

2. **Gandalf (Tipe: `MAGE` | Level: `7`)**
   * **Alasan Pemilihan:** Tipe `MAGE` dipilih karena karakter Gandalf berperan sebagai penyihir dengan kemampuan serangan jarak jauh berbasis sihir. Level `7` ditetapkan untuk merepresentasikan tingkat penguasaan sihir yang tinggi serta memvariasikan rentang data numerik pada pengujian statistik rata-rata level di `MainWindow`.
Program juga menampilkan jumlah seluruh karakter dan rata-rata level karakter secara otomatis.

### Screenshot Output TP8
Screenshot 1 
![Screenshot TP8 5 Karakter]
<img width="529" height="391" alt="image" src="https://github.com/user-attachments/assets/231bf23f-fb80-45f9-865e-ce776931ec0d" />


Screenshot 2
(![alt text](image-1.png))
<img width="960" height="540" alt="Screenshot 2026-12-18 131718" src="https://github.com/user-attachments/assets/d52b99f1-a31b-40a0-bb20-854681bd864b" />


Kedua screenshot memperlihatkan perubahan jumlah karakter dan statistik rata-rata level setelah penambahan karakter.

#### Alur Program dan Konsep MVC
Alur program dimulai dari Main.java yang membuat data karakter dan mengirimkannya kepada CharacterManager untuk dikelola. Selanjutnya, MainWindow menerima daftar karakter tersebut dan menampilkannya menggunakan komponen Java Swing. CharacterManager berperan sebagai bagian dari  Model yang mengelola data karakter, sedangkan MainWindow berperan sebagai View yang bertanggung jawab menampilkan informasi kepada pengguna. Dengan demikian, pengelolaan data dan tampilan program dipisahkan agar struktur aplikasi lebih terorganisasi.

##### Link Google Docs TP8 — Bagian D
https://docs.google.com/document/d/11Oy82w5c50I1uu7vx7Kujs9Vy62RqAsyqo7NkW_po4Q/edit?usp=sharing
