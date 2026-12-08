# SINERGI Prototype V3.2 — Jadwal Peminjaman per Barang

Revisi berdasarkan Use Case Scenario, Activity Diagram, dan Sequence Diagram yang disertakan pada permintaan. Desain, katalog barang, navigasi responsif, dan identitas visual versi sebelumnya dipertahankan. Tidak memerlukan npm atau CDN.

## Jalankan
1. Ekstrak ZIP seluruhnya, jangan membuka HTML di dalam ZIP.
2. Buka folder `SINERGI Prototype` di VS Code, lalu klik kanan `index.html` → Open with Live Server.
3. Alternatif Windows: jalankan `run.bat`. Atau dari terminal folder proyek jalankan `python -m http.server 8000` dan buka `http://localhost:8000/index.html`.

## F.5 Peminjaman Inventaris
M02 Identitas & Surat → M03 Barang & Tanggal → M04 Review & Kirim → M05 Hasil.
- Identitas, surat permohonan peminjaman, barang, tanggal mulai peminjaman dan batas pengembalian setiap barang wajib lengkap. Tanggal pengajuan berbeda dan dicatat otomatis saat Kirim.
- Surat PDF, JPG/JPEG, PNG, maksimal 1 MB (aturan prototipe V2 yang dipertahankan, bukan ketentuan eksplisit laporan). File kosong dan format yang tidak didukung ditolak. Nama dan ukuran lampiran ditampilkan; tersedia ganti/hapus file.
- Pada review, data dan lampiran dapat diperiksa dan diubah sebelum menekan Kirim.
- Skenario berhasil: simpan pengajuan mock, tampilkan pesan sukses dan ID peminjaman; status Diajukan.
- Skenario gagal: tidak membuat transaksi baru; tampilkan pesan kegagalan dan tombol Coba lagi yang kembali ke formulir tanpa membuang draft.
- Untuk uji berhasil/gagal, gunakan Opsi Demo di header. Pilihan F.5 bertahan sampai diubah. Identitas contoh opsional.

### Pesan sistem F.5
Berhasil: “Formulir peminjaman berhasil dikirim dan tersimpan. Harap menunggu informasi lebih lanjut dari email HMJ TI.”

Gagal: “Terjadi kesalahan dalam mengirim dan menyimpan formulir peminjaman. Silakan coba kembali.”

## F.6 Pengembalian Inventaris
M06 Periksa ID Peminjaman → M07 Formulir Status & Bukti → M09 Review & Kirim → M10 Hasil. M08 hanya URL kompatibilitas lama.

| Status yang dipilih mahasiswa | Kelengkapan | Reaksi sistem setelah Kirim |
|---|---|---|
| Dikembalikan | Foto bukti penyerahan | Simpan data, bandingkan tanggal pengembalian dengan batas kembali; tampilkan konfirmasi pengembalian atau pendendaan |
| Rusak | Foto bukti kerusakan dan keterangan | Simpan data; tampilkan konfirmasi ganti rugi kerusakan |
| Hilang | Tidak perlu foto/keterangan | Simpan data; tampilkan konfirmasi ganti rugi kehilangan |

Pemilihan status dilakukan **sebelum** bukti. Mahasiswa tidak lagi memilih tepat waktu atau terlambat. Prototipe menggunakan tanggal lokal saat tombol Kirim diproses sebagai tanggal pengembalian untuk status Dikembalikan; batas kembali diambil dari transaksi per barang. Jika tanggal pengembalian <= batas kembali, hasil tepat waktu; jika lebih besar, terlambat. Barang rusak dan hilang mengikuti cabang ganti rugi, bukan pemeriksaan waktu. Nominal denda, penetapan denda dan pembayaran berada di luar ruang lingkup UI mahasiswa. Admin HMJ TI menyampaikan informasi denda melalui email secara terpisah; prototipe tidak mengirim email sungguhan.

Barang sejenis tetap dikelola per unit. Bukti dan keterangan unit lain tidak terpengaruh jika satu unit diedit. Mengganti status yang sudah memiliki lampiran/keterangan meminta konfirmasi; menghapus foto tidak menghapus status atau keterangan. Review tidak menampilkan kesimpulan waktu sebelum submit.

### Pesan sistem F.6
- Tepat waktu: “Barang telah dikembalikan tepat waktu. Bukti penyerahan berhasil disimpan. Terima kasih telah mengembalikan barang sesuai batas waktu.”
- Terlambat: “Barang dikembalikan melewati batas waktu. Bukti penyerahan berhasil disimpan. Informasi mengenai denda dan tindak lanjut akan disampaikan oleh admin HMJ TI melalui email. Harap periksa email Anda secara berkala.”
- Hilang: “Barang dilaporkan hilang. Informasi kehilangan telah tersimpan. Harap menunggu informasi lebih lanjut dari HMJ TI terkait ganti rugi.”
- Rusak: “Barang dilaporkan rusak. Bukti dan keterangan kerusakan telah tersimpan. Harap menunggu informasi lebih lanjut dari HMJ TI terkait ganti rugi.”

## Catatan konsistensi laporan
- Tambahkan langkah mengunggah surat peminjaman sebelum Kirim pada skenario F.5 (normal dan alternatif), activity diagram, dan sequence diagram. Surat sudah ada di V2; V3 memperjelas copy dan validasinya.
- Samakan istilah status menjadi Dikembalikan, Rusak, Hilang. Sequence diagram lama menulis Dikumpulkan; skenario dan activity memakai Dikembalikan.
- Ubah “konfirmasi peminjaman” pada akhir pengembalian tepat waktu menjadi “konfirmasi pengembalian”.
- Untuk mencegah simpan tidak disengaja dan mempertahankan satu transaksi multiunit, V3 mempertahankan Review & Kirim untuk ketiga cabang. Pada laporan cabang hilang/rusak seolah menyimpan segera setelah status/keterangan; tambahkan langkah Kirim pada kedua cabang bila UI V3 dijadikan acuan akhir.
- Pencarian ID, review, pemilihan per unit, dan Menunggu validasi admin merupakan fitur pendukung dari V2, bukan tahap eksplisit pada gambar laporan. Tidak ada portal admin.

## Cara mencoba skenario F.6
Gunakan ID `PJM-2026-004` (3 unit HDMI, batas 5 Desember 2026) untuk status campuran atau keterlambatan setelah tanggal tersebut; `PJM-2026-013` (batas 9 Desember 2026) untuk tepat waktu bila tanggal perangkat belum melewati batas itu. Untuk contoh tepat waktu kapan saja, buat pinjaman baru dengan batas hari ini atau lebih jauh, lalu gunakan ID hasil pengajuan (integrasi demo). Transaksi demo yang baru berstatus Diajukan tetap bisa digunakan untuk simulasi pengembalian; ini bukan bukti persetujuan admin. Gunakan gambar contoh di folder `contoh-file`.

## Batas prototipe
Proyek ini frontend saja: data dan metadata lampiran disimpan pada sessionStorage, bukan database/server. Tidak ada upload isi berkas ke server, pengiriman email, autentikasi atau penghitungan nominal denda. Tanggal lokal perangkat menggantikan tanggal serah terverifikasi untuk demo; produksi harus memakai waktu/validasi dari backend. Gunakan data fiktif. Data satu sesi tab dapat hilang saat tab ditutup. Draft lama dipetakan ke tiga status baru; hasil lama tidak dihitung ulang. Untuk demo bersih, buka sesi baru atau hapus sessionStorage `sinergi-mahasiswa-v3`.

## Pengujian
`python tests/revisi_v3.py` (memerlukan Python Playwright dan Chromium; sesuaikan CHROMIUM_PATH bila perlu). Pengujian menggunakan Chromium dengan aset lokal disisipkan dan snapshot state antarlayar karena HTTP localhost diblokir di lingkungan pengujian. Lihat `HASIL-UJI-V3.2.txt` untuk uji terbaru; `HASIL-UJI-V3.txt` adalah catatan historis. Arsip V2 hanya referensi historis, tidak dijalankan sebagai pengujian V3.

## Perubahan V3.1
Pesan pengembalian terlambat secara eksplisit mengarahkan mahasiswa menunggu email dari admin HMJ TI. Untuk demo pada 8 Desember 2026, ID PJM-2026-004 (3 kabel HDMI; batas 5 Desember 2026) menghasilkan status terlambat setelah semua unit dikembalikan dengan bukti. Hasil uji V3 dalam arsip adalah historis; V3.1 hanya mengubah pesan dan dokumentasi.

## Perubahan V3.2
- Pada M03, setelah menambahkan barang, pilih **Tanggal peminjaman** dan **Batas pengembalian** pada kartu barang. Keduanya wajib. Tanggal peminjaman minimal hari pengajuan; batas pengembalian minimal tanggal peminjaman. Peminjaman pada hari yang sama diperbolehkan.
- Contoh pada 8 Desember 2026: HDMI dipinjam 11–15 Desember, proyektor 12–18 Desember. Keduanya dapat diajukan sekaligus, dengan jadwal masing-masing dan satu ID pengajuan. Seluruh unit dalam satu jenis barang berbagi jadwal yang sama.
- Jika tanggal mulai diubah sehingga melebihi batas pengembalian, tampilkan kesalahan dan minta mahasiswa memperbaiki tanggal. Pilihan tidak dihapus diam-diam. Jika jumlah barang dikurangi menjadi nol, jadwal barang tersebut ikut dihapus.
- Jadwal disimpan secara terpisah dari tanggal pengajuan, ditampilkan pada review, hasil pengajuan, pencarian ID, formulir pengembalian, review pengembalian dan hasil. Tanggal pengembalian aktual tetap tanggal saat Kirim untuk barang yang dikembalikan.
- Jika kedua barang dalam contoh dikembalikan pada 16 Desember, HDMI terlambat dan proyektor tepat waktu. Konfirmasi pendendaan tetap mengarahkan mahasiswa menunggu email admin; tidak ada nominal denda atau pembayaran.
- Draft lama tanpa tanggal mulai harus melengkapi tanggal tersebut. Transaksi dummy historis menggunakan tanggal serah yang sudah tercatat sebagai tanggal mulai; transaksi V3/V3.1 tanpa data tanggal mulai menampilkan Tidak tercatat.
- Cakupan tetap prototipe mahasiswa: tidak memeriksa bentrok jadwal atau reservasi stok antartransaksi, tidak memvalidasi tanggal serah nyata/persetujuan admin, dan satu pengajuan pengembalian menutup seluruh transaksi sebagaimana versi sebelumnya.
- Tambahkan pada F.5 dalam laporan: mahasiswa menentukan jumlah, tanggal peminjaman, dan batas pengembalian setiap barang. Sistem memvalidasi tanggal dan menyimpan seluruh jadwal saat Kirim.
- Pengujian tambahan: `python tests/calendar.py` dan `python tests/calendar_click.py`.

## V3.3 — Dua kolom tanggal di kartu barang
- Setelah menekan Tambah, kartu menampilkan Jadwal peminjaman dengan Tanggal peminjaman dan Batas pengembalian, masing-masing wajib diisi, dengan keterangan singkat.
- Tanggal pengajuan terpisah, dicatat otomatis dari tanggal lokal saat Kirim. Contoh uji: pengajuan 9 Desember 2026, mulai 10 Desember, kembali 12 Desember.
- Penanda V3.3 di halaman Pilih Barang & Tanggal; URL aset CSS/JS diberi parameter versi untuk menghindari penggunaan cache versi lama.
- Ekstrak ZIP ke folder baru, buka folder itu di VS Code, jalankan index.html dengan Live Server. Tutup server lama dan lakukan Ctrl+F5 jika diperlukan.
- Pengujian menggunakan Chromium dengan aset lokal dan snapshot state antarlayar karena akses HTTP di lingkungan pengujian diblokir. Backend dan email tetap simulasi.
