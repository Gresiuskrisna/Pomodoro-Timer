# Pomodoro Timer

Aplikasi pomodoro yang bersih dan ringan. Satu file HTML, tanpa internet, dan semua data tersimpan di HP kamu sendiri.

Putar jam untuk atur menit, tekan **Mulai**, lalu fokus.

## Fitur

**Timer**
- Putaran timer yang bisa digeser untuk mengatur menit
- 5 ritme siap pakai (Klasik, Ringan, Dalam, 52/17, Maraton) atau atur sendiri
- Istirahat dan fokus bisa mulai otomatis
- Tambah 1 atau 5 menit, ulangi sesi, lewati sesi, dan batalkan kalau salah pencet
- Layar fokus tanpa gangguan
- Waktu dihitung dari jam asli, jadi tetap akurat walau kamu pindah ke aplikasi lain

**Tugas**
- Label, catatan, dan perkiraan jumlah pomodoro
- Geser untuk mengurutkan
- Perkiraan jam tugas beres

**Statistik**
- Grafik hari, minggu, dan bulan
- Hari beruntun, rekor, dan total waktu fokus
- Target harian dan peta aktivitas 17 minggu
- Waktu per label dan riwayat sesi

**Suara dan tampilan**
- 5 nada alarm, volume, jumlah ulang, dan getar
- Suara latar: hujan, ombak, angin, api unggun, derau cokelat, derau putih
- Tema terang, gelap, hitam pekat, atau ikuti HP
- 5 pilihan warna fokus
- Layar tetap nyala saat fokus

**Data**
- Cadangkan dan pulihkan lewat teks atau file
- Tidak ada akun, tidak ada pelacakan

## Pasang di HP

1. Buka halaman **Releases** di repo ini.
2. Unduh file `.apk` terbaru.
3. Buka file itu dan izinkan pemasangan dari browser kalau diminta.
4. Saat pertama kali menekan **Mulai**, izinkan notifikasi.

## Catatan soal alarm

Hitungan waktu selalu akurat. Tapi bunyi alarm saat aplikasi sudah ditutup dari layar bergantung pada cara APK dibuat:

- **APK Capacitor** (dibuat lewat GitHub Actions) menjadwalkan alarm lewat sistem Android, jadi tetap bunyi.
- **Pembungkus web biasa** tidak bisa menjamin itu. Alarm baru bunyi saat aplikasi dibuka lagi.

Cek di **Setelan → Saat aplikasi ditutup → Coba alarm 10 detik**, lalu langsung pindah ke aplikasi lain.

Di Xiaomi, Oppo, dan Vivo, matikan penghemat baterai untuk aplikasi ini supaya alarm tidak telat.

## Jalankan di browser

Buka `pomodoro.html` di browser. Tidak perlu server atau instalasi apa pun.

## Teknologi

HTML, CSS, dan JavaScript murni. Tidak memakai framework dan tidak memuat apa pun dari internet. Versi Android dibungkus dengan [Capacitor](https://capacitorjs.com).

## Privasi

Semua data (tugas, riwayat, setelan) disimpan di perangkat kamu dan tidak dikirim ke mana pun.
