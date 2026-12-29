# security-research-notes

Catatan riset dan checklist keamanan aplikasi web, API, dan business-logic flaws. Materi ini ditujukan untuk pengujian yang berizin dan responsible disclosure.

## Tujuan

- Mendokumentasikan pola kerentanan dan cara validasi yang aman.
- Menyediakan checklist praktis sebelum, selama, dan setelah pengujian.
- Membantu menyusun laporan yang jelas, dapat direproduksi, dan berfokus pada dampak.

## Checklist: Persiapan

- [ ] Baca cakupan (scope), aset yang diizinkan, dan aset yang dilarang.
- [ ] Catat aturan pengujian, batas rate, dan kanal pelaporan resmi.
- [ ] Siapkan akun uji dengan peran berbeda bila program mengizinkan.
- [ ] Tentukan data uji yang aman dan hindari data pengguna nyata.

## Checklist: Autentikasi dan Sesi

- [ ] Periksa alur login, logout, reset kata sandi, dan verifikasi email.
- [ ] Uji kedaluwarsa sesi dan invalidasi token setelah logout/perubahan kata sandi.
- [ ] Periksa perlindungan brute force dan respons yang membocorkan keberadaan akun.
- [ ] Pastikan cookie sesi memakai atribut keamanan yang sesuai.

## Checklist: Otorisasi dan API

- [ ] Uji akses horizontal: pengguna A tidak dapat mengakses objek milik pengguna B.
- [ ] Uji akses vertikal: peran rendah tidak dapat memakai fungsi peran tinggi.
- [ ] Periksa setiap endpoint API untuk autentikasi dan otorisasi di sisi server.
- [ ] Periksa field berlebih pada respons dan parameter yang dapat diubah klien.
- [ ] Uji mass assignment pada pembuatan dan pembaruan objek.

## Checklist: Business Logic

- [ ] Petakan alur utama: pendaftaran, pembayaran, kupon, refund, dan persetujuan.
- [ ] Uji pengulangan langkah, lompatan tahap, dan pengiriman permintaan paralel.
- [ ] Periksa nilai negatif, nol, pecahan, dan batas maksimum/minimum.
- [ ] Uji penggunaan ulang kupon, token, atau manfaat satu kali pakai.
- [ ] Pastikan perubahan status hanya terjadi melalui transisi yang sah.

## Checklist: Input dan Output

- [ ] Validasi tipe, panjang, dan format input di sisi server.
- [ ] Periksa encoding output untuk konteks HTML, atribut, dan JavaScript.
- [ ] Uji unggahan berkas: tipe, ukuran, nama, dan lokasi penyimpanan.
- [ ] Periksa redirect terbuka dan URL yang dikendalikan pengguna.

## Checklist: Pelaporan

- [ ] Tulis judul yang spesifik: jenis kerentanan, lokasi, dan dampak.
- [ ] Sertakan prasyarat, langkah reproduksi, dan hasil yang diharapkan vs aktual.
- [ ] Lampirkan bukti minimal yang aman tanpa data sensitif pihak lain.
- [ ] Jelaskan dampak bisnis/teknis dan usulan perbaikan yang praktis.
- [ ] Laporkan melalui kanal resmi dan hormati embargo disclosure.

## Etika Pengujian

- Hanya menguji aset dalam cakupan dan dengan izin yang jelas.
- Berhenti dan laporkan bila menemukan data sensitif di luar kebutuhan pembuktian.
- Jangan melakukan denial of service, spam, atau perubahan data yang merusak.

## Lisensi

MIT — lihat berkas [LICENSE](LICENSE).
