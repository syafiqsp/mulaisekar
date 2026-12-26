# SeKar · halaman link di bio

Halaman untuk link di bio Instagram @mulaisekar.id, di-hosting gratis dengan GitHub Pages.

## Menambah lowongan
Edit `lowongan.json` langsung di GitHub (ikon pensil), tambahkan satu objek per lowongan yang sudah lolos SOP verifikasi:

```json
{
  "kategori": "Agro",
  "posisi": "Asisten Agronomis",
  "instansi": "PT Nama Resmi",
  "lokasi": "Magelang, Jawa Tengah",
  "tenggat": "2027-01-31",
  "link_resmi": "https://situs-resmi-instansi/karier",
  "sumber": "Situs karier resmi",
  "diverifikasi": "2026-12-12"
}
```

- `kategori`: Agro, Hayati, NGO, atau Magang
- `tenggat`: lowongan yang lewat tenggat otomatis tidak tampil. Bila tanggalnya tidak jelas, kosongkan ("") dan isi `tayang`
- `tayang`: tanggal postingan tayang. Dipakai bila `tenggat` kosong: halaman menulis "Info Lengkap di Laman Resmi" dan lowongan hilang sendiri setelah 1 bulan
- `label_tombol` (opsional): teks tombol bila bukan "Daftar di situs resmi"
- `link_resmi` harus diawali https://

Simpan dengan "Commit changes". Halaman diperbarui dalam 1–2 menit.
