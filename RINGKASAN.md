# Ringkasan Tugas Website Selaras Coffee

Saya membuat website one page untuk UMKM Selaras Coffee menggunakan Bootstrap 5. Halaman disusun satu kolom dari atas ke bawah: navbar, hero, alert promo, tiga card produk, form kontak, dan footer, ditambah dua modal. Agar tidak terlihat seperti template bawaan, saya menambahkan custom CSS berisi variabel warna espresso, krem, sage, dan karamel, serta font Playfair Display untuk judul. Gambar hero dan kemasan produk saya buat sebagai file SVG lokal.

Masalah pertama, navbar yang fixed menutupi bagian atas hero dan judul section saat menu diklik. Solusinya adalah menambah padding atas pada hero dan scroll-padding-top pada html. Masalah kedua, tiga tombol Detail awalnya membutuhkan tiga modal terpisah sehingga kodenya panjang dan berulang. Saya menggantinya dengan satu modal yang isinya diisi JavaScript dari atribut data-* tombol melalui event show.bs.modal. Masalah ketiga, form bisa terkirim walau kosong. Saya memakai novalidate, checkValidity(), dan class was-validated agar pesan kesalahan Bootstrap muncul, lalu menampilkan alert sukses setelah data valid. Masalah keempat, gambar dari internet berisiko tidak muncul saat presentasi tanpa koneksi, sehingga saya memakai gambar lokal.

Hasilnya, layout tampil rapi di desktop maupun mobile dan semua komponen wajib terpenuhi.
