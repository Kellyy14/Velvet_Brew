# Velvet Brew

English: [README.en.md](README.en.md)

Game kafe pixel art yang nyaman. Anda membuat minuman dengan tangan sendiri untuk para pengunjung, mengenal pelanggan tetap yang selalu kembali, dan perlahan mengembangkan kafe.

Dipamerkan di expo pada 2026-12-19. PC Windows, offline, satu pemain, tersedia dalam bahasa Inggris dan Indonesia.

Jika Anda sedang menjelaskan game ini kepada pengunjung, lima bagian pertama ditulis untuk Anda. Bagian teknis dimulai dari "Di balik layar".

## Isi

1. [Untuk apa game ini](#untuk-apa-game-ini)
2. [Cara bermain](#cara-bermain)
3. [Karakter](#karakter)
4. [Tim](#tim)
5. [Cara pembuatannya](#cara-pembuatannya)
6. [Di balik layar](#di-balik-layar)
7. [Menjalankan dan membangun](#menjalankan-dan-membangun)
8. [Kredit dan lisensi](#kredit-dan-lisensi)

---

## Untuk apa game ini

Velvet Brew adalah game kecil untuk orang yang suka game santai dengan karakter yang hangat. Game ini bermula sebagai proyek kelas (Python adalah syarat dari kelas) dan ditampilkan di expo serta di portofolio. Game ini tidak dijual dan tidak punya fitur online.

**Siapa pemainnya.** Mahasiswa dan dewasa muda yang bermain santai. Di stan expo, satu kunjungan berlangsung beberapa menit. Di rumah, satu sesi dirancang berlangsung 15 sampai 30 menit, dan satu hari dalam game memakan waktu sekitar 3 sampai 5 menit. Ini adalah asumsi desain dari `design/gdd/game-concept.md`, bukan hasil riset.

**Rasa yang ingin dihadirkan.** Anda adalah barista yang selalu dicari orang. Anda belajar bagaimana setiap pelanggan tetap suka minumannya, dan seiring waktu mereka bercerita tentang kehidupan mereka.

Desainnya bertumpu pada empat gagasan ("pilar" di `design/gdd/game-concept.md`):

| Pilar | Dengan kata sederhana |
|---|---|
| Orang sebelum untung | Uang ada supaya Anda bisa mencapai orang-orangnya dan cerita mereka |
| Kerajinan yang tenang | Membuat minuman dikerjakan dengan tangan dan tanpa terburu-buru |
| Kafe milik Anda | Apa yang Anda pilih terlihat di layar |
| Selalu ada yang berikutnya | Selalu ada hal berikutnya yang bisa dibuka atau bagian cerita yang menanti |

Game ini juga sengaja menghindari tiga hal: hukuman (tidak ada gagal, tidak ada bangkrut, tidak ada yang pergi marah), permainan online, dan cerita bercabang (karena akan menggandakan tulisan dalam dua bahasa).

---

## Cara bermain

### Satu hari, langkah demi langkah

Satu hari berisi 8 pelanggan. Untuk setiap pelanggan:

1. **Baca pesanan.** Pelanggan menampilkan gelembung ucapan dengan minuman yang mereka mau.
2. **Isi gelas.** Seret bahan dari rak ke dalam gelas. Daftar di gelas menunjukkan apa yang sudah masuk. Tekan **Resep** (Recipes) kapan saja untuk membuka lembar yang menampilkan bahan setiap minuman.
3. **Tahan Seduh.** Tekan dan tahan tombol Seduh (Brew) pada mesin kopi sampai bilahnya penuh. Jika dilepas terlalu cepat, bilahnya meluncur mundur.
4. **Sajikan.** Tekan Sajikan (Serve). Minuman yang benar dibayar sesuai harganya ditambah tip. Minuman yang salah tidak dibayar, gelas dikosongkan, dan pesanannya tetap ada, jadi Anda bisa mencoba lagi. Bahan terpakai habis dalam kedua kasus.
5. **Buang.** Jika gelas terisi terlalu banyak, tekan Buang (Throw away) lalu mulai lagi. Bahan tidak dikembalikan.

Pelanggan pertama di hari 1 memesan americano, dan satu baris petunjuk memandu Anda.

Hal yang perlu diketahui:

- **Menunggu hanya memengaruhi tip.** Tidak ada yang pergi dengan marah. Tip penuh selama 30 detik pertama menunggu, lalu mengecil sampai minimum seperempat dari tip penuh.
- **Habis.** Saat sebuah bahan habis, bahan itu ditandai "Habis" (Sold out), dan minuman yang memerlukannya tidak bisa dibuat sampai Anda mengisi stok lagi. Jika isi gelas sudah tidak bisa membuat pesanan saat ini, pelanggan dengan sopan berganti ke minuman lain yang bisa Anda buat.
- **Kehabisan uang.** Jika Anda tidak mampu mengisi ulang bahan yang berguna, game memberi isi ulang gratis kecil supaya Anda selalu bisa terus bermain.
- **Keluar di tengah hari.** Game menyimpan saat hari berakhir. Jika Anda keluar di tengah hari, hari itu hilang (game bertanya dulu).

### Antar hari: toko

Saat hari berakhir, Anda melihat toko dengan tiga tab:

| Tab | Yang Anda lakukan |
|---|---|
| Stok | Isi ulang satu bahan sekali waktu, atau tekan Isi ulang semua (Refill all). Setelah Anda membuka asal premium (misalnya kopi Gayo), Anda bisa memilihnya untuk tiap bahan. Biaya isi ulangnya lebih mahal dan harga minuman naik |
| Peningkatan | Beli mesin kopi lebih cepat, gudang lebih besar, atau toples tip yang lebih bagus |
| Dekorasi | Disediakan untuk dekorasi. Tab ini kosong di versi ini (dekorasi ditunda) |

Tekan **Hari berikutnya** (Start next day) saat Anda siap.

### Level dan hal yang terbuka

Level kafe Anda naik sesuai total uang yang pernah Anda peroleh. Pengeluaran tidak pernah menurunkannya. Setiap level membuka hal baru:

| Level | Total pendapatan yang diperlukan | Yang terbuka |
|---|---|---|
| 2 | $25.00 | Es cokelat, toples tip yang lebih bagus |
| 3 | $55.00 | Es kopi susu gula aren, gudang lebih besar, susu Lembang |
| 4 | $90.00 | Teh tarik, pelanggan tetap Dewi, kopi Gayo |
| 5 | $130.00 | Mesin kopi lebih cepat, kopi Toraja, cokelat Bali |
| 6 | $175.00 | Pelanggan tetap Budi, teh Jawa |

Level 1 punya americano dan latte, serta pelanggan tetap Shimizu. (Target ini dihitung dengan rumus, ditampilkan di bagian "Matematika".)

### Pelanggan tetap dan cerita mereka

Sebagian pelanggan adalah pelanggan tetap. Sajikan minuman yang benar kepada mereka dan persahabatan Anda naik satu. Pada 1, 3 dan 5 minuman yang benar, mereka menceritakan bagian berikutnya dari kisah mereka dalam jendela kecil dengan potret mereka. Anda menekan Lanjut (Continue) untuk meneruskan. Ceritanya sudah tetap, jadi Anda tidak bisa salah. Pelanggan tetap yang menyukai asal premium yang Anda pakai akan mengatakannya di gelembung ucapan.

### Menu

Tekan tombol **Menu** (atau Esc) kapan saja. Menu menjeda game dan berisi:

- **Lanjut** (Resume)
- Tombol **Suara** (Sound), yang membuka jendela kecil berisi penggeser **Musik** (Music), penggeser **Efek** (Effects; 0 berarti senyap) dan tombol Tutup
- Pengalih bahasa **Bahasa Indonesia / English** (langsung berlaku, tanpa memulai ulang)
- **Game baru** (New game), dengan konfirmasi dulu karena menghapus kemajuan
- **Keluar** (Quit), dengan konfirmasi dulu

### Hadiah login harian

Saat Anda membuka game, layar judul menawarkan hadiah harian jika Anda belum mengambilnya hari ini. Hadiah memakai tanggal komputer. Ada 7 hadiah dalam satu siklus, dari $2.00 sampai bonus $10.00 di hari ke-7. Hari yang terlewat hanya menjeda siklus. Hadiah menambah uang Anda tetapi tidak dihitung untuk level.

---

## Karakter

Tiga pelanggan tetap, masing-masing punya tampilan, minuman favorit, dan cerita pendek sendiri. Teks mereka ada di `assets/text/en.json` dan `assets/text/id.json`.

| Nama | Minuman favorit | Asal | Cerita singkat | Bagian | Muncul mulai |
|---|---|---|---|---|---|
| Shimizu | Latte | tidak ada | Mahasiswa yang tersesat menuju kelas, mengikuti aroma kopi, dan akhirnya merasa betah di kafe | 3 | Level 1 |
| Dewi | Es kopi susu gula aren | Kopi Gayo | Fotografer kebun yang keluarganya menanam kopi di dataran tinggi Gayo. Ia pulang untuk musim panen dan berjanji membawa biji kopi | 2 | Level 4 |
| Budi | Teh tarik | Teh Jawa | Pekerja kantoran yang makan siang sambil berdiri di mejanya, menemukan kafe ini secara kebetulan, dan belajar memperlambat langkah | 3 | Level 6 |

Dewi dan Budi bereaksi saat Anda menyajikan asal favorit mereka. Dewi berkata: "Gayo! Ini rasa kampungku."

Pelanggan tetap mengisi slot pelanggan ke-3 dan ke-6 dalam sehari. Seorang pelanggan tetap berkunjung paling banyak sekali sehari, dan pelanggan tetap yang sudah terbuka bergiliran.

**Molly** adalah pelanggan yang datang begitu saja. Pelanggan jenis ini tidak punya cerita dan tidak punya bilah persahabatan. Mereka memesan minuman apa pun yang saat ini bisa Anda buat.

---

## Tim

| Nama | NIM | Peran |
|---|---|---|
| Jessya | 2631190 | Manajer proyek dan koder |
| Kelly Marcelina | 2631098 | Desain |
| Rubi | 2631074 | Desain |
| Syafa Azhara | 2631192 | Audio |
| Michelle Ng | 2631010 | Audio |

Semua gambar, suara, dan musik dibuat sendiri oleh tim atau merupakan versi bebas hak cipta yang ditemukan tim. Sumber persis setiap suara tercatat di `assets/audio/CREDITS.md`.

---

## Cara pembuatannya

Bagian ini menjelaskan metode kerja. Semua yang disebut di sini ada di repositori.

### Perencanaan

- **Konsep game** (`design/gdd/game-concept.md`): ringkasan ide, audiens, putaran inti, empat pilar, dan apa yang termasuk atau di luar cakupan.
- **Dokumen desain per sistem** di `design/gdd/` (hari dan pesanan, pembuatan minuman, ekonomi dan toko, progres, pelanggan tetap dan cerita, simpan dan muat, data dan teks game, layar dan input, audio). Setiap dokumen mengikuti daftar bagian standar: ikhtisar, fantasi pemain, aturan rinci, rumus, kasus tepi, dependensi, tombol penyetelan, dan kriteria penerimaan.
- **Indeks sistem dan peta dependensi** (`design/gdd/systems-index.md`) agar sistem dibangun dalam urutan yang masuk akal.
- **Art bible** (`design/art/art-bible.md`) dan **daftar aset** (`design/art/asset-list.md`) untuk tampilan; spesifikasi UX untuk layar-layar di `design/ux/`; **persyaratan aksesibilitas** (`design/accessibility-requirements.md`).
- **Catatan keputusan arsitektur** di `docs/architecture/`. ADR-0001 memilih Python dengan pygame-ce dan PyInstaller, dan mencantumkan pilihan yang ditolak beserta alasannya. ADR-0002 sampai ADR-0004 membahas lapisan modul, status tersimpan, dan audio.
- **Epik dan cerita (story)** di `production/epics/`. Setiap story punya kriteria penerimaan dan jenis bukti uji (tes otomatis, tangkapan layar, atau pemeriksaan manual).
- **Rencana sprint** (`production/sprints/sprint-001.md`) dan **gate check** (`production/gate-checks/`) yang menentukan apakah proyek boleh maju ke tahap berikutnya.
- **Pemangkasan cakupan yang diputuskan sejak awal** (`production/expo-scope-cut-2026-12-10.md`): build expo adalah potongan demo singkat, dan dekorasi sengaja ditunda.

### Pembangunan

- Story dibangun satu per satu oleh peran pembantu AI (programmer, UI, audio, QA, dan seterusnya), dengan satu peran pemimpin yang meninjau.
- Tes ditulis lebih dulu untuk semua yang punya aturan (harga, tip, penyimpanan, hitungan level).
- **Angka gameplay ada di file data**, bukan di kode (`assets/data/*.json`), sehingga bisa disetel tanpa menyentuh programnya.
- Pekerjaan dilakukan dalam kelompok 10 story, lalu berhenti untuk ditinjau.
- Aturan kolaborasi berlaku sepanjang proyek: manusia menyetujui sebelum file ditulis (`docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`).

### Perbaikan

- Tiru masalahnya lebih dulu dengan tes yang gagal.
- Temukan akar masalah sebelum mengubah kode.
- Buat perbaikan kecil yang tepat sasaran.
- Setelah perbaikan gagal berulang kali, mundur dan lihat masalahnya lagi dengan sepasang mata kedua.
- Tinjauan kode setelah setiap kelompok.

### Uji coba bermain dan QA

- **Laporan playtest bertanggal** dari pengembang di `production/qa/playtests/` (2026-12-10, 2026-12-15 dua kali). Setiap laporan mencantumkan titik yang membingungkan dan titik yang menyulitkan serta apa yang diubah. Misalnya, laporan 2026-12-15 menemukan panduan minuman sulit dibaca, dan jawabannya adalah lembar Resep. Uang sulit dibaca dalam huruf pixel, dan suara belum ada, sehingga suara ditambahkan.
- **Tangkapan layar disimpan sebagai bukti** untuk setiap perubahan yang terlihat, di `production/qa/evidence/`, sehingga tampilannya diperiksa dan bukan hanya kodenya.
- **Rencana QA dan persetujuan** (`production/qa/qa-plan-sprint-001-2026-12-09.md`, `production/qa/qa-signoff-sprint-001-2026-12-09.md`), **uji asap** (`production/qa/smoke-2026-12-09.md`) dan kasus uji manual (`production/qa/test-cases/`).
- **Pemeriksaan Windows:** build Windows dibuat dan dijalankan oleh mesin otomatis di GitHub (lihat "Menjalankan dan membangun"). Penyimpanan ke folder yang hanya bisa dibaca di Windows masih perlu diperiksa secara manual di laptop Windows sungguhan; ini ditunda pada Sprint 1.
- **Playtest yang masih terbuka.** Semua playtest yang tercatat dilakukan oleh pengembang. Uji di mana orang lain bermain tanpa bantuan tercatat belum dilakukan di `production/gate-checks/pre-production-to-production-2026-12-10.md`. Uji ini direncanakan sebelum expo.

### Praktik lain

- **Git** dengan pengembangan berbasis trunk (semuanya masuk ke `main`) dan Conventional Commits (`feat:`, `fix:`, `docs:` dan seterusnya).
- **GitHub Actions** untuk build dan tes (`.github/workflows/`).
- **Retrospektif** setelah Sprint 1 (`production/retrospectives/retro-sprint-1-2026-12-09.md`).
- **Target aksesibilitas "Basic"**: kontras teks minimal 4.5 banding 1, tidak ada makna yang hanya disampaikan lewat warna, bisa dimainkan tanpa suara, target klik minimal 32 kali 32 piksel, dan tanpa tekanan waktu.
- **Dua bahasa sejak awal.** Semua teks ada di file berkunci, dan game menolak mulai jika satu bahasa punya kunci yang tidak dimiliki bahasa lainnya.
- **File kredit untuk suara** (`assets/audio/CREDITS.md`).
- **File checkpoint sesi** (`production/session-state/active.md`) yang mencatat keadaan pekerjaan saat ini agar sesi bisa dilanjutkan setelah terputus.

Rangkaian tes otomatis saat ini berisi **1003 tes**, semuanya lulus (`.venv/bin/python -m pytest -q tests`).

---

## Di balik layar

Bagian ini untuk pengembang. Setiap subbagian dimulai dengan kata-kata sederhana lalu memberi rincian.

### Peta proyek

| Path | Isinya |
|---|---|
| `src/main.py` | Memulai jendela (kanvas 640x360, diskalakan), menjalankan loop 60 fps, memuat data dan simpanan |
| `src/gamedata.py` | Memuat dan memvalidasi semua file data dan teks |
| `src/savefile.py` | Membaca dan menulis file simpanan |
| `src/drinks.py` | Gelas, pemeriksaan resep, tahan Seduh |
| `src/orders.py` | Hari: pelanggan, pesanan, pergantian, waktu tunggu |
| `src/economy.py` | Uang, stok, tip, peningkatan, isi ulang |
| `src/progression.py` | Level, hal yang terbuka, kalender login harian |
| `src/regulars.py` | Siapa yang berkunjung, persahabatan, bagian cerita |
| `src/game.py` | Koordinator yang memanggil modul di atas secara berurutan |
| `src/screens.py` | `App`, judul, hari, menu, dialog, penanganan event |
| `src/hud.py`, `src/shop.py`, `src/title.py` | Penggambaran layar hari, toko dan judul (hanya tampilan) |
| `src/ui.py` | Tombol, penggeser, seret dan lepas, tumpukan layar, pemuatan gambar |
| `src/audio.py` | Isyarat suara dan putaran musik yang di-stream |
| `assets/data/` | Angka dan isi game dalam bentuk JSON |
| `assets/text/` | `en.json` dan `id.json` |
| `assets/art/`, `assets/audio/`, `assets/fonts/` | Gambar, suara dan musik, font Pixelify Sans |
| `assets/source/` | File kerja (tidak ikut dikemas dalam exe) |
| `tests/unit/`, `tests/integration/` | 19 file tes unit, 7 file tes integrasi |
| `design/` | Dokumen desain game, spesifikasi UX, art bible |
| `docs/` | Keputusan arsitektur dan halaman acuan engine |
| `production/` | Epik, sprint, gate check, QA, playtest, retrospektif |
| `.github/workflows/` | CI: tes, dan build Windows |

### Pemuatan data dan teks

**Dengan kata sederhana.** Hampir semua yang bisa disetel ada di file JSON, dan program memeriksanya dengan teliti saat mulai. Salah ketik menghasilkan pesan yang jelas, bukan crash misterius di kemudian hari.

File di `assets/data/`:

| File | Isi |
|---|---|
| `drinks.json` | Minuman: id, kunci nama, gambar, harga dalam sen, resep |
| `ingredients.json` | Bahan: harga isi ulang, stok maksimum, warna opsional |
| `regulars.json` | Pelanggan tetap: potret, minuman favorit, kunci cerita, pasangan asal opsional |
| `levels.json` | Apa yang dibuka setiap level (minuman, peningkatan, pelanggan tetap, asal) |
| `origins.json` | Asal premium: bahan, harga isi ulang, tambahan harga |
| `upgrades.json` | Peningkatan dan harganya |
| `decorations.json` | Daftar kosong untuk saat ini |
| `settings.json` | Semua angka penyetelan (lihat "Matematika") |

Teks ada di `assets/text/en.json` dan `assets/text/id.json`: satu objek datar berisi kunci ke teks. File data tidak pernah berisi teks pemain, hanya kunci seperti `drink.latte.name`.

**Validasi** (`src/gamedata.py`, `load()`). Saat mulai, program memeriksa:

- Sintaks JSON, dan tidak ada kunci yang berulang dalam satu file.
- Setiap item punya persis kolom yang diwajibkan: kolom yang hilang atau tidak dikenal adalah kesalahan.
- Tipe dan rentang: misalnya harga adalah bilangan bulat 0 atau lebih, `tip_percent` bernilai 1 sampai 100, `base_hold_ms` minimal 100, dan `login_rewards` harus berisi tepat 7 nilai.
- Id memakai huruf kecil, angka, dan garis bawah tunggal.
- Rujukan ada: `favorite_drink` milik pelanggan tetap harus minuman yang nyata, kunci teks harus ada di file teks.
- Level: setiap nomor level adalah 2 atau lebih dan dipakai sekali, sebuah id hanya terdaftar di satu level, dan pelanggan tetap tidak pernah terbuka sebelum minuman favoritnya.
- Minuman tutorial terbuka sejak level 1, dan tidak ada pelanggan tetap yang punya bagian cerita lebih banyak dari `story_thresholds`.
- Kedua bahasa punya kunci yang sama dan `{kolom kosong}` yang sama di setiap teks.

Jika ada masalah, game menampilkan jendela yang menyatakan game tidak bisa memuat file-nya beserta pesannya, alih-alih mulai. Contoh pesan yang dihasilkan kode: `regulars.json: 'regular_b': field 'favorite_drink': unknown id 'mocha'` atau `keys in one language only: hud.hint_serve`.

**Pergantian bahasa.** Kode tidak pernah menyimpan teks pemain. Kode memanggil `GameData.t(key, lang, **blanks)`. Kunci yang tidak dikenal mengembalikan kuncinya sendiri, sehingga celah terlihat dan tidak fatal. Kolom kosong bergaya `{n}` diisi menurut nama (misalnya `Day {n}`). Pengaturan bahasa disimpan. Kedua bahasa diperiksa kecocokannya saat mulai, sehingga pergantian tidak bisa menampilkan teks yang hilang.

**Warna bahan opsional.** Sebuah bahan boleh punya `color` seperti `#5A3A24`. Jika gambarnya tidak ada, rak menampilkan kotak berwarna itu dengan nama di atasnya, dan warna teks dipilih demi kontras.

**Pencarian gambar menurut nama.** Nama gambar seperti `cup_latte` ditemukan di `assets/art/<prefix>/<name>.png`, dengan prefix adalah bagian sebelum garis bawah pertama (`assets/art/cup/cup_latte.png`; lihat `_art_path` di `src/ui.py`). Jika file hilang, game menggambar kotak berlabel (atau untuk beberapa item, bentuk yang digambar lewat kode), sehingga game tetap berjalan selagi gambar masih datang.

### Penyimpanan

**Dengan kata sederhana.** Game menyimpan pada saat yang aman (saat hari berakhir, saat Anda membeli sesuatu, mengambil hadiah, atau mengubah pengaturan). Jika file rusak, game menyimpan salinannya dan mulai dari awal, tidak crash.

Kode: `src/savefile.py`; koordinator `src/game.py` adalah satu-satunya tempat yang memicu penyimpanan status game.

- **Lokasi.** `pygame.system.get_pref_path("VelvetBrew", "VelvetBrew")` ditambah `save.json`. Ini adalah folder data per pengguna milik sistem operasi. Jika folder itu tidak ditemukan, game berjalan dengan penyimpanan mati dan menampilkan pemberitahuan. (Path Windows yang persis belum diperiksa di mesin Windows.)
- **Format.** Teks JSON. Tingkat atas: `version` (saat ini 1), `language`, `sound`, `music_percent`, `sections`. Bagiannya adalah `economy` (uang, total pendapatan, stok, stok dan pilihan asal, peningkatan), `progression` (tanggal klaim terakhir, langkah kalender, level terakhir yang diumumkan), `regulars` (persahabatan dan bagian yang sudah dilihat per pelanggan tetap) dan `orders` (nomor hari).
- **Apa yang memicu penyimpanan.** Akhir hari, setiap pembelian atau isi ulang di toko, pilihan asal, klaim login, Game baru, dan setiap perubahan bahasa, volume musik, atau volume efek (penggeser menyimpan saat dilepas). Hari yang sedang berjalan tidak pernah disimpan.
- **Penulisan aman.** File ditulis dulu ke `save.json.tmp`, di-flush dan di-sync ke disk, lalu dipindahkan menimpa `save.json` dengan `os.replace`, sehingga crash saat menulis tidak bisa meninggalkan simpanan yang setengah tertulis.
- **Validasi saat memuat.** File harus berupa objek JSON dengan versi yang dikenal. Setiap bagian diperiksa oleh modul pemiliknya: tipe yang salah dan angka negatif ditolak, id yang tidak dikenal dibuang, stok dipotong ke maksimumnya, dan asal yang terkunci kembali ke house.
- **File rusak.** Jika seluruh file tidak bisa dibaca, file dipindahkan ke `save.backup.json`, game baru dimulai dan pemberitahuan "Simpanan tidak bisa dibaca. Cadangan disimpan dan game baru dimulai." muncul.
- **Reset sebagian.** Jika hanya sebagian yang rusak, bagian itu kembali ke nilai awalnya, bagian yang baik dipertahankan, salinan file asli ditulis ke `save.backup.json` dan pemberitahuan "Sebagian simpanan tidak bisa dibaca. Cadangan disimpan." muncul.
- **Simpanan lama.** Kolom yang hilang memakai nilai bawaan. Misalnya simpanan tanpa `music_percent` mendapat 40 dari `settings.json`, tanpa pemberitahuan.
- **Saat disk tidak bisa ditulisi.** Jika cadangan tidak bisa ditulis, penyimpanan dimatikan untuk sesi itu dengan pesan "Penyimpanan mati sampai game ditutup." Jika penulisan biasa gagal, pemberitahuan "Game tidak bisa disimpan." muncul dan permainan berlanjut. Uji manual untuk folder hanya-baca di Windows masih terbuka.
- **Uji asap** (`--frames N`) sama sekali tidak memakai file simpanan.

### Matematika

Semua angka berasal dari `assets/data/settings.json` dan file data. Uang disimpan dalam sen utuh (450 ditampilkan sebagai $4.50). `//` berarti pembagian yang dibulatkan ke bawah.

Pengaturan utama: `customers_per_day` 8, `starting_money` 2000, `tip_percent` 20, `tip_floor_percent` 25, `tip_grace_seconds` 30, `tip_fall_seconds` 60, `tip_jar_percent` 125, `storage_percent` 150, `machine_percent` 50, `base_hold_ms` 2000, `brew_drain_ms` 300, `level_first_goal` 2500, `level_goal_growth` 500, `free_refill_drinks` 3, `regular_slots` [3, 6], `story_thresholds` [1, 3, 5], `login_rewards` [200, 200, 300, 300, 400, 400, 1000].

**Harga dengan asal** (`progression.drink_price`). Harga adalah harga dasar minuman ditambah `price_bonus` dari setiap asal yang dipilih, sekali per bahan berapa pun jumlahnya.
Contoh: latte harganya 450. Dengan kopi Gayo (+80) dan susu Lembang (+60), harga jualnya 450 + 80 + 60 = 590 ($5.90).

**Tip** (`economy.Economy.tip`).

```
over    = wait_seconds - tip_grace_seconds
percent = 100                                              if over <= 0
          max(tip_floor_percent, 100 - over*100 // tip_fall_seconds)   otherwise
jar     = tip_jar_percent if the tip jar is owned, else 100
tip     = price * tip_percent * percent * jar // 1000000
```

Contoh: americano (300), tanpa toples. Disajikan setelah 30 detik: 300 * 20 * 100 * 100 // 1000000 = 60 ($0.60). Setelah 60 detik: over adalah 30, percent adalah 100 - 50 = 50, tip adalah 30. Setelah 120 detik: percent akan negatif, jadi batas bawah 25 berlaku, tip adalah 15. Dengan toples tip, kasus pertama menjadi 300 * 20 * 100 * 125 // 1000000 = 75. Pelanggan pertama di hari 1 dihitung 0 detik. Waktu tunggu tidak menghitung waktu jeda. Sajian yang benar dibayar harga + tip, yang juga dihitung ke total pendapatan.

**Tahan Seduh** (`economy.hold_ms`, `drinks.Cup`). Penahanan memerlukan `base_hold_ms` = 2000 ms. Dengan mesin lebih cepat: 2000 * 50 // 100 = 1000 ms. Bilah menampilkan `min(100, held_ms * 100 // hold_ms)`; menahan 500 ms pada mesin biasa menampilkan 25. Setelah dilepas terlalu cepat, bilah meluncur mundur sebesar `dt_ms * hold_ms // brew_drain_ms` per frame, sehingga bilah penuh habis dalam sekitar 300 ms.

**Persahabatan dan cerita** (`regulars.py`). Setiap sajian benar kepada pelanggan tetap menambah 1. Bagian yang terbuka = jumlah `story_thresholds` yang paling banyak sama dengan persahabatan, dibatasi oleh jumlah bagian cerita pelanggan tetap itu. Dengan persahabatan 3 dan 1 bagian sudah dilihat, 2 bagian terbuka, jadi bagian 2 ditampilkan. Slot pelanggan tetap pada hari `d`: dengan `visits = min(usable slots, unlocked regulars)`, slot ke-j mendapat pelanggan tetap bernomor `((d - 1) * visits + j) mod regular_count`. Dengan tiga pelanggan tetap dan slot 3 dan 6, hari 1 adalah dua pelanggan tetap pertama, hari 2 adalah yang ketiga dan yang pertama.

**Target level** (`progression.goal`).

```
goal(n) = level_first_goal*(n-1) + level_goal_growth*(n-1)*(n-2)//2
```

goal(2) = 2500, goal(3) = 5000 + 500 = 5500, goal(4) = 7500 + 1500 = 9000, goal(5) = 13000, goal(6) = 17500 sen. Levelnya adalah `n` tertinggi dengan `goal(n) <= total earned`. Bilah level menampilkan `(total - goal(level)) * 100 // (goal(level+1) - goal(level))`. Contoh: total 6000 adalah level 3 dan bilahnya (6000 - 5500) * 100 // 3500 = 14. Pengeluaran tidak menurunkannya, karena yang dipakai adalah total pendapatan. Apa yang dibuka setiap level ada di `assets/data/levels.json`.

**Kalender login.** `claim(today)` diizinkan jika tanggal klaim terakhir yang tersimpan berbeda dari hari ini. Ia membayar `login_rewards[step]` dan mengatur `step = (step + 1) mod 7`. Hadiahnya 200, 200, 300, 300, 400, 400 dan 1000 sen. Tanggal diambil dari jam komputer, jadi mengubah jam bisa membuat klaim lagi (ini diterima dalam desain). Hadiah hanya menambah uang, tidak menambah total pendapatan.

**Stok, isi ulang dan gudang.** Setiap bahan mulai penuh pada `stock_max` 20; asal premium mulai dari 0. Isi ulang membeli satu unit dengan harga sumber yang dipilih (misalnya kopi 50, Gayo 90). Isi ulang semua berbiaya jumlah dari `(max - units) * price`. Contoh: susu 5 dari 20 berbiaya 15 * 40 = 600. Gudang lebih besar mengalikan maksimum: 20 * 150 // 100 = 30. Pembelian ditolak selama hari berjalan. Harga peningkatan: mesin lebih cepat 4500, gudang lebih besar 4000, toples tip 2500.

**Isi ulang gratis.** Di awal hari, jika tidak ada minuman terbuka yang bisa diselesaikan dengan uang yang dimiliki, minuman termurah mendapat stok house yang dinaikkan menjadi `min(max, qty * free_refill_drinks)` per bahan. Untuk americano itu 3 kopi dan 3 air. Uang tidak berubah.

### Arsitektur

**Dengan kata sederhana.** Aturan game (apa itu minuman, bagaimana tip bekerja) tidak tahu soal layar. Sebuah koordinator memanggil aturan dalam urutan tetap dan mengembalikan daftar "hal yang terjadi". Layar mengubah daftar itu menjadi gambar dan suara. Karena itu, hampir semuanya bisa diuji tanpa membuka jendela.

Keputusan dicatat di `docs/architecture/adr-0001-python-pygame-ce.md` sampai `adr-0004-audio-playback.md`.

```
 main.py  ->  screens.App  ->  game.Game  ->  drinks / orders / economy / progression / regulars
                  |                |
                  |                +-> savefile.SaveStore (reads gamedata, owns the save)
                  +-> hud / shop / title (draw only), ui (widgets), audio
```

- **App dan tumpukan layar** (`screens.App`, `ui.Stack`). App memegang bahasa, penyimpan save, dan tumpukan lapisan: layar dasar (judul, hari atau toko) dengan lapisan tambahan di atasnya (menu, konfirmasi, pemberitahuan, cerita, resep). Hanya lapisan teratas yang menerima input, dan lapisan yang menjeda akan menjeda hari.
- **Koordinator game** (`src/game.py`). `Game` memiliki Day, Cup, Economy, Progression dan Regulars. Ia tidak mengimpor pygame, tidak membaca jam (waktu datang sebagai milidetik, tanggal sebagai argumen) dan menerima sumber acaknya sebagai argumen, sehingga tes bisa diulang. Ia tidak punya aturan sendiri: ia hanya meneruskan nilai antar modul. Hanya ia yang memicu penyimpanan.
- **Event.** Setiap pemanggilan yang mengubah status mengembalikan daftar catatan kecil yang dibekukan: `Served`, `Paid`, `UnitAdded`, `CustomerArrived`, `Brewed`, `FriendshipGrew`, `StoryDue`, `DayStarted`, `DayEnded`, `LoginClaimed` dan lainnya. `App.apply` meneruskan masing-masing ke `App.emit(name, **payload)`, yang mencatatnya, memutar isyarat suara jika suara menyala, lalu memperbarui apa yang ada di layar. Layar juga mengeluarkan event miliknya sendiri (`restock`, `origin`, `brew_start`).
- **Isyarat suara.** Sebuah tabel memetakan nama event ke file isyarat (`UnitAdded` ke `pour`, `DayEnded` ke `day_end`, dan seterusnya). `Audio` mengantrekan isyarat dengan jeda kecil di antaranya, dan diam jika file atau perangkat audio tidak ada. Musik di-stream dari `music.ogg`, diskalakan oleh penggeser Musik dan diturunkan saat cerita terbuka.
- **Pengujian.** pytest, 1003 tes. Modul aturan diuji langsung dengan nilai biasa. Tes bersifat deterministik (tidak ada keacakan tanpa seed atau jam sungguhan). CI mengatur `SDL_VIDEODRIVER=dummy` dan `SDL_AUDIODRIVER=dummy` sehingga layar bisa dibuat tanpa tampilan atau kartu suara.
- **Build Windows** (`.github/workflows/build-windows.yml`). Pada setiap push ke `main` (dan pull request), runner Windows memasang paket yang dikunci versinya, menjalankan semua tes, mengemas `src/main.py` dengan PyInstaller sebagai satu file (`--onefile --windowed`, nama `VelvetBrew`, membundel `assets/data`, `assets/text`, `assets/fonts`, `assets/art` dan `assets/audio`), menjalankan exe hasil build dengan `--frames 30` dan gagal jika tidak keluar dengan bersih, lalu mengunggah `VelvetBrew.exe` sebagai artefak `VelvetBrew-windows`. Alur kerja kedua (`tests.yml`) menjalankan tes di Linux.

---

## Menjalankan dan membangun

**Dari sumber** (Python 3.12):

```
python3.12 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python src/main.py
```

(Di Windows gunakan `.venv\Scripts\python`.) Opsi yang berguna: `--frames 30` menjalankan 30 frame lalu keluar (uji asap, tanpa file simpanan) dan `--screenshot out.png` menyimpan frame terakhir.

**Jalankan tes:**

```
.venv/bin/python -m pytest -q tests
```

**Exe Windows.** PyInstaller tidak bisa membuat exe Windows dari Mac, jadi exe berasal dari alur kerja GitHub Actions "Build Windows": buka jalannya alur kerja itu dan unduh artefak `VelvetBrew-windows`. Opsi yang sama ada di `VelvetBrew.spec` untuk membangun di mesin Windows.

**"Windows protected your PC".** Exe belum ditandatangani kode, jadi Windows SmartScreen bisa memberi peringatan saat pertama kali dibuka. Pilih "More info", lalu "Run anyway". Beri tahu pengunjung dan anggota tim tentang hal ini sebelum expo.

**Simpanan** ditulis ke folder data per pengguna milik sistem operasi (lihat "Penyimpanan"). Untuk mulai dari awal, gunakan Menu, lalu Game baru, atau hapus `save.json` di sana.

**Tombol demo.** Di layar judul, F9 membuat hadiah harian berikutnya bisa diambil lagi. Ini adalah tombol tersembunyi untuk demo.

---

## Kredit dan lisensi

- **Font:** Pixelify Sans, di bawah SIL Open Font License. Lihat `assets/fonts/OFL.txt`.
- **Suara dan musik:** setiap file dibuat oleh tim atau merupakan versi bebas hak cipta yang ditemukan tim. Lihat `assets/audio/CREDITS.md`.
- **Pixel art dan gambar:** dibuat oleh tim, atau versi bebas hak cipta yang ditemukan tim.
- **Pustaka:** pygame-ce 2.5.8, dikemas dengan PyInstaller 6.22.3.
