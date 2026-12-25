# Roadmap Fundamental Semester 2 — D4 TRPL

Dokumen ini adalah peta jalan belajar mandiri untuk mempersiapkan **9 mata kuliah inti Semester 2 (18 SKS)** di luar `MKU2400 Agama`. Seluruh materi difokuskan pada konsep fundamental lintas bahasa agar tetap relevan apa pun bahasa pemrograman atau *framework* yang nanti ditetapkan di RPS dosen pengampu.

---

## 1. Daftar Mata Kuliah Target

| No | Kode | Mata Kuliah | Teori | Praktik | Total SKS |
| :--- | :--- | :--- | :---: | :---: | :---: |
| 1 | `RPL24212` | Teknologi Informasi | 2 | 0 | 2 |
| 2 | `RPL24213` | Struktur Data | 0 | 2 | 2 |
| 3 | `RPL24214` | Sistem Operasi | 0 | 2 | 2 |
| 4 | `RPL24215` | Pemrograman Berbasis Objek | 2 | 0 | 2 |
| 5 | `RPL24216` | Praktik Pemrograman Berbasis Objek | 0 | 2 | 2 |
| 6 | `RPL24217` | Pemrograman Berbasis Web I | 2 | 0 | 2 |
| 7 | `RPL24218` | Praktik Pemrograman Berbasis Web I | 0 | 2 | 2 |
| 8 | `RPL24219` | Analisis dan Perancangan Perangkat Lunak | 0 | 2 | 2 |
| 9 | `RPL24220` | Metode dan Model Pengembangan Perangkat Lunak | 2 | 0 | 2 |
| **Total** | | **9 Mata Kuliah Inti** | **8** | **10** | **18** |

---

## 2. Keilmuan Matematika yang Perlu Dipelajari

Kamu tidak perlu menguasai kalkulus berat untuk lulus dan unggul di Semester 2 ini. Matematika yang dibutuhkan justru sangat praktis dan terfokus pada logika komputasi:

| Cabang Matematika | Konsep Spesifik yang Dipakai | Dipakai di Mata Kuliah |
| :--- | :--- | :--- |
| **Sistem Bilangan** | Konversi Biner, Oktal, Desimal, Heksadesimal; *two's complement*; *bitwise logic* (AND, OR, XOR, NOT) | `Teknologi Informasi`, `Sistem Operasi` (`chmod` oktal `644`/`755`) |
| **Aljabar & Logaritma Dasar** | Pertumbuhan fungsi ($1$, $\log n$, $n$, $n \log n$, $n^2$, $2^n$), sifat logaritma basis 2 ($\log_2 n$) untuk membagi dua ruang pencarian | `Struktur Data` (Analisis Kompleksitas **Big-O**, *Binary Search*, *Merge Sort*) |
| **Aritmatika Modulo** | Sisa bagi (`%`) untuk indeks melingkar dan pemetaan *bucket* | `Struktur Data` (*Circular Queue*, *Hash Table*) |
| **Teori Graf & Pohon** | *Vertex/Node*, *Edge*, *Directed/Undirected*, *Cycle*, *Tree Traversal*, BFS/DFS | `Struktur Data` (*Tree*, *BST*, *Graph*) |
| **Logika Proposisi & Aljabar Boolean** | Tabel kebenaran, hukum De Morgan, implikasi, penyederhanaan kondisi `if/else` | `PBO`, `Web I`, `APPL` (Skenario & kondisi alur) |
| **Teori Himpunan & Relasi** | *Cartesian product*, relasi `1:1`, `1:N`, `M:N`, ketergantungan fungsional | `APPL` (*ERD*, Normalisasi 1NF–3NF) |
| **Aritmatika Dasar & Rata-rata** | Perhitungan antrean, *waiting time*, *turnaround time*, *time quantum* | `Sistem Operasi` (*CPU Scheduling*: FCFS, SJF, Round Robin) |

> **Tips:** Cukup pelajari bagian matematika di atas **tepat saat** kamu menyentuh topik terkait (pendekatan *just-in-time*), jangan dihafal terpisah tanpa konteks kode.

---

## 3. Rincian Materi Fundamental per Mata Kuliah

### `RPL24212` — Teknologi Informasi (2T / 0P)
- **Arsitektur Komputer:** CPU (ALU, Control Unit, register), hierarki memori (*cache*, RAM, SSD/HDD), *bus*, dan perangkat I/O.
- **Representasi Data:** Biner/heksadesimal, *floating-point* (IEEE 754), *encoding* ASCII & UTF-8.
- **Jaringan & Internet:** Model OSI/TCP-IP, IPv4/IPv6, *port* (`80`, `443`, `22`, `3306`), DNS, DHCP, NAT, TCP vs UDP, HTTP/HTTPS.
- **Cloud & Keamanan:** IaaS, PaaS, SaaS; CIA Triad (*Confidentiality, Integrity, Availability*); autentikasi vs autorisasi; beda *hashing* vs enkripsi.

### `RPL24213` — Struktur Data (0T / 2P)
- **Kompleksitas:** *Time* & *space complexity* menggunakan notasi **Big-O**.
- **Struktur Linear:** *Array* (statis/dinamis), *Linked List* (*singly/doubly/circular*), *Stack* (LIFO), dan *Queue* (FIFO, *circular*, *priority*).
- **Hash Table:** *Hash function*, *bucket*, dan penanganan *collision* (*chaining* vs *open addressing*).
- **Algoritma Inti:** Rekursi (*base case* & risiko *stack overflow*), *Linear* vs *Binary Search*, *Sorting* dasar & efisien (*Merge Sort*, *Quick Sort*).
- **Struktur Non-Linear:** *Tree* / *Binary Search Tree* (traversal *preorder, inorder, postorder, level-order*), *Graph* (*adjacency list/matrix*, BFS, DFS).

### `RPL24214` — Sistem Operasi (0T / 2P)
- **Konsep Kernel:** *User space* vs *kernel space*, *system call*, *interrupt*, alur *booting*.
- **Proses & Thread:** PCB, *context switch*, perbedaan *process* vs *thread*, *concurrency* dasar (*race condition*, *mutex*, *deadlock*).
- **CPU Scheduling:** Perhitungan *waiting time* & *turnaround time* pada FCFS, SJF/SRTF, Round Robin, dan Priority Scheduling.
- **Manajemen Memori:** *Stack* vs *heap*, *paging*, *virtual memory*, *page fault*.
- **File System & CLI Linux:** Struktur direktori (`/etc`, `/home`, `/var`), *absolute* vs *relative path*, izin file `rwx`/`chmod` (oktal), navigasi (`ls`, `cd`, `find`, `grep`), *pipe* (`|`) & *redirection*, manajemen proses (`ps`, `top`, `kill`), serta dasar *shell scripting* Bash.

### `RPL24215` & `RPL24216` — Pemrograman Berbasis Objek (2T / 2P)
- **Dasar Objek:** *Class*, *object*, *constructor*, `this`/`self`, atribut & *method*.
- **4 Pilar OOP:** *Encapsulation* (`public`, `private`, `protected`), *Abstraction* (`abstract class` vs `interface`), *Inheritance* vs *Composition* (*is-a* vs *has-a*), dan *Polymorphism* (*overriding* vs *overloading*).
- **Desain & Reliabilitas:** *Exception handling* (`try/catch/finally`), *custom exception*, prinsip *Single Responsibility* (SRP), koleksi objek (`List`/`Map`), dan pemisahan kode multi-file (logika bisnis terpisah dari I/O terminal).

### `RPL24217` & `RPL24218` — Pemrograman Berbasis Web I (2T / 2P)
- **Protokol Web:** Anatomi URL, metode HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`), *status code* (`200`, `201`, `400`, `401`, `403`, `404`, `500`), *cookie* & *session*.
- **HTML5 & CSS Modern:** Tag semantik, form + `<label>`, disiplin *case-sensitive relative path*; *box model*, *specificity*, Flexbox, CSS Grid, variabel CSS, dan *media query* *mobile-first*.
- **JavaScript & DOM:** `let/const`, *arrow function*, `map/filter/reduce`, ES Modules (`import/export`), manipulasi DOM aman (`textContent` alih-alih `innerHTML` mentah), *event delegation*, `localStorage`, serta `fetch` + `async/await` untuk JSON.
- **Keamanan Dasar:** Prinsip *never trust client input*, kesadaran terhadap XSS, SQL Injection, dan CSRF.

### `RPL24219` — Analisis dan Perancangan Perangkat Lunak (0T / 2P)
- **Rekayasa Kebutuhan:** *Functional* vs *Non-Functional Requirements* (terukur), *user story* & *acceptance criteria*.
- **UML Diagram:** *Use Case Diagram* (`<<include>>` vs `<<extend>>`) + skenario, *Activity Diagram* (*swimlane*), *Sequence Diagram* (`alt/opt/loop`), dan *Class Diagram* (relasi & multiplisitas).
- **Perancangan Data:** *Entity Relationship Diagram* (ERD), relasi `1:1`, `1:N`, `M:N` (*junction table*), dan normalisasi **1NF → 2NF → 3NF**.
- **Antarmuka:** *User flow* dan *wireframe* *low-fidelity*.

### `RPL24220` — Metode dan Model Pengembangan Perangkat Lunak (2T / 0P)
- **SDLC:** Alur *Planning → Analysis → Design → Implementation → Testing → Deployment → Maintenance*.
- **Model Proses:** Perbandingan *Waterfall*, *V-Model*, *Incremental*, *Prototyping*, dan *Spiral*.
- **Agile:** *Scrum* (peran, artefak, *event*) vs *Kanban* (kolom alur & *WIP limit*).
- **Rekayasa Praktis:** Prioritas **MoSCoW**, piramida *testing* (*unit → integration → system → UAT*), serta disiplin Git (*branch* pendek, *atomic commit*, *pull request*).

---

## 4. Roadmap Eksekusi (6 Minggu)

Alokasi ideal: **60–90 menit/hari** (5 hari belajar + 1 hari integrasi/active recall + 1 hari istirahat).

| Minggu | Fokus Mata Kuliah | Target Harian & Output Akhir Minggu |
| :---: | :--- | :--- |
| **1** | `RPL24212` TI + awal `RPL24214` OS | Sistem bilangan, jaringan/HTTP, Cloud/CIA Triad, CLI Linux & `chmod`. **Output:** 1 diagram alur URL di browser + 1 skrip Bash *backup* sederhana. |
| **2** | `RPL24215` & `RPL24216` PBO | *Class*, enkapsulasi, abstraksi, pewarisan/komposisi, polimorfisme, *exception*. **Output:** Mini-program OOP multi-file (minimal 4 *class* + 1 *interface/abstract class*). |
| **3** | `RPL24213` Struktur Data | Big-O, modulo, *Linked List*, *Stack*, *Queue*, *Hash Table*, rekursi, *Binary Search*, *Tree/Graph*. **Output:** Implementasi *Stack*, *Queue*, dan *Binary Search* dari nol. |
| **4** | `RPL24217` & `RPL24218` Web I (1) | HTTP & *status code*, HTML5 semantik, form, Flexbox, Grid, responsif. **Output:** 1 halaman web responsif (mobile & desktop) tanpa CSS *framework*. |
| **5** | `RPL24217` & `RPL24218` Web I (2) + OS Lanjutan | ES Modules, DOM, `fetch` JSON, `localStorage`, keamanan web, *process/thread*, *scheduling*. **Output:** Halaman Minggu 4 jadi interaktif dengan data JSON & validasi form. |
| **6** | `RPL24219` APPL + `RPL24220` MMPL | Kebutuhan FR/NFR, UML, ERD 3NF, SDLC (*Waterfall/Spiral/Agile*). **Output:** 1 paket dokumen desain lengkap + papan Kanban proyek. |

---

## 5. Mini-Capstone Terpadu (Penghubung Semua Matkul)

Gunakan **1 ide proyek kecil yang sama** (contoh: *Vending Machine* atau pencatat transaksi sederhana) di sepanjang 6 minggu:
1. **PBO + Struktur Data (Minggu 2–3):** Pisahkan logika ke *class* (`Produk`, `Transaksi`, `Inventaris`) memakai *map/dictionary* dan *queue*.
2. **Web I + TI + OS (Minggu 4–5):** Buat antarmuka web responsif tanpa *framework* yang memuat `.json`, memvalidasi input tanpa celah XSS, dan diuji lewat DevTools/terminal.
3. **APPL + MMPL (Minggu 6):** Buat dokumentasi *Use Case*, *Activity*, *Sequence*, *Class Diagram*, dan *ERD* 3NF dari proyek tersebut, lalu kelola perubahannya memakai Kanban dan *commit* Git atomik.

---

## 6. Checklist Kesiapan Semester 2

- [ ] Paham konversi biner/heksadesimal/oktal serta alur lengkap *request* URL di browser.
- [ ] Lancar navigasi folder, `grep`/`pipe`, dan mengatur `chmod` di terminal Linux (WSL/VM).
- [ ] Mampu menghitung Big-O dasar ($\log n$, $n$, $n^2$) dan mengimplementasikan *Stack*, *Queue*, serta *Binary Search* dari nol.
- [ ] Bisa membedakan *encapsulation*, *abstract class* vs *interface*, dan *composition* vs *inheritance*.
- [ ] Mampu membuat halaman web responsif (Flexbox + Grid) dengan ES Modules, validasi form, dan `fetch` JSON lokal.
- [ ] Punya 1 set diagram konsisten (*Use Case, Activity, Sequence, Class Diagram, ERD 3NF*).
- [ ] Paham kapan memilih *Waterfall*, *Spiral*, *Scrum*, atau *Kanban*, serta terbiasa membuat *commit* Git yang atomik.