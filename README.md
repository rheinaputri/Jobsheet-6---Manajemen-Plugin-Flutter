# Jobsheet 6

## 1. Membuat proyek
![Tampilan Project Flutter](img/1.png)

## 2. Menambahkan Plugin
Buka web pubdev, lalu ketik auto size text
![Tampilan Project Flutter](img/2.png)
- auto_size_text adalah package Flutter yang digunakan agar ukuran teks otomatis menyesuaikan lebar atau tinggi wadahnya (container).

![Tampilan Project Flutter](img/3.png)
![Tampilan Project Flutter](img/4.png)
![Tampilan Project Flutter](img/5.png)


## 3. Membuat file : red_text_widget.dart di lib
![Tampilan Project Flutter](img/6.png)

- File red_text_widget.dart dibuat supaya widget custom bernama RedTextWidget, yang nanti bisa menampilkan teks berwarna merah (dan bisa dikembangkan lagi pakai AutoSizeText, misalnya agar teksnya menyesuaikan ukuran otomatis).

## 4: Tambah Widget AutoSizeText
![Tampilan Project Flutter](img/7.png)
- text → isi teks yang mau ditampilkan (biasanya dikirim lewat parameter widget).
- style → mengatur warna teks merah dan ukuran awal font 14.
- maxLines: 2 → teks hanya boleh tampil maksimal 2 baris.
- overflow: TextOverflow.ellipsis → kalau masih kepanjangan, tampilkan tanda ….

## 5: Buat Variabel text dan parameter di constructor
![Tampilan Project Flutter](img/8.png)
- Widget butuh tempat untuk menyimpan data yang dikirim dari luar.Supaya widget bisa digunakan ulang dengan nilai berbeda.
- RedTextWidget bisa menerima teks dari luar (tidak statis). Widget jadi reusable (bisa digunakan ulang) untuk berbagai teks berbeda.
- Tidak perlu menulis ulang style merah setiap kali ingin menampilkan teks merah.

## 6: Tambahkan widget di main.dart
![Tampilan Project Flutter](img/9.png)
Kenapa ada 2 Container?
- Karena masing-masing Container digunakan untuk membedakan area tampilan dari dua widget teks tersebut.

- Container atas untuk menampilkan teks menggunakan widget kustom (RedTextWidget),yang mungkin sudah dibuat agar teksnya berwarna merah,
- Container bawah untuk menampilkan teks langsung dengan widget bawaan Flutter (Text), tanpa gaya tambahan khusus.

## Pertanyaan : Jelaskan maksud dari tiap parameter yang ada di dalam plugin auto_size_text berdasarkan tautan pada dokumentasi ini !

- text → isi teks yang ingin ditampilkan.
- style → mengatur warna, ukuran, dan gaya huruf.
- minFontSize → batas ukuran huruf paling kecil saat teks mengecil otomatis.
- maxFontSize → batas ukuran huruf paling besar yang diizinkan.
- maxLines → jumlah maksimal baris teks yang boleh ditampilkan.
- overflow → menentukan apa yang terjadi kalau teks terlalu panjang (misalnya ellipsis akan menampilkan tanda “…`).
- stepGranularity → menentukan seberapa halus perubahan ukuran huruf saat menyesuaikan ruang.
- presetFontSizes → daftar ukuran huruf yang boleh dipakai.
- group → membuat beberapa AutoSizeText punya ukuran teks yang sama otomatis.
- textAlign → mengatur posisi teks (kiri, kanan, tengah, atau rata).
- softWrap → menentukan apakah teks boleh turun ke baris baru atau tidak.
- overflowReplacement → widget pengganti kalau teks tetap tidak muat dalam ruang yang tersedia.


