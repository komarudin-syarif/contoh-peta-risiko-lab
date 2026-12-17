# 1. Aset dan ancamannya

Sistem yang dinilai: lab komputer TKJ (24 PC siswa, 1 PC guru, 1 printer jaringan, 1 titik akses Wi-Fi).
Sumber: pengamatan 2 kali jam pelajaran dan wawancara 20 menit dengan kepala lab, atas izin kepala lab.
Batas: tidak ada pemindaian jaringan, tidak mencoba kata sandi, tidak membuka berkas orang lain.

| No | Aset | Ancaman | Kerentanan yang teramati | C | I | A |
|---|---|---|---|---|---|---|
| A1 | PC guru (PC-GURU) berisi rekap nilai | Siswa membuka atau mengubah nilai | Akun Windows tanpa kata sandi; layar tidak terkunci saat guru keluar | T | T | S |
| A2 | Wi-Fi lab (AP-LAB) | Orang luar memakai jaringan lab | Kata sandi Wi-Fi ditulis di papan tulis sejak awal semester | S | R | S |
| A3 | Folder bersama tugas | Tugas terhapus atau ditimpa | Semua akun siswa bisa menulis dan menghapus di semua folder | R | T | T |
| A4 | 24 PC siswa | Malware dari flashdisk | Autorun tidak dimatikan; antivirus tidak diperbarui sejak Agustus | R | S | T |
| A5 | Printer jaringan | Cetakan dokumen guru terbaca siswa | Printer di meja depan, hasil cetak dibiarkan menumpuk | S | R | R |
| A6 | Cadangan rekap nilai | Nilai hilang bila PC guru rusak | Tidak ada cadangan; satu-satunya salinan di PC-GURU | R | R | T |

Keterangan: C = kerahasiaan, I = integritas, A = ketersediaan. T = tinggi, S = sedang, R = rendah.
Dampak dinilai dari pertanyaan kepala lab: "Apa akibatnya kalau ini bocor / berubah / tidak bisa dipakai?"
