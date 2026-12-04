TP10 / AP13 — Character Manager Sprint #4
# Theme Application
Pada Sprint #4, aplikasi Character Manager dikembangkan menggunakan AppTheme.java untuk mengatur warna, font, dan border secara terpusat.

Warna kartu karakter dibedakan berdasarkan role, yaitu Warrior, Mage, Archer, dan Healer. Karakter dengan level 5 atau lebih ditampilkan menggunakan tulisan berwarna emas dan tebal.

## Additional Component Properties
Dua properti tambahan yang diterapkan:

ToolTipText: Menampilkan informasi nama, role, dan level karakter ketika kursor diarahkan ke kartu karakter.
setEnabled(): Mengatur status kartu karakter. Karakter level 1 dibuat nonaktif, sedangkan karakter dengan level selain 1 tetap aktif.
### Before and After Screenshots
C. Before and After Screenshots
before (![alt text](<../../../../Screenshot 2026-12-04 152911.png>))

After  (![alt text](<../../../../Screenshot 2026-12-04 153137.png>))

#### Alasan Penggunaan AppTheme
Warna dan font diletakkan di dalam AppTheme agar pengaturan tampilan aplikasi terpusat. Dengan demikian, perubahan warna atau font dapat dilakukan tanpa mengubah banyak bagian kode pada MainWindow. Selain itu, pemisahan ini membuat kode lebih rapi dan mudah dipelihara. Character tetap berfokus pada data karakter, bukan pengaturan tampilan antarmuka.

##### Google Docs Analysis
Link analisis MVC TP10: https://docs.google.com/document/d/1T1KHMk4myne4Tzwl3M9aCEUVkKMdojUWbj3zKUaZ6WU/edit?usp=sharing