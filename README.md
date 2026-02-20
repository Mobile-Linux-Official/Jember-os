🐧 Jember OS - Restore Alpine Linux (proot-distro)

Panduan ini menjelaskan cara restore file backup "alpine.tar.gz" ke dalam environment Termux menggunakan proot-distro.

---

📦 Persyaratan

Pastikan sudah menginstall:

- Termux (disarankan dari F-Droid)
- Paket dasar:

pkg update && pkg upgrade -y
pkg install proot-distro tar -y

---

📁 Struktur File

Pastikan kamu punya file backup:

jember.tar.gz

Contoh lokasi:

/sdcard/Download/jember.tar.gz

---

🚀 Langkah Restore

1. Install Alpine (kosong)

proot-distro restore jember.tar.gz

---

2. Masuk ke Alpine

proot-distro login alpine

--

Lalu jalankan:

proot-distro login alpine -- tar -xzf /sdcard/Download/jember.tar.gz -C /

---

5. Masuk kembali

proot-distro login alpine

---

✅ Verifikasi

Cek apakah restore berhasil:

ls

Atau jalankan:pp

cat /etc/os-release

---

🔧 Tips Tambahan

Auto masuk Alpine

Tambahkan ke ".bashrc":

echo "proot-distro login alpine" >> ~/.bashrc

---

Backup ulang

Untuk membuat backup:

proot-distro login alpine -- tar -czf jember.tar.gz /

---

⚠️ Catatan Penting

- Jangan restore saat masih login di Alpine
- Pastikan path file benar ("/sdcard/...")
- Gunakan storage permission:

termux-setup-storage

---

🎯 Kesimpulan

Dengan metode ini kamu bisa:

- Restore OS custom (contoh: Jember OS)
- Backup & deploy dengan cepat
- Membuat sistem portable di Termux

---

😎 Credits

- Termux
- proot-distro
- Alpine Linux

---

🔥 Selamat! Sekarang kamu punya sistem Linux portable di Android.
