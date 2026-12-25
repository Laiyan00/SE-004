# Simulasi Penugasan & Project Kelompok Semester 2 — D4 TRPL

Dokumen ini memberikan gambaran realistis mengenai tugas mingguan, ujian praktik, dan **project kelompok (tugas besar/UAS)** untuk 9 mata kuliah inti Semester 2 (di luar `MKU2400 Agama`) jika saya bertindak sebagai dosen pengampu di program vokasi D4 TRPL.

---

## 1. Gambaran Penugasan & Project per Mata Kuliah

### `RPL24212` — Teknologi Informasi (2T / 0P)
* **Tugas Individu:**
  * Membuat tabel konversi sistem bilangan (biner, oktal, desimal, heksadesimal) dan latihan perhitungan subnetting IPv4 dasar.
  * Esai singkat (1–2 halaman): Analisis perbedaan arsitektur *on-premise* vs *cloud* (IaaS, PaaS, SaaS) untuk studi kasus UMKM.
* **Project Kelompok (3–4 orang):**
  * **Judul:** *Audit & Rekomendasi Infrastruktur TI / Keamanan Informasi*.
  * **Deskripsi:** Memilih satu skenario bisnis (misalnya klinik, kafe, atau sekolah), lalu merancang topologi jaringan dasar (LAN/WAN, router, server, IP addressing) menggunakan Cisco Packet Tracer atau Draw.io, sekaligus menyusun rekomendasi keamanan berbasis **CIA Triad** (autentikasi, backup, dan pencegahan *social engineering*).
  * **Luaran:** Dokumen laporan + diagram topologi + presentasi 10 menit.

---

### `RPL24213` — Struktur Data (0T / 2P)
* **Tugas Praktik Mingguan:**
  * Implementasi manual (tanpa library instan) untuk *Linked List*, *Stack*, *Queue*, *Binary Search*, dan *Sorting* (*Merge/Quick Sort*).
  * Kuis *tracing*: Menghitung kompleksitas **Big-O** dari potongan kode tertentu di atas kertas.
* **Project Kelompok (2–3 orang):**
  * **Judul:** *Aplikasi CLI Berbasis Pemilihan Struktur Data Optimal*.
  * **Contoh Kasus:** Sistem antrean layanan klinik (*Priority Queue* + *Linked List*), fitur *Undo/Redo* editor teks sederhana (*Stack*), atau pencari rute terpendek antar gedung kampus (*Graph* + BFS/DFS/Dijkstra).
  * **Syarat Dosen:** Kode harus bisa didemokan langsung, tidak boleh pakai fungsi *built-in* instan untuk struktur data intinya, dan kelompok wajib menjelaskan alasan pemilihan struktur data beserta analisis Big-O-nya saat sesi tanya jawab (*code defense*).

---

### `RPL24214` — Sistem Operasi (0T / 2P)
* **Tugas Praktik Mingguan:**
  * Lembar kerja terminal Linux: manipulasi file, *pipe* (`|`), `grep`, *redirection*, dan pengaturan hak akses `chmod`/`chown`.
  * Latihan tulis tangan: Gantt Chart perhitungan *waiting time* dan *turnaround time* untuk algoritma FCFS, SJF, dan Round Robin.
* **Project Kelompok (2–3 orang):**
  * **Judul:** *Automasi Administrasi Sistem Linux dengan Bash Script*.
  * **Deskripsi:** Membuat skrip Bash yang dapat berjalan di WSL/VM Linux untuk mengotomasi tugas admin—misalnya sistem *auto-backup* folder penting, pemantauan kapasitas disk/RAM (`df`/`free`), dan pencatatan *log* proses aktif beserta pengaturan hak akses (`chmod`) agar skrip dan file *backup* aman.
  * **Luaran:** File skrip `.sh` di repositori GitHub + video demo eksekusi di terminal + laporan dokumentasi perintah yang dipakai.

---

### `RPL24215` & `RPL24216` — Pemrograman Berbasis Objek (2T / 2P)
* **Tugas Teori & Praktik:**
  * Merancang *Class* dari studi kasus dunia nyata, menerapkan enkapsulasi (`private` + getter/setter bervalidasi), *inheritance*, *interface*, dan polimorfisme.
  * Praktik *exception handling* (`try/catch`) dan pemisahan kode menjadi multi-file yang rapi.
* **Project Kelompok (3–4 orang):**
  * **Judul:** *Aplikasi Kasir / Manajemen Inventaris / Perpustakaan Berbasis OOP*.
  * **Syarat Wajib Dosen:**
    * Minimal memiliki 5–7 *class* yang saling berinteraksi.
    * Wajib menerapkan **4 Pilar OOP** (*Encapsulation, Abstraction, Inheritance, Polymorphism*) secara nyata, bukan dipaksakan.
    * Menggunakan *collection* (`ArrayList`/`List`/`Map`) dan *exception handling* agar program tidak *crash* saat input pengguna salah.
    * Wajib menggunakan **Git/GitHub** dengan pembagian *commit* yang merata antar anggota.

---

### `RPL24217` & `RPL24218` — Pemrograman Berbasis Web I (2T / 2P)
* **Tugas Teori & Praktik:**
  * Membuat halaman HTML5 semantik dengan form lengkap dan validasi.
  * *Slicing* desain antarmuka responsif (mobile & desktop) menggunakan Flexbox dan CSS Grid tanpa *framework* dulu.
  * Latihan manipulasi DOM, *event listener*, dan `fetch()` data dari file `.json` lokal.
* **Project Kelompok (3–4 orang):**
  * **Judul:** *Website Katalog / Portal Informasi / Sistem Reservasi Responsif*.
  * **Syarat Wajib Dosen:**
    * Tampilan rapi di layar HP maupun desktop (*mobile-first*).
    * Struktur folder dan *relative path* konsisten (*case-sensitive*, tidak ada error `404` di tab Network).
    * Interaktif menggunakan JavaScript (filter pencarian, keranjang/form tervalidasi, penyimpanan sementara di `localStorage`).
    * Jika RPS dosen sudah masuk ke sisi server (PHP/MySQL dasar), biasanya ditambah syarat form `POST` sederhana dan sanitasi input dasar untuk mencegah XSS.

---

### `RPL24219` — Analisis dan Perancangan Perangkat Lunak (0T / 2P)
* **Tugas Mingguan:**
  * Membedakan *Functional* vs *Non-Functional Requirements* dari studi kasus wawancara fiktif.
  * Menggambar *Use Case*, *Activity*, *Sequence*, *Class Diagram*, dan *ERD* (sampai normalisasi 3NF).
* **Project Kelompok (3–4 orang):**
  * **Judul:** *Dokumen SRS/SDD Lengkap (Cetak Biru Sistem)*.
  * **Deskripsi:** Kelompok berperan sebagai *System Analyst* yang merancang satu aplikasi (biasanya **satu kasus yang sama** dengan project Web I atau PBO agar hemat tenaga).
  * **Luaran:** Satu paket dokumen PDF berisi spesifikasi kebutuhan, seluruh diagram UML yang **saling konsisten** (nama aktor, fungsi, dan tabel tidak boleh bertentangan), ERD 3NF, serta *wireframe* (Figma/Balsamiq/Excalidraw).

---

### `RPL24220` — Metode dan Model Pengembangan Perangkat Lunak (2T / 0P)
* **Tugas Individu / Diskusi:**
  * Studi kasus analisis perbandingan: kapan harus memakai *Waterfall* vs *Spiral* vs *Agile (Scrum/Kanban)* pada proyek nyata.
  * Simulasi penulisan *User Story* dan penentuan prioritas fitur menggunakan metode **MoSCoW**.
* **Project Kelompok (3–4 orang):**
  * **Judul:** *Simulasi Manajemen Proyek Perangkat Lunak (Scrum / Kanban)*.
  * **Deskripsi:** Tidak selalu membuat aplikasi baru dari nol; sering kali dosen menilai **proses kerjanya** selama mengerjakan proyek Web I atau PBO.
  * **Luaran:** Papan Kanban aktif (Trello / GitHub Projects / Jira) berisi *Product Backlog* dan *Sprint Backlog*, bukti riwayat *commit* Git yang rapi per anggota, catatan *Sprint Review/Retrospective*, serta laporan skenario pengujian (*black-box testing* tabel uji).

---

## 2. Pola "Project Terintegrasi" yang Sering Terjadi di Kampus Vokasi

Di politeknik (seperti TRPL), dosen-dosen sering menyelaraskan tugas besar agar mahasiswa tidak kewalahan mengerjakan 9 aplikasi berbeda. Satu **ide aplikasi kelompok** yang sama biasanya dipakai lintas 4 mata kuliah sekaligus:

1. **APPL (`RPL24219`):** Kamu merancang dokumen kebutuhan, diagram UML, ERD, dan *wireframe*-nya.
2. **MMPL (`RPL24220`):** Kamu mengelola pengerjaan tim menggunakan Trello/GitHub Projects dan disiplin *commit* Git.
3. **PBO (`RPL24215/16`):** Kamu membuat versi *logic/console* atau *desktop* aplikasinya dengan struktur *class* yang rapi.
4. **Web I (`RPL24217/18`):** Kamu membuat antarmuka website responsif dan interaktif untuk aplikasi tersebut.

---

## 3. Tips Bertahan di Project Kelompok Semester 2

* **Pegang peran teknis sejak awal:** Karena kamu sudah terbiasa dengan struktur folder web dan Git di VS Code, kamu bisa mengambil peran *Frontend/UI* atau *Git Maintainer* di tim.
* **Atur kesepakatan Git sejak hari pertama:** Sepakati aturan penamaan *branch* dan pesan *commit* (`feat:`, `fix:`, `docs:`) agar dosen melihat kontribusi seluruh anggota secara transparan.
* **Simpan bukti proses:** Selalu *screenshot* papan Kanban, sketsa awal diagram, dan hasil uji *testing* karena di mata kuliah rekayasa (APPL & MMPL), **proses dan konsistensi dokumen** sama pentingnya dengan hasil akhir aplikasi.