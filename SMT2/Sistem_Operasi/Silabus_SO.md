# Silabus Mata Kuliah: Pengantar Sistem Operasi (14 Pertemuan)

## Identitas Mata Kuliah
* **Mata Kuliah:** Pengantar Sistem Operasi (PSO)
* **Program Studi:** D4 Teknologi Rekayasa Perangkat Lunak (TRPL), Jurusan Teknik, Politeknik Negeri Madiun
* **Struktur Pertemuan:** 14 Pertemuan Materi Inti (+ 1 Evaluasi Tengah Semester / UTS dan 1 Evaluasi Akhir Semester / UAS)
* **Cakupan:** Arsitektur *kernel*, antarmuka CLI (Linux & Windows), manajemen proses/*thread*, penjadwalan CPU, sinkronisasi & *deadlock*, manajemen memori, sistem berkas & I/O, manajemen izin akses, keamanan & *hardening* OS, virtualisasi/*container*, serta *shell scripting* dasar
* **Catatan:** Dokumen ini disusun sebagai peta kurikulum inti dan panduan belajar mandiri; kode mata kuliah, bobot SKS, serta rubrik penilaian resmi tetap mengacu pada RPS program studi.

---

## Deskripsi Singkat Mata Kuliah
Mata kuliah ini membahas konsep, arsitektur, mekanisme kerja internal, dan praktik pengelolaan sistem operasi modern sebagai penghubung antara perangkat keras (*hardware*) dan perangkat lunak aplikasi (*software*). Mahasiswa mempelajari bagaimana sistem operasi mengatur proses, *thread*, waktu CPU, memori, penyimpanan, akses pengguna, hingga isolasi kontainer dan keamanan sistem, disertai latihan praktis pada lingkungan Windows (CMD/PowerShell) dan Linux (Bash) sebagai fondasi rekayasa perangkat lunak, administrasi *server*, dan keamanan siber.

---

## Capaian Pembelajaran Mata Kuliah (CPMK)
Setelah menyelesaikan 14 pertemuan, mahasiswa diharapkan mampu:
1. **CPMK-1:** Menjelaskan peran, evolusi, arsitektur *kernel*, mekanisme *system call*, dan alur *booting* sistem operasi serta mengoperasikan antarmuka CLI dasar pada Linux dan Windows.
2. **CPMK-2:** Menganalisis siklus hidup proses, *thread*, komunikasi antarproses (IPC), algoritma penjadwalan CPU, serta strategi penanganan sinkronisasi dan *deadlock*.
3. **CPMK-3:** Menghitung dan mengevaluasi skema alokasi memori utama, mekanisme *virtual memory*/*paging*, penggantian halaman (*page replacement*), serta struktur sistem berkas dan I/O.
4. **CPMK-4:** Menerapkan manajemen pengguna, kontrol hak akses (*permissions*/ACL), prinsip *OS hardening*, dan mitigasi dasar ancaman pada tingkat sistem operasi.
5. **CPMK-5:** Membedakan virtualisasi (*hypervisor*) dan *containerization*, serta membuat *shell script* sederhana untuk pemantauan kinerja dan pemecahan masalah (*troubleshooting*) sistem.

---

## Peta Ringkas 14 Pertemuan

| Pertemuan | Blok Tema | Topik Utama | Fokus CPMK |
| :---: | :--- | :--- | :---: |
| 1 | Fondasi & Arsitektur OS | Pengantar, Peran, dan Evolusi Sistem Operasi | CPMK-1 |
| 2 | Fondasi & Arsitektur OS | Struktur OS, *Kernel*, *System Calls*, dan *Booting* | CPMK-1 |
| 3 | Fondasi & Arsitektur OS | Antarmuka CLI, *Shell*, dan Struktur Direktori (Windows & Linux) | CPMK-1 |
| 4 | Proses & Konkurensi | Konsep Proses, PCB, dan Komunikasi Antarproses (IPC) | CPMK-2 |
| 5 | Proses & Konkurensi | *Thread*, *Multithreading*, dan Konkurensi Dasar | CPMK-2 |
| 6 | Proses & Konkurensi | Penjadwalan CPU (*CPU Scheduling*) | CPMK-2 |
| 7 | Proses & Konkurensi | Sinkronisasi Proses, *Race Condition*, dan *Deadlock* | CPMK-2 |
| **UTS** | **Evaluasi** | **Evaluasi Tengah Semester (Materi Pertemuan 1–7)** | **CPMK-1 & 2** |
| 8 | Memori & Penyimpanan | Manajemen Memori Utama (*Main Memory*) | CPMK-3 |
| 9 | Memori & Penyimpanan | Memori Virtual (*Virtual Memory*), *Paging*, dan *Swap* | CPMK-3 |
| 10 | Memori & Penyimpanan | Sistem Berkas (*File System*), I/O, dan Manajemen *Disk* | CPMK-3 |
| 11 | Keamanan & OS Modern | Manajemen Pengguna, Grup, dan Izin Akses (*Permissions*/ACL) | CPMK-4 |
| 12 | Keamanan & OS Modern | Keamanan dan Proteksi Sistem Operasi (*OS Hardening*) | CPMK-4 |
| 13 | Keamanan & OS Modern | Virtualisasi, *Containerization*, dan Arsitektur OS Modern | CPMK-5 |
| 14 | Keamanan & OS Modern | *Shell Scripting*, Pemantauan Kinerja, dan *Troubleshooting* | CPMK-5 |
| **UAS** | **Evaluasi** | **Evaluasi Akhir Semester / Praktikum Studi Kasus Terintegrasi** | **Seluruh CPMK** |

---

## Rincian Silabus dan Sub-Bab per Pertemuan

### Blok I — Fondasi dan Arsitektur Sistem Operasi

#### Pertemuan 1: Pengantar, Peran, dan Evolusi Sistem Operasi
* **Sub-CPMK:** Mahasiswa mampu menjelaskan posisi dan fungsi ganda sistem operasi serta mengidentifikasi perbedaan karakter berbagai keluarga sistem operasi.
* **Rincian Sub-Bab:**
  * **1.1** Definisi dan Peran Ganda OS: *Resource Manager* (Pengelola Sumber Daya) dan *Extended Machine* (Mesin Abstraksi)
  * **1.2** Evolusi Generasi Sistem Operasi (*Batch System, Multiprogramming, Time-Sharing, Distributed, Mobile*, dan *Cloud*)
  * **1.3** Taksonomi Sistem Operasi (Desktop, *Server*, *Mobile*, *Embedded*, dan *Real-Time Operating System*/RTOS)
  * **1.4** Perbandingan Ekosistem Utama (Windows, Distribusi Linux/UNIX, macOS, Android, iOS)
  * **1.5** Peran OS dalam Ekosistem Rekayasa Perangkat Lunak, *Server* Web, dan Keamanan Siber
* **Aktivitas Praktik / Studi Kasus:** Mengidentifikasi detail OS yang terpasang pada perangkat sendiri (`winver` / `systeminfo` di Windows atau `uname -a` dan `/etc/os-release` di Linux) lalu membandingkan peruntukan desktop OS vs *server* OS headless.

#### Pertemuan 2: Struktur Sistem Operasi, *Kernel*, *System Calls*, dan Proses *Booting*
* **Sub-CPMK:** Mahasiswa mampu membedakan *user mode* dan *kernel mode*, arsitektur *kernel*, mekanisme *system call*, serta urutan proses *booting* komputer.
* **Rincian Sub-Bab:**
  * **2.1** Operasi *Dual-Mode* (*User Mode* vs *Kernel Mode*), *Interrupt*, *Trap*, dan *Exception*
  * **2.2** Arsitektur *Kernel*: *Monolithic*, *Microkernel*, *Hybrid* (Windows NT/XNU), dan *Modular Kernel* (LKM Linux)
  * **2.3** Mekanisme *System Calls* dan API Sistem (Kelompok *Process Control, File, Device, Information, Communication*) serta POSIX
  * **2.4** Tahapan *Booting*: POST → Firmware BIOS/UEFI → *Bootloader* (GRUB/Windows Boot Manager) → Pemuatan *Kernel* → `init`/`systemd`
  * **2.5** Layanan *Background*: *Daemons* (Linux) dan *Windows Services*
* **Aktivitas Praktik / Studi Kasus:** Memetakan alur *system call* ketika program membuka dan menulis sebuah berkas teks, serta meninjau layanan sistem aktif menggunakan `services.msc` / `Get-Service` (Windows) atau `systemctl list-units --type=service` (Linux).

#### Pertemuan 3: Antarmuka CLI, *Shell*, dan Struktur Direktori (Windows & Linux)
* **Sub-CPMK:** Mahasiswa mampu menavigasi hierarki berkas, membedakan karakter *shell* berbasis teks dan objek, serta mengelola aliran masukan/keluaran dasar.
* **Rincian Sub-Bab:**
  * **3.1** Perbandingan Antarmuka GUI vs CLI dan Peran *Shell* (*Command Interpreter*)
  * **3.2** Linux *Filesystem Hierarchy Standard*/FHS (`/`, `/bin`, `/etc`, `/home`, `/var`, `/usr`, `/proc`, `/dev`, `/tmp`) vs Struktur Windows (`C:\Windows`, `Program Files`, `Users`)
  * **3.3** Perbandingan CMD, PowerShell (*Object Pipeline*), dan Bash (*Text Stream*)
  * **3.4** *Environment Variables* (termasuk `PATH`), *Standard Streams* (`stdin`, `stdout`, `stderr`), *Redirection* (`>`, `>>`, `2>`), dan *Piping* (`|`)
  * **3.5** Perintah Esensial Manipulasi Berkas, Pencarian Teks (`grep`/`Select-String`), dan Manajemen Paket Dasar (`apt`/`winget`)
* **Aktivitas Praktik / Studi Kasus:** Membuat struktur direktori proyek, memfilter daftar berkas atau baris log tertentu menggunakan *pipe*, lalu membandingkan sintaks perpindahan direktori dan pengelolaan variabel lingkungan antara CMD, PowerShell (`Set-Location`), dan Bash (`cd`).

---

### Blok II — Manajemen Proses, *Thread*, dan Konkurensi

#### Pertemuan 4: Konsep Proses, PCB, dan Komunikasi Antarproses (IPC)
* **Sub-CPMK:** Mahasiswa mampu menjelaskan siklus hidup proses, struktur informasi di dalam PCB, serta mekanisme komunikasi antarproses.
* **Rincian Sub-Bab:**
  * **4.1** Perbedaan Program vs Proses dan Tata Letak Memori Proses (*Text, Data, BSS, Heap, Stack*)
  * **4.2** Status Proses (*New, Ready, Running, Waiting/Blocked, Terminated*) dan Diagram Transisi Status
  * **4.3** *Process Control Block* (PCB: PID, *Program Counter*, *Register*, Prioritas, Berkas Terbuka) dan Biaya *Context Switch*
  * **4.4** Operasi Proses: Penciptaan (`fork()`, `exec()`, `CreateProcess()`), Hierarki Proses (*Parent–Child*), *Orphan*, dan *Zombie Process*
  * **4.5** *Inter-Process Communication* (IPC): *Shared Memory* vs *Message Passing* (*Pipe*, FIFO, *Socket*, *Signal*)
* **Aktivitas Praktik / Studi Kasus:** Menginspeksi pohon proses dan PID yang sedang berjalan (misalnya aplikasi peramban, editor kode, atau *service* basis data) menggunakan `ps -ef` / `pstree` (Linux) atau `tasklist` / `Get-Process` (Windows), serta menguji pengiriman sinyal terminasi aman (`kill` / `Stop-Process`).

#### Pertemuan 5: *Thread*, *Multithreading*, dan Konkurensi Dasar
* **Sub-CPMK:** Mahasiswa mampu membedakan proses dan *thread*, menjelaskan manfaat serta risiko *multithreading*, dan membedakan konkurensi dari paralelisme.
* **Rincian Sub-Bab:**
  * **5.1** Konsep *Thread* (*Lightweight Process*): Sumber Daya Bersama vs Sumber Daya Privat per *Thread*
  * **5.2** Konkurensi (*Concurrency*) vs Paralelisme (*Parallelism*) dan Intuisi Hukum Amdahl
  * **5.3** *User-Level Threads* vs *Kernel-Level Threads* serta Model Pemetaan (*Many-to-One, One-to-One, Many-to-Many*)
  * **5.4** Keunggulan *Multithreading* (Responsivitas, Berbagi Sumber Daya, Skalabilitas *Multi-Core*) dan Risiko (*Shared State Bugs*)
  * **5.5** Pola Modern: *Thread Pool*, *Async/Event-Driven I/O*, dan Gambaran Pustaka *Thread* (POSIX `pthread` / Python `threading`)
* **Aktivitas Praktik / Studi Kasus:** Mengamati jumlah *thread* yang digunakan oleh satu aplikasi *multi-tab* (seperti peramban web atau VS Code) melalui *Task Manager* (kolom *Threads*) atau `ps -eLf` / `htop`, lalu menjelaskan mengapa satu *tab* yang macet tidak selalu mematikan seluruh aplikasi.

#### Pertemuan 6: Penjadwalan CPU (*CPU Scheduling*)
* **Sub-CPMK:** Mahasiswa mampu menghitung metrik kinerja dan membandingkan cara kerja berbagai algoritma penjadwalan CPU melalui *Gantt chart*.
* **Rincian Sub-Bab:**
  * **6.1** Siklus *CPU–I/O Burst*, Peran *Dispatcher*, dan Kriteria Penjadwalan (*CPU Utilization, Throughput, Turnaround Time, Waiting Time, Response Time*)
  * **6.2** Penjadwalan *Non-Preemptive* vs *Preemptive*
  * **6.3** Algoritma Klasik: *First-Come First-Served* (FCFS), *Shortest-Job-First* (SJF), dan *Shortest-Remaining-Time-First* (SRTF)
  * **6.4** *Round Robin* (RR) & Pemilihan *Time Quantum*, serta *Priority Scheduling* (*Starvation* dan Solusi *Aging*)
  * **6.5** Penjadwal Modern: *Multilevel Queue*, *Multilevel Feedback Queue* (MLFQ), dan Pengantar Penjadwal Adil Linux (CFS / konsep EEVDF) serta *Processor Affinity*
* **Aktivitas Praktik / Studi Kasus:** Menyusun *Gantt chart* dan menghitung rata-rata *waiting time* serta *turnaround time* untuk empat proses dengan *arrival time* dan *burst time* berbeda menggunakan FCFS, SJF, dan Round Robin (*quantum* = 2 dan 3), lalu mengevaluasi efek ukuran *quantum* terhadap *context switch*.

#### Pertemuan 7: Sinkronisasi Proses, *Race Condition*, dan *Deadlock*
* **Sub-CPMK:** Mahasiswa mampu mengidentifikasi potensi *race condition* dan *deadlock* serta menerapkan strategi pencegahan dan sinkronisasi yang sesuai.
* **Rincian Sub-Bab:**
  * **7.1** *Race Condition* dan *Critical Section Problem* (Syarat *Mutual Exclusion, Progress, Bounded Waiting*)
  * **7.2** Primitif Sinkronisasi: *Spinlock*, *Mutex Lock*, *Semaphore* (*Binary* & *Counting*), serta *Monitor*
  * **7.3** Masalah Sinkronisasi Klasik (*Producer–Consumer, Readers–Writers, Dining Philosophers*)
  * **7.4** Konsep *Deadlock* dan Empat Syarat *Coffman* (*Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait*)
  * **7.5** Strategi Penanganan *Deadlock*: *Prevention*, *Avoidance* (Konsep *Safe State* & *Banker's Algorithm*), *Detection & Recovery*, serta *Ostrich Algorithm*
* **Aktivitas Praktik / Studi Kasus:** Menganalisis skenario dua proses yang saling menunggu kunci berkas atau transaksi basis data untuk membuktikan keempat syarat *Coffman*, lalu merancang aturan urutan penguncian (*lock ordering*) untuk memutus kondisi *circular wait*.

---

> **Evaluasi Tengah Semester (UTS):** Ujian teori, analisis skenario, dan perhitungan dasar mencakup materi **Pertemuan 1–7** (arsitektur *kernel*, perintah CLI, siklus proses/IPC, *thread*, perhitungan *Gantt chart* penjadwalan CPU, sinkronisasi, dan analisis *deadlock*).

---

### Blok III — Manajemen Memori dan Sistem Penyimpanan

#### Pertemuan 8: Manajemen Memori Utama (*Main Memory*)
* **Sub-CPMK:** Mahasiswa mampu membedakan alamat logis dan fisik, menganalisis masalah fragmentasi, serta menerapkan algoritma alokasi memori kontigu.
* **Rincian Sub-Bab:**
  * **8.1** Ruang Alamat Logis vs Fisik, Tahapan *Address Binding*, dan Peran *Memory Management Unit* (MMU)
  * **8.2** *Dynamic Loading*, *Dynamic Linking* (*Shared Libraries*: `.dll`/`.so`), dan *Swapping*
  * **8.3** Alokasi Memori Kontigu: Partisi Tetap vs Dinamis serta Strategi *First-Fit, Best-Fit,* dan *Worst-Fit*
  * **8.4** Fragmentasi Internal vs Fragmentasi Eksternal dan Teknik Kompaksi (*Compaction*)
  * **8.5** Pengantar Skema Non-Kontigu: *Paging* Dasar (*Page*, *Frame*, *Page Table*) dan Perbandingan dengan *Segmentation*
* **Aktivitas Praktik / Studi Kasus:** Mensimulasikan alokasi lima permintaan blok memori dengan ukuran berbeda ke dalam partisi bebas memakai *First-Fit*, *Best-Fit*, dan *Worst-Fit*, lalu mengamati sisa memori yang terfragmentasi.

#### Pertemuan 9: Memori Virtual (*Virtual Memory*), *Paging*, dan *Swap*
* **Sub-CPMK:** Mahasiswa mampu menjelaskan mekanisme *demand paging*, menyimulasikan algoritma *page replacement*, dan mengenali gejala *thrashing*.
* **Rincian Sub-Bab:**
  * **9.1** Konsep Memori Virtual, *Demand Paging*, dan Alur Penanganan *Page Fault*
  * **9.2** Percepatan Translasi Alamat: *Translation Lookaside Buffer* (TLB), *Multi-Level Page Table*, dan Intuisi *Effective Access Time* (EAT)
  * **9.3** Algoritma *Page Replacement*: FIFO (dan *Belady's Anomaly*), *Optimal* (OPT), *Least Recently Used* (LRU), serta *Clock/Second-Chance*
  * **9.4** Alokasi *Frame*, *Thrashing*, Model *Working Set*, dan *Copy-on-Write* (CoW)
  * **9.5** Implementasi Nyata: *Swap Space/Swap File* (Linux) dan `pagefile.sys` (Windows) serta *OOM Killer*
* **Aktivitas Praktik / Studi Kasus:** Menghitung jumlah *page fault* untuk string referensi `7, 0, 1, 2, 0, 3, 0, 4, 2, 3` dengan 3 *frame* menggunakan FIFO, LRU, dan OPT, serta memeriksa pemakaian RAM dan *swap*/*pagefile* di perangkat sendiri (`free -h` / *Task Manager*).

#### Pertemuan 10: Sistem Berkas (*File System*), I/O, dan Manajemen Penyimpanan
* **Sub-CPMK:** Mahasiswa mampu menjelaskan struktur *file system*, metode alokasi blok penyimpanan, serta membedakan karakteristik I/O pada HDD dan SSD.
* **Rincian Sub-Bab:**
  * **10.1** Konsep Berkas, Atribut, Metadata (*inode*), Operasi Berkas, dan Struktur Direktori (*Tree, Acyclic Graph, Soft/Hard Link*)
  * **10.2** Metode Alokasi Blok (*Contiguous, Linked, FAT, Indexed/inode*) dan Manajemen Ruang Kosong (*Bitmap, Free List*)
  * **10.3** Perbandingan *File System* Modern (ext4, NTFS, FAT32/exFAT, APFS) serta Konsep *Journaling* & *Mounting*
  * **10.4** Subsistem I/O: *Device Driver*, *Polling*, *Interrupt-Driven I/O*, *Direct Memory Access* (DMA), *Buffering*, *Caching*, dan *Spooling*
  * **10.5** Penjadwalan *Disk* HDD (FCFS, SSTF, SCAN/*Elevator*, C-SCAN), Karakteristik SSD NVMe (TRIM, *Wear Leveling*), dan Dasar RAID
* **Aktivitas Praktik / Studi Kasus:** Memeriksa daftar partisi, tipe *file system*, dan penggunaan kapasitas penyimpanan dengan `df -hT` / `lsblk` (Linux) atau `Get-Volume` / *Disk Management* (Windows), serta menguji perbedaan *hard link* dan *symbolic link*.

---

### Blok IV — Keamanan, Virtualisasi, dan Administrasi Sistem

#### Pertemuan 11: Manajemen Pengguna, Grup, dan Izin Akses (*Permissions*/ACL)
* **Sub-CPMK:** Mahasiswa mampu mengonfigurasi hak akses pengguna dan grup secara aman sesuai prinsip *least privilege* pada Linux dan Windows.
* **Rincian Sub-Bab:**
  * **11.1** Identitas Sistem: Pengguna, Grup, UID/GID (Linux), SID (Windows), serta Peran `root`/Administrator vs Akun Standar
  * **11.2** *Discretionary Access Control* (DAC) Linux: `rwx`, Notasi Simbolik & Oktal (`755`, `644`, `600`), `chmod`, `chown`, `chgrp`, dan `umask`
  * **11.3** Izin Khusus Linux: SUID, SGID, dan *Sticky Bit* (Serta Risikonya bagi Keamanan Sistem)
  * **11.4** *Access Control List* (ACL) pada NTFS Windows (`icacls` / `Get-Acl`) dan Pengenalan POSIX ACL
  * **11.5** Eskalasi Hak Istimewa Terkendali: `sudo` vs `su`, `sudoers`, *User Account Control* (UAC), dan Pengantar Autentikasi PAM
* **Aktivitas Praktik / Studi Kasus:** Mengatur izin direktori kolaborasi dan berkas konfigurasi sensitif (`640`/`600`) pada lingkungan Linux/WSL atau memeriksa NTFS ACL folder proyek dengan `icacls` di Windows, lalu menjelaskan makna `-rwxr-xr-x` dan `-rw-------`.

#### Pertemuan 12: Keamanan dan Proteksi Sistem Operasi (*OS Hardening*)
* **Sub-CPMK:** Mahasiswa mampu mengidentifikasi vektor serangan tingkat OS serta merancang *checklist* pengamanan dasar (*hardening*) bagi sistem kerja maupun *server*.
* **Rincian Sub-Bab:**
  * **12.1** Perbedaan Proteksi vs Keamanan, Prinsip *Least Privilege*, dan *Attack Surface* Sistem Operasi
  * **12.2** Ancaman Tingkat OS: *Privilege Escalation*, *Malware* & *Rootkit*, *Persistence* (*Cron/Systemd/Registry/Startup*), dan Pengantar *Buffer Overflow*
  * **12.3** Mekanisme Proteksi Memori & *Kernel*: ASLR (*Address Space Layout Randomization*), DEP/NX (*No-Execute*), *Stack Canary*, dan *Code Signing*
  * **12.4** *Mandatory Access Control* (MAC: Konsep SELinux & AppArmor), *Host-Based Firewall* (`ufw`/`nftables`/Windows Defender Firewall), dan Manajemen *Patch*
  * **12.5** Pencatatan & Audit Keamanan: *System Logs* (`/var/log`, `journalctl`, *Windows Event Viewer*) dan *Checklist Hardening* Dasar (SSH, Akun, Layanan)
* **Aktivitas Praktik / Studi Kasus:** Menyusun *checklist hardening* 10 poin untuk *server* Linux baru atau laptop pengembangan pribadi (termasuk penonaktifan layanan yang tidak terpakai, aturan *firewall* dasar, pembaruan rutin, dan inspeksi percobaan *login* gagal pada log).

#### Pertemuan 13: Virtualisasi, *Containerization*, dan Arsitektur OS Modern
* **Sub-CPMK:** Mahasiswa mampu membedakan virtualisasi penuh dan kontainerisasi serta menjelaskan adaptasi arsitektur OS pada *cloud*, perangkat seluler, dan *embedded*.
* **Rincian Sub-Bab:**
  * **13.1** Virtualisasi Perangkat Keras: *Hypervisor* Tipe 1 (*Bare-Metal*) vs Tipe 2 (*Hosted*), Ekstensi CPU (VT-x/AMD-V), dan *Virtual Machine*
  * **13.2** Virtualisasi Tingkat OS (*Containerization*): Linux *Namespaces* (Isolasi) dan *Control Groups*/`cgroups` (Pembatasan Sumber Daya)
  * **13.3** Perbandingan VM vs Kontainer (Docker/Podman): Overhead, Kecepatan *Startup*, Portabilitas, dan Batas Isolasi Keamanan
  * **13.4** Peran *Server/Cloud* OS (*Headless Linux*, *Cloud-Init*, *Image* Minimal) dan Gambaran WSL2 (*Windows Subsystem for Linux*)
  * **13.5** Arsitektur OS Seluler (Android berbasis *Kernel* Linux + *App Sandbox* vs iOS/XNU) dan Pengantar Sistem *Embedded*/RTOS
* **Aktivitas Praktik / Studi Kasus:** Membandingkan penggunaan RAM, ukuran *image*, dan batas isolasi antara menjalankan satu *service* aplikasi web di atas VM penuh dibandingkan di dalam kontainer Linux, lalu menentukan pilihan yang tepat untuk lingkungan belajar, *deployment* produksi, dan analisis *malware*.

#### Pertemuan 14: *Shell Scripting*, Pemantauan Kinerja, dan *Troubleshooting* Sistem
* **Sub-CPMK:** Mahasiswa mampu menulis skrip otomasi sederhana, membaca indikator kinerja OS, serta menerapkan alur diagnostik gangguan sistem secara sistematis.
* **Rincian Sub-Bab:**
  * **14.1** Dasar *Shell Scripting* (Bash & PowerShell): *Shebang*, Variabel, Input Argumen, Percabangan, Perulangan, dan *Exit Code*
  * **14.2** Penjadwalan Tugas Otomatis (*Cron Jobs* / `systemd timer` di Linux dan *Task Scheduler* di Windows)
  * **14.3** Pemantauan Sumber Daya Sistem: CPU, RAM, *Disk I/O*, dan Jaringan (`top`/`htop`, `vmstat`, `iostat`, `free`, `df`/`du`, `ss`/`netstat`, *Performance Monitor*)
  * **14.4** Metodologi *Troubleshooting* OS Sistematis: Gagal *Boot*, CPU/RAM *Spike*, *Disk Full*, *Process Hung*, *Port Conflict*, dan *Permission Denied*
  * **14.5** Review Komprehensif Pertemuan 1–14 dan Persiapan Praktikum / UAS
* **Aktivitas Praktik / Studi Kasus:** Menulis satu skrip Bash atau PowerShell sederhana yang memeriksa tanggal, penggunaan CPU/RAM, sisa kapasitas *disk*, dan 5 proses dengan pemakaian memori tertinggi, lalu menyimpannya ke berkas log otomatis (termasuk latihan *debugging* kesalahan umum seperti izin eksekusi atau konflik port).

---

> **Evaluasi Akhir Semester (UAS):** Praktikum/ujian komprehensif dan presentasi **Proyek Mini Terintegrasi** yang menguji keterkaitan antarblok materi (Pertemuan 1–14).

---

## Rekomendasi Proyek Mini Akhir Semester
Proyek mini individu atau kelompok dapat didokumentasikan sebagai laporan teknis berformat `.md` di repositori GitHub dengan studi kasus konfigurasi lingkungan *server*/pengembangan Linux (melalui VM atau WSL) atau perbandingan OS lokal:
1. **Profil Arsitektur Sistem** — spesifikasi *hardware*, versi OS/*kernel*, layanan aktif, dan pemetaan struktur direktori (Pertemuan 1–3).
2. **Analisis Proses & Sumber Daya** — hasil inspeksi pohon proses, *thread*, pemakaian memori/swap, dan partisi *file system* (Pertemuan 4–5, 9–10).
3. **Skema Keamanan & Hak Akses** — rancangan akun non-`root`, pembagian grup, konfigurasi izin akses berkas (`chmod`/ACL), dan *checklist OS hardening* (Pertemuan 11–12).
4. **Skrip Otomasi & *Troubleshooting*** — satu skrip pemantauan sistem (Bash/PowerShell) beserta log hasil eksekusi dan dokumentasi langkah penanganan dua skenario masalah (misalnya port terpakai atau ruang *disk* menipis) (Pertemuan 14).

## Saran Komposisi Penilaian (Acuan Umum)
| Komponen Evaluasi | Estimasi Bobot |
| :--- | :---: |
| Kehadiran, Partisipasi, & Diskusi | 10% |
| Latihan Teori & Praktikum Lab (Pertemuan 1–14) | 25% |
| Evaluasi Tengah Semester (UTS) | 25% |
| Proyek Mini / Evaluasi Akhir Semester (UAS) | 40% |

---

## Referensi Literatur Acuan
* Silberschatz, A., Galvin, P. B., & Gagne, G. — *Operating System Concepts*
* Tanenbaum, A. S., & Bos, H. — *Modern Operating Systems*
* Arpaci-Dusseau, R. H., & Arpaci-Dusseau, A. C. — *Operating Systems: Three Easy Pieces*
* Stallings, W. — *Operating Systems: Internals and Design Principles*
* Shotts, W. — *The Linux Command Line: A Complete Introduction*
