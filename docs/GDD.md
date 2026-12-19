# Game Design Document — Orbbound: Heirs of Lumen

> Versi 0.2 · 19 Des 2026 · pasangan dari [PLAN.md](PLAN.md)
> Konsep Nusantara (arsip, tidak dipakai): [GDD-nusantara.md](GDD-nusantara.md)
> **Asumsi** (bisa diubah): tema fantasi orisinal, combat action-lite + auto-target, level 1–30 untuk v1, 3 kelas.
> Semua angka adalah nilai awal untuk balancing. Nanti dipindah ke `ReplicatedStorage/Shared/Config`.

---

## Daftar isi
1. [Dunia & Story](#1-dunia--story)
2. [Misi (Quest)](#2-misi-quest)
3. [Karakter yang Bisa Dimainkan (Kelas)](#3-karakter-yang-bisa-dimainkan-kelas)
4. [NPC](#4-npc)
5. [Sistem Orb](#5-sistem-orb)
6. [Monster & Boss](#6-monster--boss)
7. [Gameplay](#7-gameplay)
8. [Senjata](#8-senjata)
9. [Item](#9-item)
10. [Clan & Clan War](#10-clan--clan-war)
11. [Leaderboard](#11-leaderboard)
12. [Jual Beli & Gift antar Pemain](#12-jual-beli--gift-antar-pemain)

---

## 1. Dunia & Story

### 1.1 Dunia: Lumareth
Lumareth adalah benua yang dulu diterangi **Inti Lumen**, kristal raksasa yang melayang di langit. Inti Lumen menjaga musim, sihir, dan kehidupan tetap seimbang.

300 tahun lalu, pada peristiwa **Malam Retak**, Inti Lumen pecah. Pecahannya jatuh ke seluruh Lumareth sebagai **Orb**, bola cahaya kecil yang menyimpan kekuatan elemen. Makhluk yang menyerap Orb tanpa kendali berubah menjadi **Hollow**: buas, berkulit retak, dan bersinar ungu redup.

Hanya segelintir orang, para **Pewaris Lumen**, yang bisa beresonansi dengan Orb tanpa ikut rusak. Pemain adalah salah satunya.

### 1.2 Konflik utama
**Ordo Senja**, sekte yang dipimpin **Vael Sang Gerhana**, mengumpulkan Orb untuk menyatukan kembali Inti Lumen. Tujuannya bukan memulihkan cahaya, melainkan membuat Lumareth berada dalam **senja abadi**: dunia tanpa siang dan malam, di mana hanya Ordo yang memegang kekuatan.

### 1.3 Wilayah v1
| Wilayah | Level | Elemen dominan | Suasana |
|---|---|---|---|
| **Lumenhaven** (kota hub) | – | – | Kota batu putih di bawah reruntuhan menara Inti Lumen; lentera kristal, pasar ramai |
| **Hutan Sylvara** | 1–10 | Alam | Hutan raksasa berkabut emas, akar bercahaya, sungai jernih |
| **Gurun Amber** | 10–20 | Api | Bukit pasir jingga, reruntuhan kuil, langit senja ungu |
| **Puncak Frostveil** | 20–30 | Es | Pegunungan bersalju, aurora, kristal es biru |
| Dungeon **Reruntuhan Inti** | 15+ | Netral | Ruang bawah tanah kuno di bawah Lumenhaven |
| Dungeon **Benteng Senja** | 28+ | Senja | Markas Ordo Senja di tebing Frostveil |

### 1.4 Alur cerita v1

**Prolog: Kebangkitan** (Lv 1–2)
Pemain terbangun di reruntuhan tepi Hutan Sylvara saat sebuah Orb jatuh dan menyatu dengan tubuhnya. Tetua Maren menemukannya, mengajari dasar bertarung dan resonansi Orb, lalu membawanya ke Lumenhaven. *(Ini sekaligus tutorial.)*

**Babak 1: Akar yang Membusuk** (Lv 2–10)
Hollow menyebar di Hutan Sylvara. Bersama pengintai **Lyra**, pemain menemukan bahwa pohon purba **Gorvak** menyerap Orb besar dan menjadi Hollow. Di dekatnya ada jejak Ordo Senja yang sengaja "menanam" Orb untuk dipanen kembali. Gorvak dikalahkan, dan Orb besarnya diamankan di Altar Lumenhaven.

**Babak 2: Karavan di Pasir Bara** (Lv 10–20)
Karavan pedagang **Sahra** hilang di Gurun Amber. Pemain menemukan perampok Ordo Senja yang memburu Orb di kuil-kuil tua. Pemain juga bertemu **Kael**, Pewaris Lumen lain yang bekerja untuk Ordo karena percaya cahaya Lumen hanya membawa perang. Di sarang **Ratu Sekhra**, pemain merebut pecahan kedua, sementara Kael membawa kabur sebagiannya.

**Babak 3: Nyanyian Es** (Lv 20–30)
Pecahan terbesar dijaga naga es **Nivalis** di Puncak Frostveil. Terungkap rahasia bahwa **Tetua Maren dulu adalah anggota Ordo Senja** yang membelot setelah Malam Retak. Kael mulai ragu setelah melihat kekejaman Komandan **Ravek**. Setelah Nivalis dikalahkan, Vael muncul dan merebut pecahan itu. Kael berbalik membantu pemain kabur.

**Akhir v1: Gerhana Pertama** (Lv 30)
Vael memanggil **Kolosus Gerhana** dari pecahan yang dikumpulkan, dan raksasa itu menyerang Lumenhaven secara berkala (**World Boss**). Cerita berakhir terbuka sebagai jembatan ke update berikutnya (wilayah baru, Lv 30+).

### 1.5 Tema cerita
- **Cahaya vs senja bukan baik vs jahat mutlak.** Maren dan Kael menunjukkan bahwa orang bisa memilih ulang jalannya.
- **Kekuatan harus dikendalikan.** Orb tanpa kendali melahirkan Hollow, dan ini terhubung langsung ke mekanik Orb pemain.

---

## 2. Misi (Quest)

### 2.1 Jenis misi
| Jenis | Ikon | Keterangan |
|---|---|---|
| **Utama** (MQ) | ⭐ emas | Menggerakkan cerita, membuka wilayah & fitur |
| **Sampingan** (SQ) | ❗ biru | Cerita kecil NPC, hadiah gear/orb |
| **Harian** | 📋 | 3 misi acak tiap hari dari papan misi, reset 00:00 WIB |
| **Mingguan** | 📜 | 1 misi besar (mis. clear dungeon 3x) |
| **Clan** | 🛡️ | Misi clan harian & mingguan, menambah Clan EXP (lihat §10) |

Bentuk tujuan: **Kalahkan** X, **Kumpulkan** item, **Antar/Bicara** ke NPC, **Jelajahi** lokasi, **Kawal** NPC, **Selesaikan** dungeon, **Gunakan** fitur (mis. pasang orb).

### 2.2 Misi utama
| ID | Judul | Lv | Pemberi | Tujuan | Hadiah |
|---|---|---|---|---|---|
| MQ-01 | Cahaya yang Jatuh | 1 | – | Bangun, ikuti cahaya Orb, gerak & kamera (tutorial) | 50 EXP |
| MQ-02 | Pelajaran Pertama | 1 | Tetua Maren | Kalahkan 5 Lendir Lumut, pakai skill pertama | 120 EXP, Ramuan HP Kecil ×5 |
| MQ-03 | Jalan ke Lumenhaven | 2 | Tetua Maren | Kawal Maren ke kota, kenali NPC fungsi | 200 EXP, 100 Gold |
| MQ-04 | Resonansi | 3 | Tetua Maren | Pasang Orb pertama di Altar | Orb Hijau I |
| MQ-05 | Pengintai Sylvara | 4 | Lyra | Temui Lyra di pos hutan, kalahkan 8 Serigala Duri | 600 EXP, Busur/Pedang/Tongkat Besi (sesuai kelas) |
| MQ-06 | Spora Beracun | 6 | Lyra | Kumpulkan 6 Kantung Spora dari Jamur Spora | 1.000 EXP, Ramuan Penawar ×3 |
| MQ-07 | Jejak Berjubah | 8 | Lyra | Selidiki 3 kamp Ordo Senja tersembunyi | 1.600 EXP, Orb Merah I |
| MQ-08 | Akar Tua | 10 | Lyra | Kalahkan **Gorvak si Akar Tua** | 3.000 EXP, Taring Gorvak/Busur Akar/Tongkat Getah (pilih), buka Gurun Amber |
| MQ-09 | Karavan yang Hilang | 11 | Sahra | Cari jejak karavan di Gurun Amber | 3.500 EXP |
| MQ-10 | Perampok Senja | 13 | Sahra | Kalahkan 10 Perampok Senja, rebut peta kuil | 4.500 EXP, Set Pasir Amber (helm) |
| MQ-11 | Pewaris Lain | 15 | – | Temui Kael di Kuil Matahari (cutscene + duel singkat) | 5.500 EXP, buka Dungeon Reruntuhan Inti |
| MQ-12 | Gema di Bawah Kota | 16 | Kapten Doran | Selesaikan Dungeon **Reruntuhan Inti** | 6.500 EXP, Token Dungeon ×20 |
| MQ-13 | Sarang Ratu | 20 | Sahra | Kalahkan **Ratu Sekhra** | 9.000 EXP, senjata Epic pilihan, buka Frostveil |
| MQ-14 | Pos Terakhir | 21 | Ulfar | Capai Pos Frostveil, nyalakan 3 obor penghangat | 10.000 EXP |
| MQ-15 | Rahasia Maren | 23 | Tetua Maren | Baca jurnal lama Maren (flashback Malam Retak) | 11.000 EXP, Orb Biru II |
| MQ-16 | Keraguan Kael | 25 | Kael | Bantu Kael menyelamatkan penduduk dari Ravek | 13.000 EXP, buka skill Ultimate |
| MQ-17 | Nyanyian Nivalis | 30 | Ulfar | Kalahkan **Nivalis Naga Es** | 20.000 EXP, Orb Kuning III |
| MQ-18 | Gerhana Pertama | 30 | Tetua Maren | Bertahan di serangan pertama Kolosus Gerhana | Gelar "Pelindung Lumenhaven", buka World Boss & Dungeon Benteng Senja |

### 2.3 Contoh misi sampingan
| ID | Judul | Lv | Pemberi | Ringkasan | Hadiah |
|---|---|---|---|---|---|
| SQ-01 | Kucing Pak Tobi | 2 | Tobi | Temukan kucing yang kabur di atap kota (jelajah/parkour) | Kosmetik topi kucing |
| SQ-02 | Kayu untuk Bram | 5 | Bram | Kumpulkan 10 Kayu Sylvara | Batu Penguat ×3 |
| SQ-03 | Lagu Sungai | 7 | Penyair Elio | Kunjungi 4 batu bernyanyi di Sylvara | Emote "Bersiul" |
| SQ-04 | Air untuk Karavan | 12 | Sahra | Antar 5 Kantung Air ke unta yang tersesat | Mount kosmetik (v1.1) / 2.000 Gold |
| SQ-05 | Golem yang Kesepian | 17 | Arkeolog Nira | Kalahkan Golem Batu Pasir tanpa merusak 3 pilar | Orb Kuning II |
| SQ-06 | Bulu Rubah | 22 | Ulfar | Kumpulkan 8 Bulu Rubah Salju | Jubah Frostveil (kosmetik) |
| SQ-07 | Surat untuk Kael | 26 | Lyra | Antar surat Lyra ke Kael | Cerita tambahan, 5.000 EXP |

### 2.4 Pool misi harian (3 acak per hari)
- Kalahkan 30 monster di wilayah sesuai level → 15% EXP level, 500 Gold
- Kalahkan 1 elite → Batu Penguat ×2
- Kumpulkan 15 material wilayah → 800 Gold
- Selesaikan 1 dungeon → Token Dungeon ×10
- Enhance gear 1x → Serpihan Lumen ×5
- Ikut party dan kalahkan 20 monster bersama → 20% bonus EXP 30 menit

**Bonus selesai 3/3:** Peti Harian (Gold + Serpihan Lumen + peluang Orb).

---

## 3. Karakter yang Bisa Dimainkan (Kelas)

Pemain memakai **avatar Roblox sendiri** (penampilan bebas). Kelas dipilih di Prolog dan bisa diganti di Lumenhaven (biaya Gold, dengan cooldown 24 jam).

### 3.1 Ringkasan kelas
| Kelas | Peran | Senjata | Kelebihan | Kekurangan |
|---|---|---|---|---|
| **Vanguard** | Tank / melee | Pedang besar | HP & DEF tinggi, taunt, crowd control | Jangkauan pendek, lambat |
| **Ranger** | DPS jarak jauh | Busur | Damage & crit tinggi, gesit | HP rendah |
| **Mystic** | Sihir / support | Tongkat | Heal & shield party, AoE sihir | DEF rendah, damage tunggal sedang |

### 3.2 Stat dasar & pertumbuhan per level
| Stat | Vanguard | Ranger | Mystic |
|---|---|---|---|
| HP | 220 (+28/lv) | 160 (+18/lv) | 150 (+17/lv) |
| ATK | 18 (+2.5/lv) | 20 (+3.0/lv) | 19 (+2.8/lv) |
| DEF | 14 (+2.0/lv) | 8 (+1.1/lv) | 7 (+1.0/lv) |
| Crit Rate | 5% | 12% | 6% |
| Kecepatan | 16 | 18 | 17 |

> Tidak ada mana: skill hanya dibatasi cooldown, lebih sederhana untuk HP.

### 3.3 Skill
Slot: **1 serangan dasar + 4 skill + Ultimate (Lv 25)**. Ada 5 skill aktif per kelas, dan pemain memilih 4 untuk dipasang.

**Vanguard**
| # | Skill | Buka | CD | Efek |
|---|---|---|---|---|
| – | Serangan Dasar | 1 | – | Combo 3 tebasan, 100/110/140% ATK |
| 1 | Tebasan Badai | 1 | 6 dtk | Tebasan busur 180° di depan, 180% ATK |
| 2 | Terjang Perisai | 3 | 10 dtk | Dash 8 stud, 120% ATK, stun 1 dtk |
| 3 | Raungan Baja | 6 | 18 dtk | Taunt musuh radius 10 stud selama 4 dtk, DEF +30% 5 dtk |
| 4 | Lompatan Gempa | 10 | 14 dtk | Lompat ke target, AoE 220% ATK + slow 30% 2 dtk |
| 5 | Darah Ksatria | 15 | 25 dtk | Pulihkan 15% HP maks dalam 5 dtk |
| U | **Amukan Titan** | 25 | 60 dtk | 8 dtk: ATK +40%, serangan dasar jadi AoE, kebal knockback |

**Ranger**
| # | Skill | Buka | CD | Efek |
|---|---|---|---|---|
| – | Serangan Dasar | 1 | – | Tembak panah cepat, 90% ATK, jarak 40 stud |
| 1 | Panah Tembus | 1 | 5 dtk | Panah lurus menembus semua musuh, 200% ATK |
| 2 | Hujan Panah | 3 | 12 dtk | Area 8 stud selama 3 dtk, 60% ATK per 0,5 dtk |
| 3 | Salto Mundur | 6 | 8 dtk | Lompat mundur 10 stud (i-frame), tembakan berikutnya pasti crit |
| 4 | Jerat Akar | 10 | 15 dtk | Pasang jebakan, musuh terkena root 2,5 dtk + 150% ATK |
| 5 | Mata Elang | 15 | 20 dtk | Crit Rate +25% dan jarak +20% selama 6 dtk |
| U | **Bintang Jatuh** | 25 | 60 dtk | Panah ke langit, 1 dtk kemudian ledakan area 12 stud, 600% ATK |

**Mystic**
| # | Skill | Buka | CD | Efek |
|---|---|---|---|---|
| – | Serangan Dasar | 1 | – | Proyektil cahaya, 95% ATK, jarak 35 stud |
| 1 | Bola Lumen | 1 | 4 dtk | Bola cahaya meledak kecil, 170% ATK |
| 2 | Lingkar Penyembuh | 3 | 16 dtk | Lingkaran 10 stud selama 5 dtk, sekutu pulih 4% HP maks/dtk |
| 3 | Rantai Petir | 6 | 9 dtk | Petir memantul ke 3 musuh, 140% ATK masing-masing |
| 4 | Perisai Aether | 10 | 18 dtk | Perisai ke diri/sekutu terdekat, menyerap 20% HP maks, 6 dtk |
| 5 | Kilau Pindah | 15 | 10 dtk | Teleport 12 stud ke arah joystick (i-frame) |
| U | **Badai Aether** | 25 | 60 dtk | Channel 4 dtk: 120% ATK tiap 0,5 dtk di area 14 stud, sekutu di area pulih 3%/dtk |

---

## 4. NPC

### 4.1 NPC cerita
| Nama | Peran | Lokasi | Kepribadian | Rahasia/Arc |
|---|---|---|---|---|
| **Tetua Maren** | Mentor, penjaga Altar Orb | Lumenhaven | Tenang, bijak, sering menghindari pertanyaan tentang masa lalunya | Mantan anggota Ordo Senja; membelot setelah Malam Retak |
| **Lyra** | Pengintai hutan | Pos Sylvara | Ceria, cepat, tidak sabaran | Kakaknya hilang dan menjadi Hollow (bahan cerita v2) |
| **Kapten Doran** | Komandan penjaga kota | Gerbang Lumenhaven | Tegas, protektif | Ragu mempercayai Pewaris Lumen |
| **Sahra** | Pedagang & pemandu karavan | Oasis Amber | Cerdik, humoris, suka tawar-menawar | Punya utang pada Ordo Senja |
| **Kael** | Rival, Pewaris Lumen | Gurun → Frostveil | Dingin, idealis | Bekerja untuk Ordo, lalu berbalik di Babak 3 |
| **Ulfar** | Penjaga pos utara | Pos Frostveil | Pendiam, setia | Pernah selamat dari serangan Nivalis |
| **Vael Sang Gerhana** | Pemimpin Ordo Senja (antagonis utama) | Benteng Senja | Karismatik, yakin dirinya penyelamat | Dulu sahabat Maren |
| **Komandan Ravek** | Tangan kanan Vael (antagonis) | Frostveil / Benteng Senja | Kejam, ambisius | Boss Dungeon Benteng Senja |

### 4.2 NPC fungsi (Lumenhaven)
| NPC | Fungsi |
|---|---|
| **Bram** (pandai besi) | Enhance gear, craft senjata/armor, perbaikan |
| **Mira** (toko ramuan) | Jual consumable, beli item sampah |
| **Tobi** (bank) | Penyimpanan bersama antar karakter, 40 slot awal |
| **Lysa** (Pengurus Pasar) | Pasar Lumenhaven: pasang & beli barang antar pemain (§12.4) |
| **Kotak Surat** (di depan bank) | Ambil hadiah dari pemain lain, hasil penjualan pasar, dan hadiah sistem (§12.6) |
| **Altar Orb** (dijaga Maren) | Pasang/lepas Orb, gabung Orb, lihat bonus resonansi |
| **Seren** (Master Clan) | Buat/gabung clan, misi clan, toko clan, kas clan |
| **Komandan Hira** (Arena Perang) | Menu Clan War (matching & room), toko Lencana Perang, riwayat perang |
| **Papan Misi** | Misi harian & mingguan |
| **Penjaga Portal** | Teleport ke waypoint yang sudah dibuka |
| **Penukar Token** | Tukar Token Dungeon dengan gear/Orb |
| **Butik Lumen** | Toko kosmetik (Permata/Robux) dan Koleksi Butik: senjata & armor Robux dengan stat setara item gratis (§8.6) |
| **Pelatih Kelas** | Ganti kelas, reset pilihan skill, latihan dummy |

### 4.3 NPC ambient
Penduduk kota (anak bermain, pedagang buah, penjaga patroli), pengelana di pos-pos wilayah. Mereka hanya berjalan memakai jalur tetap dan punya 1–2 baris dialog. Animasinya dimatikan saat jauh dari pemain (hemat performa).

---

## 5. Sistem Orb

Orb adalah pecahan Inti Lumen, inti identitas game ini. Orb menghubungkan cerita dengan progresi.

### 5.1 Slot
- 3 slot Orb, dibuka di Lv **3** (MQ-04), **12**, dan **20**.
- Pasang/lepas Orb hanya di Altar Orb atau dengan item *Kristal Altar Portabel*.

### 5.2 Jenis Orb
| Orb | Elemen | Bonus utama (Tier I → V) |
|---|---|---|
| 🔴 **Merah** | Api | ATK +3% → +15%; serangan memberi efek terbakar (Tier III+) |
| 🔵 **Biru** | Es | DEF +4% → +20%; peluang slow musuh saat terkena hit |
| 🟢 **Hijau** | Alam | Regen HP 0,5% → 2,5%/dtk saat tidak bertarung, +heal diterima |
| 🟡 **Kuning** | Petir | Kecepatan +2% → +10%, CD skill −2% → −10% |
| ⚪ **Putih** | Cahaya | Hadiah cerita: damage ke musuh Senja +10% → +30% |
| 🟣 **Ungu** | Senja | Langka: Crit Damage +10% → +50%, **tetapi** HP maks −5% → −15% |

### 5.3 Tier & penggabungan
- Tier **I–V**. Gabungkan **3 Orb sama (jenis & tier)** + Serpihan Lumen di Altar menjadi 1 Orb tier berikutnya.
- Biaya: I→II 10 Serpihan, II→III 30, III→IV 80, IV→V 200 + 1 Inti Retak (drop boss).

### 5.4 Resonansi (bonus set)
| Kombinasi | Bonus |
|---|---|
| 2 Orb warna sama | +5% elemen tersebut |
| 3 Orb warna sama | **Resonansi Penuh**: serangan dasar ke-5 memicu ledakan elemen 150% ATK |
| Merah + Biru + Kuning | **Trinitas**: semua stat +4% |
| Putih + Ungu | **Gerhana**: Crit Rate +10%, tetapi menerima damage +5% |

### 5.5 Elemen & keunggulan
Siklus keunggulan: **Api → Alam → Petir → Es → Api** (yang di kiri unggul atas yang di kanan). **Cahaya ⇄ Senja** saling unggul.

- Elemen serangan pemain = warna Orb terbanyak yang terpasang (seri → elemen netral).
- Unggul: damage **+20%**. Kalah: damage **−10%**.
- Contoh: di Hutan Sylvara (Alam), Orb Merah unggul. Di Gurun Amber (Api), Orb Biru unggul. Di Frostveil (Es), Orb Merah unggul. Pemain terdorong mengganti Orb sesuai wilayah.

---

## 6. Monster & Boss

Rumus awal: **HP monster = HP dasar × (1 + 0,18 × (level − 1))**, **ATK = ATK dasar × (1 + 0,12 × (level − 1))**.

### 6.1 Hutan Sylvara (Alam, Lv 1–10)
| Monster | Lv | Tipe | Perilaku | Drop |
|---|---|---|---|---|
| Lendir Lumut | 1–3 | Biasa | Pasif, lompat lambat | Lendir Lumut, Gold |
| Serigala Duri | 3–6 | Biasa | Agresif, datang berkelompok 3 | Kulit Serigala, Taring |
| Jamur Spora | 5–8 | Biasa | Diam, tembak spora racun jarak jauh | Kantung Spora |
| Pengintai Senja | 7–9 | Biasa | Humanoid, menghindar, lempar belati | Kain Senja, peluang Orb I |
| **Beruang Akar** | 8 | Elite | Serangan berat bisa ditebak (ancang-ancang 1 dtk) | Kayu Inti, Batu Penguat, peluang gear Rare |
| **Gorvak si Akar Tua** | 10 | Boss lapangan | Lihat 6.5 | Taring Gorvak, Orb Hijau II, Inti Retak (5%) |

### 6.2 Gurun Amber (Api, Lv 10–20)
| Monster | Lv | Tipe | Perilaku | Drop |
|---|---|---|---|---|
| Kumbang Pasir | 10–13 | Biasa | Menggali, muncul di bawah pemain | Cangkang Kumbang |
| Kalajengking Bara | 12–16 | Biasa | Sengat membakar | Ekor Bara |
| Perampok Senja | 13–17 | Biasa | Berkelompok, ada pemanah & petarung | Kain Senja, Gold besar |
| Roh Fatamorgana | 16–19 | Biasa | Berkedip/teleport, ilusi palsu | Debu Fatamorgana |
| **Golem Batu Pasir** | 18 | Elite | Lambat, armor tebal, titik lemah di punggung | Inti Golem, peluang gear Epic |
| **Ratu Sekhra** | 20 | Boss lapangan | Lihat 6.5 | Penjagal Sekhra / Busur Sengat / Tongkat Bara, Orb Merah II |

### 6.3 Puncak Frostveil (Es, Lv 20–30)
| Monster | Lv | Tipe | Perilaku | Drop |
|---|---|---|---|---|
| Rubah Salju | 20–23 | Biasa | Cepat, serang lalu kabur | Bulu Rubah Salju |
| Gargoyle Kristal | 22–26 | Biasa | Terbang rendah, menukik | Kristal Es |
| Penyihir Es Senja | 24–28 | Biasa | Membekukan area, memanggil dinding es | Kain Senja, Orb Biru I–II |
| Yeti Hollow | 26–29 | Biasa | Lempar bongkahan salju besar | Bulu Yeti |
| **Raksasa Es** | 28 | Elite | Hentakan area, membuat lantai licin | Inti Beku, peluang gear Epic |
| **Nivalis Naga Es** | 30 | Boss lapangan | Lihat 6.5 | Murka Nivalis / Napas Nivalis / Tongkat Aurora (Legendary 2%), Orb Kuning III |

### 6.4 Dungeon & World Boss
| Nama | Lv | Pemain | Isi | Boss |
|---|---|---|---|---|
| **Reruntuhan Inti** | 15+ | 1–4 | 3 ruang: konstruk penjaga, puzzle tombol cahaya, arena | **Arkon Sang Penjaga**: golem kuno, fase laser berputar |
| **Benteng Senja** | 28+ | 2–4 | 4 ruang: prajurit Ordo, jebakan, penyihir, arena | **Komandan Ravek**: duelist cepat, fase memanggil bayangan |
| **Kolosus Gerhana** (World Boss) | 30 | Semua di server | Muncul di alun-alun Lumenhaven pukul 12:00, 19:00, 21:00 WIB | HP dibagi bersama, hadiah berdasarkan kontribusi |

### 6.5 Mekanik boss (contoh)
**Gorvak si Akar Tua** (Lv 10)
- Fase 1 (100–50%): hentakan akar memanjang (garis merah peringatan 1 dtk), sapuan cabang.
- Fase 2 (<50%): memanggil 3 Bibit Hollow; selama bibit hidup, Gorvak pulih 1% HP/dtk. Ada area akar berduri yang menyebar di lantai.
- Pelajaran: menghindari telegraph, prioritas target (add).

**Ratu Sekhra** (Lv 20)
- Menggali ke bawah pasir lalu muncul dengan sengatan area.
- Fase 2: lantai pasir hisap (zona lambat), memanggil Kalajengking Bara.
- Fase 3 (<20%): mengamuk, kecepatan +30%.

**Nivalis Naga Es** (Lv 30)
- Napas es kerucut, sapuan ekor ke belakang, terbang lalu menghujani bongkahan es.
- Fase 2: membekukan arena; pemain harus berdiri dekat **obor penghangat** (terhubung ke MQ-14) agar tidak beku.

> Semua serangan boss punya **telegraph jelas** (area merah di lantai), penting agar adil di layar HP kecil.

---

## 7. Gameplay

### 7.1 Core loop
```
Terima misi → Jelajah & bertarung → Dapat EXP, Gold, gear, Orb, material
     ↑                                              ↓
Wilayah & dungeon baru ← Naik level ← Enhance gear, gabung Orb, ganti build
```
**Sesi pendek HP (10–15 menit):** misi harian 3/3 → 1 dungeon → enhance → keluar.
**Sesi panjang:** cerita utama, farming elite/boss, clan war, world boss, menempa item eksklusif.

### 7.2 Kontrol (HP)
- **Kiri:** joystick gerak. **Kanan:** tombol Serang besar, 4 tombol skill melingkar, tombol Dodge, tombol Ultimate.
- **Auto-target:** serangan mengunci musuh terdekat di depan; ketuk musuh untuk ganti target.
- **Dodge:** guling 6 stud, i-frame 0,4 dtk, CD 3 dtk.
- PC: WASD + mouse, skill 1–4, Q = dodge, R = ultimate. Gamepad didukung lewat Input Action System.

### 7.3 Rumus combat
```
Damage   = ATK × Multiplier skill × (100 / (100 + DEF target)) × Elemen × Crit × Variasi
Elemen   = 1,20 (unggul) | 0,90 (kalah) | 1,00 (netral)
Crit     = 1,5 (+ bonus Crit Damage) jika crit, selain itu 1
Variasi  = acak 0,95–1,05
```
Semua hitungan damage dan drop dilakukan di **server**. Klien hanya menampilkan angka & efek.

### 7.4 Progresi level
- **EXP ke level berikutnya = 100 × level^1,6** (dibulatkan).

| Level | EXP dibutuhkan | | Level | EXP dibutuhkan |
|---|---|---|---|---|
| 1 | 100 | | 15 | 7.620 |
| 5 | 1.310 | | 20 | 12.070 |
| 10 | 3.980 | | 29 | 21.880 |

- Target waktu: Lv 10 ≈ 1,5 jam, Lv 20 ≈ 6 jam, Lv 30 ≈ 15–20 jam bermain.
- Monster dengan level 5+ di bawah pemain hanya memberi 20% EXP (mencegah farming area rendah).

### 7.5 Party
- 2–4 pemain. EXP dibagi rata ditambah **bonus party +10% per anggota tambahan** (dalam radius 60 stud).
- Loot: tiap pemain mendapat roll drop sendiri (tidak ada rebutan loot).
- Party dibentuk lintas server lewat Party API Roblox untuk masuk dungeon bersama.

### 7.6 Kematian
- Pilihan: bangkit di waypoint terdekat (gratis), atau di tempat dengan **Kristal Kebangkitan**.
- Penalti: kehilangan 3% EXP level saat ini (tidak bisa turun level). Tidak ada item yang jatuh.
- Di dungeon: anggota party bisa menghidupkan teman (tahan tombol 3 dtk).

### 7.7 Enhance gear (di Bram)
| Level | Peluang sukses | Gagal |
|---|---|---|
| +1 → +3 | 100% | – |
| +4 → +6 | 80% / 70% / 60% | Tetap di level sekarang |
| +7 → +10 | 50% / 40% / 30% / 20% | Turun 1 level (bisa dicegah **Batu Pelindung**) |

Setiap +1 menambah stat utama **+8%**. Gear tidak pernah hancur. Peluang selalu ditampilkan sebelum enhance.

Selain enhance, Bram juga menempa **item eksklusif** dari Cetak Biru, dan hanya bisa didapat dengan cara ini (lihat §8.5).

### 7.8 Fitur sosial
- **Clan:** dibuat dengan Gold, punya level, jabatan, kas, toko, dan bisa perang antar clan (lihat §10).
- **Trade, Pasar & Gift:** tukar langsung, jual beli di Pasar Lumenhaven, dan kirim hadiah ke teman/anggota clan (lihat §12).
- **Chat:** lokal, party, clan (live lintas server, chat cepat, dan chat tim saat Clan War; lihat §10.9), dan global (lintas server, cooldown 10 dtk).
- **Leaderboard:** pemain dan clan (lihat §11).

### 7.9 Fitur kenyamanan HP
- Auto-jalan ke tujuan misi (ketuk misi di tracker), auto-ambil loot di dekat pemain.
- Tidak ada auto-battle penuh (supaya tetap terasa action), tetapi ada auto-target.
- Pengaturan grafik Low/Medium/High, mode hemat baterai (batas 30 FPS).

---

## 8. Senjata

### 8.1 Kelangkaan
| Rarity | Warna | Sumber | Efek tambahan |
|---|---|---|---|
| Common | Abu | Toko, drop biasa | – |
| Uncommon | Hijau | Drop biasa, misi | 1 stat tambahan |
| Rare | Biru | Elite, boss, craft | 2 stat tambahan |
| Epic | Ungu | Boss, dungeon, craft | 2 stat + 1 efek khusus |
| Legendary | Oranye | Boss level 30 (2%), craft langka | 3 stat + efek khusus kuat |
| **Mitos** | Merah | **Hanya dari tempa** (Cetak Biru Mitos, lihat §8.5) | 3 stat + 2 efek khusus + efek visual unik |

Stat tambahan acak dari: Crit Rate, Crit Damage, HP, DEF, Kecepatan Serang, CD skill, Damage elemen.

### 8.2 Daftar senjata v1
Total **87 senjata bernama**: 63 dari drop/misi/craft (tabel ini), 9 eksklusif tempa (§8.5), dan 15 Koleksi Butik yang dibeli dengan Robux (§8.6).

ATK sama untuk ketiga kelas pada level dan rarity yang sama; pembedanya ada di efek. Kolom **Ciri** berarti salah satu stat tambahan senjata itu selalu stat tersebut (bukan stat tambahan baru); "–" berarti semua stat tambahannya acak.

| Lv | Rarity | ATK | Vanguard (Pedang Besar) | Ranger (Busur) | Mystic (Tongkat) | Sumber | Ciri |
|---|---|---|---|---|---|---|---|
| 1 | Common | 12 | Pedang Latihan | Busur Latihan | Tongkat Latihan | Awal | – |
| 3 | Common | 17 | Pedang Kayu Keras | Busur Ranting Lentur | Tongkat Lumut | Drop Sylvara (Slime, Serigala) | – |
| 5 | Common | 22 | Pedang Besi | Busur Kayu Ek | Tongkat Ranting Perak | MQ-05 / toko | – |
| 6 | Uncommon | 28 | Pedang Taring Serigala | Busur Bulu Elang | Tongkat Akar Menari | Drop Sylvara | Crit Rate |
| 8 | Uncommon | 34 | Pedang Duri Hutan | Busur Lyra | Tongkat Spora | Drop Sylvara | – |
| 10 | Rare | 48 | **Taring Gorvak** | **Busur Akar Tua** | **Tongkat Getah Purba** | Boss Gorvak / MQ-08 | – |
| 10 | Rare | 48 | Pedang Kayu Inti | Busur Kayu Inti | Tongkat Kayu Inti | Craft Bram (Kayu Inti ×5) | HP |
| 12 | Uncommon | 50 | Pedang Kerak Pasir | Busur Duri Kaktus | Tongkat Ekor Bara | Drop Amber | Damage elemen |
| 13 | Rare | 61 | Pedang Sisik Kumbang | Busur Sayap Kumbang | Tongkat Debu Ilusi | Elite Amber | DEF |
| 15 | Rare | 70 | Pedang Bara Amber | Busur Angin Gurun | Tongkat Fatamorgana | Craft Bram | – |
| 16 | Rare | 75 | Pedang Matahari Terik | Busur Kalajengking | Tongkat Oasis | Misi sampingan Amber / drop | Kecepatan Serang |
| 18 | Rare | 85 | Pemecah Golem | Busur Cangkang | Tongkat Inti Pasir | Dungeon Reruntuhan Inti | – |
| 19 | Epic | 98 | Pedang Badai Pasir | Busur Pusaran Debu | Tongkat Mata Gurun | Elite Amber (2%), event Hujan Meteor | Efek §8.3 |
| 20 | Epic | 105 | **Penjagal Sekhra** | **Busur Sengat Ratu** | **Tongkat Bara Ratu** | Boss Sekhra / MQ-13 | Efek §8.3 |
| 22 | Rare | 103 | Pedang Es Retak | Busur Bulu Rubah | Tongkat Kristal Salju | Drop Frostveil | Crit Damage |
| 23 | Epic | 126 | Pedang Taring Yeti | Busur Napas Salju | Tongkat Cahaya Utara | Elite Frostveil (2%) | Efek §8.3 |
| 25 | Epic | 140 | Pedang Embun Beku | Busur Aurora | Tongkat Kristal Utara | Drop Frostveil / craft | Efek §8.3 |
| 28 | Epic | 160 | Bilah Senja Ravek | Busur Bayangan | Tongkat Gerhana Kecil | Dungeon Benteng Senja | Efek §8.3 |
| 28 | Epic | 160 | Pedang Ordo Senja | Busur Pemburu Senja | Tongkat Kabut Senja | Prajurit Ordo (1%), craft Bram (Kain Senja) | Efek §8.3 |
| 30 | Legendary | 190 | **Murka Nivalis** | **Napas Nivalis** | **Tongkat Aurora Abadi** | Boss Nivalis (2%) / craft | Efek §8.3 |
| 30 | Legendary | 190 | **Pedang Kolosus** | **Busur Gerhana** | **Tongkat Nadi Lumareth** | World Boss Kolosus Gerhana (1%) | Efek §8.3 |

### 8.3 Efek khusus (Epic & Legendary)
| Senjata | Efek |
|---|---|
| Pedang Badai Pasir / Busur Pusaran Debu / Tongkat Mata Gurun | Skill pertama setelah dodge memberi damage +20% |
| Penjagal Sekhra | Serangan dasar ke-3 memberi racun 30% ATK/dtk selama 3 dtk |
| Busur Sengat Ratu | Panah Tembus meninggalkan jejak api 2 dtk |
| Tongkat Bara Ratu | Bola Lumen membakar area kecil |
| Pedang Taring Yeti / Busur Napas Salju / Tongkat Cahaya Utara | Setiap kill memberi Kecepatan Serang +15% selama 4 dtk |
| Pedang Embun Beku / Busur Aurora / Tongkat Kristal Utara | 10% peluang membekukan musuh biasa 1 dtk |
| Bilah Senja Ravek dkk. | Damage ke musuh Senja +15% |
| Pedang Ordo Senja / Busur Pemburu Senja / Tongkat Kabut Senja | Saat HP di bawah 50%, damage +12% |
| **Murka Nivalis** | Tebasan Badai melepaskan gelombang es (+100% ATK), kebal slow |
| **Napas Nivalis** | Tiap crit menambah Crit Rate +2% (maks 5 tumpuk, 5 dtk) |
| **Tongkat Aurora Abadi** | Heal juga memberi perisai sebesar 30% jumlah heal |
| **Pedang Kolosus** | Ultimate juga memberi perisai 20% HP ke anggota party di dekatnya |
| **Busur Gerhana** | Setiap 5 serangan dasar menembakkan panah cahaya 120% ATK |
| **Tongkat Nadi Lumareth** | Heal ke sekutu dengan HP di bawah 30% bertambah 40% |

### 8.4 Skin senjata (kosmetik)
Skin hanya mengubah tampilan dan bisa dipasang ke senjata apa pun dari kelasnya. Contoh: *Pedang Lentera Festival*, *Busur Sayap Kupu*, *Tongkat Bulan Sabit*. Sumber: Butik Lumen, event, leaderboard.

Semua skin yang dimiliki tersimpan di **Lemari Tampilan** (menu Tas). Tampilan item Koleksi Butik juga masuk ke sini (§8.6).

### 8.5 Item eksklusif tempa
Item di bagian ini **hanya bisa didapat dengan menempa** di Bram. Item ini tidak pernah drop dari monster dan tidak dijual di toko.

**Cara menempa:** Cetak Biru (resep sekali pakai) + material langka + Gold.
- Tempa item eksklusif **selalu berhasil**. Yang acak hanya **kualitas** hasilnya, dan peluangnya selalu ditampilkan sebelum menempa.
- Item eksklusif **terikat saat dipakai**: boleh dijual atau di-trade selama belum pernah dipakai. Dengan begitu, menempa bisa jadi "profesi" penghasil Gold.
- Tidak ada booster Robux untuk kualitas tempa.

**Sumber Cetak Biru** `[ASUMSI]`
| Cetak Biru | Sumber |
|---|---|
| Epic | Elite (1%), boss lapangan (5%), toko Lencana Perang, toko clan Lv 5 |
| Legendary | Boss Lv 30 (3%), Dungeon Benteng Senja (2%), hadiah musim Clan War, toko clan Lv 8 |
| Mitos | World Boss (0,5%), hadiah peringkat 1 musim Clan War, atau gabung 5 **Pecahan Cetak Biru Mitos** (toko clan Lv 10 & toko Lencana Perang) |

**Material tempa langka** (tidak dipakai untuk resep biasa)
| Material | Sumber |
|---|---|
| Baja Bintang | Dilebur di Bram: 10 Inti Golem + 10 Inti Beku |
| Bara Abadi | Ratu Sekhra (20%) |
| Air Mata Naga | Nivalis (25%) |
| Debu Meteor | Event **Hujan Meteor** di Gurun Amber (malam hari, 2x sehari), elite (5%) |
| Kristal Lumen Murni | Dilebur di Altar: 50 Serpihan Lumen + 1 Inti Retak |

**Kualitas hasil & Keahlian Tempa**

Setiap tempa dan enhance memberi XP **Keahlian Tempa** (Lv 1–10). Makin tinggi keahliannya, makin besar peluang hasil Sempurna, dan resep eksklusif terbuka bertahap.

| Keahlian Tempa | Normal (stat 90–100%) | Bagus (100–110%) | Sempurna (110–120% + 1 stat tambahan) | Membuka resep |
|---|---|---|---|---|
| Lv 1 | 70% | 25% | 5% | – |
| Lv 3 | 63% | 28% | 9% | Epic eksklusif |
| Lv 6 | 52% | 34% | 14% | Legendary eksklusif |
| Lv 9 | 44% | 38% | 18% | Mitos |
| Lv 10 | 40% | 40% | 20% | – |

**Senjata eksklusif tempa**
| Lv | Rarity | ATK | Vanguard | Ranger | Mystic | Efek |
|---|---|---|---|---|---|---|
| 22 | Epic | 120 | Pedang Baja Bintang | Busur Baja Bintang | Tongkat Baja Bintang | Serangan dasar ke-5 melepaskan pecahan bintang, 80% ATK area kecil |
| 30 | Legendary | 200 | **Pemecah Badai** | **Bisikan Angin** | **Tongkat Bara Abadi** | Vanguard: Lompatan Gempa memanggil petir 150% ATK. Ranger: Hujan Panah +2 dtk, area +30%. Mystic: Bola Lumen pecah menjadi 3 bola |
| 30 | **Mitos** | 230 | **Fajar Lumen** | **Bulan Sabit Lumareth** | **Inti Lumen Kecil** | Lihat di bawah |

| Senjata Mitos | Efek 1 | Efek 2 |
|---|---|---|
| **Fajar Lumen** (pedang besar) | Tiap kill memulihkan 5% HP | Amukan Titan bertahan +3 dtk |
| **Bulan Sabit Lumareth** (busur) | Crit menandai musuh: damage yang diterima +10% selama 4 dtk | CD Bintang Jatuh −15 dtk |
| **Inti Lumen Kecil** (tongkat) | Semua heal +15% | Badai Aether juga memberi perisai 10% HP ke sekutu |

Senjata Mitos punya cahaya dan jejak ayunan unik. Efek ini hanya di klien dan tetap mengikuti budget partikel.

**Aksesori & armor eksklusif tempa**
| Item | Slot | Rarity | Efek | Material utama |
|---|---|---|---|---|
| Cincin Pandai Agung | Cincin | Epic | CD skill −8% | Baja Bintang ×3 |
| Kalung Mata Naga | Kalung | Legendary | Crit Damage +25% | Air Mata Naga ×2 |
| Cincin Meteor | Cincin | Legendary | 5% peluang serangan memanggil meteor kecil, 200% ATK | Debu Meteor ×10 |
| Jimat Fajar | Kalung | Mitos | Sekali per 90 dtk, bertahan dengan 1 HP dari serangan mematikan | Kristal Lumen Murni ×3 |
| **Set Pandai Agung** (Helm, Zirah, Sepatu) | Armor | Legendary, Lv 30 | 2 bagian: semua stat +5%. 3 bagian: CD Ultimate −15% | Baja Bintang, Bara Abadi, Kristal Lumen Murni |

**Contoh resep Mitos:** **Fajar Lumen** = Cetak Biru Mitos (Vanguard) + 1 senjata Legendary Vanguard apa pun minimal +7 (dikorbankan) + Kristal Lumen Murni ×5 + Air Mata Naga ×3 + Baja Bintang ×10 + 150.000 Gold. Syarat Keahlian Tempa Lv 9.

### 8.6 Koleksi Butik: senjata & armor Robux
Di **Butik Lumen**, senjata dan armor bisa dibeli dengan Robux. Aturannya (**diputuskan 19 Des 2026**): **stat setara item gratis, tampilannya eksklusif.** Pembeli tidak lebih kuat daripada pemain yang mendapatkan item setara dari bermain, sehingga Clan War dan leaderboard tetap adil.

**Aturan item Butik**
- Setiap item Butik punya **pasangan gratis** di tier yang sama (lihat tabel). ATK/DEF/HP, bonus set, dan efek khususnya **sama persis** dengan pasangannya. Yang berbeda hanya model, warna, dan efek visual.
- Stat tambahan acak **dikunci di nilai tengah** (kualitas Normal 100%). Item drop dan item tempa tetap bisa lebih bagus (Bagus/Sempurna, atau stat tambahan yang lebih cocok).
- Maksimal rarity **Epic**. Legendary, Mitos, Cetak Biru, material tempa, Batu Penguat, dan Batu Pelindung **tidak pernah dijual** dengan Robux atau Permata.
- Syarat level sama dengan pasangannya.
- Enhance memakai Gold dan material dari bermain, sama seperti item lain.
- **Terikat akun:** tidak bisa di-trade, dijual di Pasar, atau di-gift (§12.2).
- Tidak bisa hilang. Jika dilepas atau disimpan, item bisa diambil lagi dari Lemari Tampilan.
- **Tampilannya tetap berguna:** setelah dibeli, tampilannya masuk Lemari Tampilan dan bisa dipasang sebagai skin ke senjata/armor lain dari slot dan kelas yang sama. Jadi tampilan yang dibeli di Lv 10 masih bisa dipakai di Lv 30.
- Power Score (§11.1) item Butik sama dengan pasangannya, sehingga matching Clan War tidak terpengaruh.

**Daftar koleksi** `[ASUMSI: harga]`
| Koleksi | Lv | Rarity | Pasangan gratis | Senjata (Vanguard / Ranger / Mystic) | Armor (Helm / Zirah / Sepatu) |
|---|---|---|---|---|---|
| **Angin Fajar** | 5 | Common | Pedang Besi dkk. + set Pemburu Hutan | Pedang Angin Fajar / Busur Embun Pagi / Tongkat Sinar Pagi | Ikat Kepala Fajar / Rompi Angin Fajar / Sepatu Embun Pagi |
| **Naga Giok** | 10 | Rare | Taring Gorvak dkk. + set Penjaga Sylvara | Pedang Sisik Giok / Busur Kumis Naga / Tongkat Mutiara Giok | Helm Tanduk Giok / Zirah Sisik Giok / Sepatu Awan Giok |
| **Phoenix Bara** | 20 | Epic | Penjagal Sekhra dkk. + set Pasir Amber | Pedang Sayap Phoenix / Busur Bulu Api / Tongkat Lidah Phoenix | Mahkota Phoenix / Zirah Bulu Api / Sepatu Abu Hangat |
| **Rembulan Perak** | 23 | Epic (senjata), Rare (armor) | Pedang Taring Yeti dkk. + set Pemburu Salju | Pedang Sabit Rembulan / Busur Cahaya Bulan / Tongkat Bulan Purnama | Tudung Rembulan / Jubah Perak Malam / Sepatu Langkah Bulan |
| **Ksatria Bintang** | 28 | Epic | Bilah Senja Ravek dkk. + set Ordo Senja | Pedang Rasi Bintang / Busur Komet / Tongkat Nebula | Helm Bintang Utara / Zirah Rasi Bintang / Sepatu Jejak Komet |

Total: 15 senjata dan 15 bagian armor.

| Koleksi | Senjata | Armor per bagian | Paket (1 senjata + 3 armor) |
|---|---|---|---|
| Angin Fajar | R$ 49 | R$ 29 | R$ 119 |
| Naga Giok | R$ 129 | R$ 79 | R$ 299 |
| Phoenix Bara | R$ 249 | R$ 149 | R$ 549 |
| Rembulan Perak | R$ 279 | R$ 169 | R$ 599 |
| Ksatria Bintang | R$ 329 | R$ 199 | R$ 699 |

Koleksi baru bisa ditambahkan tiap musim, misalnya untuk wilayah v2, dengan aturan yang sama.

**Catatan teknis (Roblox):**
- Tiap item atau paket Butik adalah satu **Developer Product**. Server mengecek kepemilikan sebelum menampilkan tombol beli, supaya item yang sama tidak terbeli dua kali.
- `MarketplaceService.ProcessReceipt` memberi item, mencatat `PurchaseId` di data pemain (`User_{UserId}`), menyimpan, lalu baru mengembalikan `PurchaseGranted`. Receipt yang sama tidak pernah diproses dua kali, jadi item tidak dobel atau hilang saat server mati.
- Isi item Butik selalu jelas sebelum dibeli (bukan acak), jadi tidak termasuk aturan *paid random items*.

---

## 9. Item

### 9.1 Slot perlengkapan
| Slot | Stat utama |
|---|---|
| Senjata | ATK |
| Helm | HP, DEF |
| Zirah | DEF, HP |
| Sepatu | DEF, Kecepatan |
| Kalung | Crit Rate / Crit Damage |
| Cincin | ATK / CD skill |
| 3 Slot Orb | lihat §5 |

### 9.2 Armor & set armor
Armor bisa dipakai semua kelas. Ada **10 set dari drop/craft** (30 bagian bernama), ditambah Set Pandai Agung (eksklusif tempa, §8.5) dan 15 bagian armor Koleksi Butik (§8.6). Uncommon ke atas mendapat stat tambahan acak sesuai §8.1.

**Daftar set**
| Set | Lv | Rarity | Helm | Zirah | Sepatu | Sumber |
|---|---|---|---|---|---|---|
| **Pengembara** | 1 | Common | Topi Pengembara | Rompi Pengembara | Sepatu Pengembara | Awal |
| **Pemburu Hutan** | 5 | Common | Tudung Pemburu | Jaket Kulit Serigala | Sepatu Kulit Rusa | Toko, drop Sylvara |
| **Penjaga Sylvara** | 10 | Rare | Helm Akar Tua | Zirah Kulit Kayu | Sepatu Lumut Hijau | Boss Gorvak, craft Bram (Kayu Inti) |
| **Pengelana Gurun** | 14 | Uncommon | Sorban Pengelana | Jubah Pasir | Sandal Gurun | Drop Amber |
| **Golem Inti** | 18 | Rare | Helm Batu Inti | Zirah Golem | Sepatu Kerikil Berat | Dungeon Reruntuhan Inti |
| **Pasir Amber** | 20 | Epic | Mahkota Pasir | Zirah Sisik Ratu | Sepatu Bara | Boss Sekhra, craft |
| **Pemburu Salju** | 23 | Rare | Tudung Bulu Rubah | Mantel Yeti | Sepatu Salju | Drop Frostveil, craft |
| **Ordo Senja** | 28 | Epic | Helm Kabut Senja | Zirah Ordo Senja | Sepatu Bayangan | Dungeon Benteng Senja, craft (Kain Senja) |
| **Frostveil** | 30 | Epic | Helm Puncak Beku | Zirah Frostveil | Sepatu Badai Salju | Elite Frostveil, craft (Inti Beku) |
| **Sisik Nivalis** | 30 | Legendary | Helm Tanduk Nivalis | Zirah Sisik Nivalis | Sepatu Cakar Es | Boss Nivalis (2%) |

**Stat dan bonus set** `[ASUMSI]`

Stat dasar per bagian: Helm (HP / DEF), Zirah (DEF / HP), Sepatu (DEF / Kecepatan).

| Set | Helm | Zirah | Sepatu | Bonus 2 bagian | Bonus 3 bagian |
|---|---|---|---|---|---|
| Pengembara | 20 / 1 | 2 / 20 | 1 / +1 | HP +5% | Kecepatan +5% |
| Pemburu Hutan | 40 / 2 | 4 / 40 | 2 / +1 | Crit Rate +2% | Damage ke musuh Alam +5% |
| Penjaga Sylvara | 100 / 4 | 11 / 100 | 5 / +1 | Regen HP +1%/dtk di luar combat | Damage ke musuh Alam +10% |
| Pengelana Gurun | 126 / 5 | 14 / 126 | 6 / +1 | Kecepatan +4% | Ketahanan api +10% |
| Golem Inti | 180 / 7 | 20 / 180 | 9 / +2 | DEF +6% | Kebal knockback dari monster biasa |
| Pasir Amber | 230 / 9 | 25 / 230 | 12 / +2 | Ketahanan api +15% | Skill pertama tiap combat CD −50% |
| Pemburu Salju | 230 / 9 | 25 / 230 | 12 / +2 | Kebal efek beku lingkungan | Crit Rate +4% |
| Ordo Senja | 322 / 13 | 35 / 322 | 16 / +2 | Damage ke musuh Senja +8% | CD dodge −1 dtk |
| Frostveil | 345 / 14 | 38 / 345 | 17 / +2 | DEF +10% | Saat HP < 30%, dapat perisai 15% HP (CD 60 dtk) |
| Sisik Nivalis | 390 / 16 | 43 / 390 | 20 / +3 | HP +8% | Tiap 15 dtk, serangan berikutnya memberi slow 20% selama 2 dtk (di PvP ikut aturan CC §10.3) |

Patokan nilai: total DEF satu set ≈ 2 × Lv dan total HP ≈ 20 × Lv, lalu dikali faktor rarity (Common 0,8; Uncommon 0,9; Rare 1,0; Epic 1,15; Legendary 1,3).

**Aksesori (Kalung & Cincin)**
| Item | Slot | Lv | Rarity | Stat utama | Sumber |
|---|---|---|---|---|---|
| Kalung Taring Serigala | Kalung | 5 | Common | Crit Rate +2% | Drop Serigala Sylvara |
| Cincin Lumut | Cincin | 6 | Uncommon | ATK +4 | Drop Sylvara |
| Kalung Getah Purba | Kalung | 10 | Rare | Crit Damage +10% | Boss Gorvak |
| Cincin Kayu Inti | Cincin | 10 | Rare | CD skill −3% | Craft Bram |
| Kalung Sisik Kumbang | Kalung | 14 | Uncommon | Crit Rate +4% | Drop Amber |
| Cincin Mata Golem | Cincin | 18 | Rare | ATK +12 | Dungeon Reruntuhan Inti |
| Kalung Sengat Ratu | Kalung | 20 | Epic | Crit Damage +18% | Boss Sekhra |
| Cincin Kristal Es | Cincin | 23 | Rare | CD skill −5% | Drop Frostveil |
| Kalung Lencana Ordo | Kalung | 28 | Epic | Crit Rate +7% | Dungeon Benteng Senja |
| Cincin Napas Naga | Cincin | 30 | Legendary | ATK +25, CD skill −5% | Boss Nivalis (3%) |
| Kalung Kolosus | Kalung | 30 | Legendary | Crit Damage +22% | World Boss Kolosus Gerhana (1%) |

Aksesori eksklusif tempa ada di §8.5. Aksesori tidak dijual di Butik.

### 9.3 Consumable
| Item | Efek | Sumber |
|---|---|---|
| Ramuan HP Kecil / Sedang / Besar | Pulih 20% / 40% / 70% HP (CD bersama 8 dtk) | Toko Mira, drop |
| Ramuan Penawar | Hapus racun & bakar | Toko |
| Elixir Kekuatan | ATK +10% selama 10 menit | Craft, misi harian |
| Elixir Baja | DEF +10% selama 10 menit | Craft |
| Sup Hangat Frostveil | Kebal efek beku lingkungan 15 menit | Toko pos Frostveil |
| Gulungan Teleport | Kembali ke Lumenhaven | Toko |
| Kristal Kebangkitan | Bangkit di tempat dengan 50% HP | Misi, toko (Gold), Permata |
| Buku EXP | +X EXP langsung | Peti harian, event |

### 9.4 Material
| Wilayah | Material |
|---|---|
| Sylvara | Lendir Lumut, Kulit Serigala, Taring, Kantung Spora, Kayu Sylvara, **Kayu Inti** (elite) |
| Amber | Cangkang Kumbang, Ekor Bara, Debu Fatamorgana, Pasir Amber, **Inti Golem** (elite) |
| Frostveil | Bulu Rubah Salju, Kristal Es, Bulu Yeti, **Inti Beku** (elite) |
| Umum | **Serpihan Lumen** (gabung Orb), **Batu Penguat** (enhance), **Batu Pelindung** (cegah turun enhance), **Inti Retak** (Orb Tier V, craft Legendary), Kain Senja |
| Langka (khusus tempa) | Baja Bintang, Bara Abadi, Air Mata Naga, Debu Meteor, Kristal Lumen Murni (lihat §8.5) |

Contoh resep craft (Bram): **Pedang Bara Amber** = Pedang Duri Hutan + 10 Ekor Bara + 5 Pasir Amber + 2.500 Gold.

### 9.5 Mata uang
| Mata uang | Didapat dari | Dipakai untuk |
|---|---|---|
| **Gold** | Monster, misi, jual item | Ramuan, craft, enhance, pajak trade |
| **Permata** (premium) | Robux, hadiah login & event (sedikit) | Kosmetik, slot bank/inventaris, Kristal Kebangkitan. **Tidak bisa** di-trade, dijual, atau di-gift |
| **Token Dungeon** | Dungeon, misi mingguan | Gear dungeon, Orb, Batu Pelindung |
| **Lencana Clan** | Misi clan | Toko clan (buff, kosmetik clan, Cetak Biru sesuai level clan) |
| **Lencana Perang** | Clan War ranked, hadiah musim | Toko Lencana Perang (kosmetik perang, Batu Pelindung, Cetak Biru, Pecahan Cetak Biru Mitos) |

### 9.6 Item kosmetik
- **Aura** (partikel ringan di kaki karakter, dengan budget partikel yang ketat)
- **Skin senjata**, **jubah**, **topi**, **emote**
- **Mount** (dibuka di Lv 12 lewat misi, mount dasar *Kuda Lumen* gratis; skin mount premium)
- **Gelar** di atas nama (dari misi, boss, leaderboard, Clan War)
- **Tag clan** `[TAG]` di atas nama dan lambang clan di punggung (opsional)

### 9.7 Tabel drop (monster biasa → boss)
| Rarity | Monster biasa | Elite | Boss lapangan / dungeon |
|---|---|---|---|
| Common | 70% | 40% | – |
| Uncommon | 25% | 40% | 35% |
| Rare | 5% | 18% | 45% |
| Epic | – | 2% | 18% |
| Legendary | – | – | 2% (hanya boss Lv 30) |

> Semua drop berasal dari gameplay (gratis), bukan dibeli dengan Robux, jadi tidak terkena aturan *paid random items*. Kalau nanti ada peti berbayar, wajib cek `PolicyService` dan tampilkan peluang (lihat PLAN.md §7).

### 9.8 Inventaris
- 60 slot awal (bisa ditambah dengan Gold/Permata sampai 150).
- Material menumpuk sampai 999 per slot. Tombol **Jual Semua Common** di toko.

---

## 10. Clan & Clan War

### 10.1 Membuat & mengelola clan
- **Syarat:** Lv 15, belum punya clan, biaya **50.000 Gold** `[ASUMSI]`. Dibuat di NPC **Seren** (Master Clan) di Lumenhaven.
- **Identitas:** nama 3–20 karakter (unik), **tag** 2–4 huruf yang tampil sebagai `[TAG]` di atas nama anggota, dan **lambang** yang dirakit dari pilihan bawaan (bentuk perisai + ikon + warna). Tidak ada upload gambar, jadi tidak perlu moderasi gambar.
- Nama, tag, dan deskripsi clan **difilter di server** (lihat 10.10). Ganti nama: 10.000 Gold, cooldown 7 hari.
- **Bergabung:** lewat undangan, lamaran, atau mode **Terbuka** (otomatis diterima jika memenuhi level minimal yang diatur ketua).
- **Keluar/pindah:** setelah keluar, harus menunggu **24 jam** sebelum bisa masuk clan lain. Anggota baru baru bisa ikut Clan War ranked setelah 24 jam di clan.
- **Ketua tidak aktif** 14 hari → jabatan otomatis pindah ke Wakil yang paling aktif.

**Jabatan**
| Jabatan | Jumlah | Hak |
|---|---|---|
| Ketua | 1 | Semua hak, transfer jabatan, bubarkan clan, ganti nama/lambang |
| Wakil | 2 | Undang/keluarkan anggota, mulai Clan War (matching & room), pakai kas clan |
| Perwira | 5 | Undang, terima lamaran, susun roster perang |
| Anggota | sisanya | Ikut perang, donasi, misi clan, belanja di toko clan |

### 10.2 Level clan, kas & misi clan
**Clan EXP** didapat dari misi clan anggota, donasi Gold (1 EXP per 100 Gold, maks 20.000 Gold per anggota per hari), dan Clan War (menang 500, kalah 150).

| Level | Clan EXP | Maks anggota | Perk baru |
|---|---|---|---|
| 1 | 0 | 20 | – |
| 2 | 5.000 | 25 | Buff EXP anggota +3% |
| 3 | 12.000 | 30 | Bank clan 20 slot |
| 4 | 25.000 | 32 | Buff Gold anggota +3% |
| 5 | 45.000 | 35 | Toko clan: Cetak Biru Epic |
| 6 | 70.000 | 38 | Buff EXP +5% |
| 7 | 100.000 | 40 | Bank clan 40 slot, bendera clan di Lumenhaven |
| 8 | 140.000 | 44 | Toko clan: Cetak Biru Legendary |
| 9 | 190.000 | 47 | Buff Gold +5% |
| 10 | 250.000 | 50 | Aura lambang clan, toko clan: Pecahan Cetak Biru Mitos |

- **Kas clan:** berisi Gold dari donasi dan hadiah perang. Dipakai Ketua/Wakil untuk buff clan sementara (24 jam) dan, mulai v1.1, dekorasi Clan Hall.
- **Misi clan:** tiap anggota mendapat 1 misi clan harian (mis. kalahkan 50 monster, selesaikan 1 dungeon). Ada juga 1 target mingguan bersama (mis. "anggota clan memberi total 5 juta damage ke World Boss"). Hadiahnya Lencana Clan dan Clan EXP.

### 10.3 Aturan Clan War
Mode utama: **Perebutan Altar** di arena **Lembah Pertempuran** (server khusus).

| Aturan | Nilai `[ASUMSI]` |
|---|---|
| Format | **Pertempuran 5 vs 5** (setiap hari), **Perang Besar 10 vs 10** (Sabtu–Minggu 19:00–22:00 WIB) |
| Durasi | 10 menit, atau menang cepat jika satu tim mencapai **1.000 poin** |
| Altar | 3 altar (A, B, C). Direbut dengan berdiri di area 5 dtk (lebih cepat jika lebih banyak anggota, maks 2x). Tiap altar yang dikuasai memberi **+4 poin per 5 dtk** |
| Kill | **+10 poin** tim |
| Penjaga Lembah | Boss netral yang muncul di tengah pada menit ke-5. Tim dengan **damage terbanyak** ke boss (bukan last hit) mendapat **+150 poin** dan buff ATK +10% selama 60 dtk |
| Respawn | 8 dtk, bertambah 1 dtk tiap menit berjalan (maks 15 dtk), di basis tim |
| Seri | Dimenangkan tim yang menguasai lebih banyak altar di akhir, lalu tim dengan kill terbanyak |
| Ramuan HP | Maks 3 per pertandingan |
| Peserta | Anggota clan Lv 10+, dipilih Ketua/Wakil/Perwira. Roster utama 5 (atau 10) pemain |
| Cadangan | Boleh mendaftarkan 2 cadangan (5v5) atau 3 cadangan (10v10). Cadangan menunggu di ruang tunggu arena dan bisa masuk menggantikan pemain yang putus lebih dari 2 menit atau dikeluarkan karena AFK, sampai menit ke-7 |
| Roster minimal | 4 dari 5 (atau 8 dari 10) saat mulai. Jika kurang, pertandingan batal tanpa penalti untuk clan yang lengkap |
| AFK | Diam 60 dtk → peringatan, 90 dtk → dikeluarkan tanpa hadiah dan tidak bisa antre 30 menit |
| Putus koneksi | Bisa masuk kembali dalam 2 menit |

**Semua peserta adalah pemain sungguhan:**
- Tidak ada bot atau AI yang mengisi slot tim. Pemain yang keluar tidak diganti AI; slotnya hanya bisa diisi cadangan dari clan itu sendiri.
- Penjaga Lembah adalah monster objektif di peta (seperti altar), bukan anggota tim mana pun.

**Stat sesuai perlengkapan masing-masing pemain:**
- ATK, DEF, HP, crit, level, enhance, Orb, set armor, dan efek senjata (termasuk Mitos) dipakai **apa adanya**, tanpa penyetaraan. Pemain dengan gear dan level lebih baik memang lebih kuat.
- Aturan PvP berikut berlaku sama untuk semua pemain dan tidak mengubah ATK/DEF (**diputuskan 19 Des 2026**; angkanya masih bisa disetel saat uji):
  - Damage ke pemain **−40%** dan heal **−30%**, supaya pemain tidak mati dalam 1–2 serangan dan pertarungan sempat dibalas.
  - Durasi CC **−50%** dan **kebal CC 3 dtk** setelah terkena CC, supaya tidak ada yang dikunci terus-menerus.
- Karena gear menentukan kekuatan, item yang dibeli dengan Robux (Koleksi Butik, §8.6) **tidak pernah lebih kuat** dari item gratis setara. Stat dan efeknya sama, stat tambahannya dikunci di nilai tengah, dan rarity-nya maksimal Epic. Legendary, Mitos, Cetak Biru, dan bahan enhance tidak pernah dijual. Kosmetik tidak pernah memberi stat.

### 10.4 Cara masuk perang
**A. Auto-matching (Ranked)**
1. Ketua/Wakil membuka menu Clan War (di Komandan Hira atau menu clan), memilih mode, lalu memilih roster dari anggota yang sedang online di server mana pun.
2. Roster masuk antrean berdasarkan **Clan Rating (CR)**.
3. Rentang pencarian lawan: selisih CR ±100 → ±200 setelah 30 dtk → ±400 setelah 60 dtk → siapa saja setelah 120 dtk.
4. Karena stat mengikuti gear, sistem juga melihat **rata-rata Power Score roster** (§11.1). Selama 60 dtk pertama, lawan hanya dipilih dari roster dengan selisih rata-rata Power maksimal 20%; setelah itu syarat ini dilonggarkan supaya antrean tidak terlalu lama.
5. Jika lawan ditemukan, semua anggota roster mendapat notifikasi **"Perang ditemukan"** yang menampilkan clan lawan, CR, dan rata-rata Power Score mereka. Semua harus menekan **Siap** dalam 30 dtk, lalu diteleport ke arena.
6. Di ranked, dua clan yang sama maksimal bertemu **2x per hari**.

**B. Room Clan War (tantang langsung)**
1. Ketua/Wakil membuat **Room** dan mendapat **kode 6 karakter**. Room bisa **Publik** (muncul di daftar room) atau **Privat** (hanya dengan kode).
2. Clan lain masuk lewat daftar room atau kode, memilih roster, lalu kedua ketua menekan **Mulai**.
3. Tipe room:
   - **Ranked:** CR dan hadiah berlaku, tetapi perubahan CR ×50% dan maksimal 2x per hari untuk pasangan clan yang sama.
   - **Latihan:** tanpa CR dan tanpa hadiah, bebas dimainkan berkali-kali.
4. Room yang kosong otomatis dihapus setelah 10 menit.

**Anti-curang:** CR dan hadiah hanya dari pertandingan ranked. Pola menang-kalah bergantian yang berulang antara dua clan (*win trading*) membuat hasilnya dibatalkan dan ditinjau. Anggota baru (<24 jam) tidak bisa ikut ranked.

### 10.5 Clan Rating & musim
- CR awal **1.000**. Rumus gaya Elo: `perubahan CR = 32 × (hasil − peluang menang)`, dengan `peluang menang = 1 / (1 + 10^((CR lawan − CR sendiri) / 400))`, dan `hasil` = 1 (menang) atau 0 (kalah).
- **Tier:** Perunggu (<1.100), Perak (1.100–1.299), Emas (1.300–1.499), Platinum (1.500–1.699), Berlian (1.700–1.899), Legenda (≥1.900).
- **Musim 4 minggu.** Di awal musim baru: `CR baru = 1.000 + (CR lama − 1.000) × 50%`.
- Clan harus memainkan minimal **10 war ranked** dalam satu musim untuk masuk leaderboard akhir musim.

### 10.6 Hadiah perang
**Per pertandingan ranked** (untuk setiap anggota roster) `[ASUMSI]`
| Hadiah | Menang | Kalah |
|---|---|---|
| Lencana Perang | 30 | 10 |
| Gold | 3.000 | 1.000 |
| Clan EXP (untuk clan) | 500 | 150 |
| Clan Rating | naik sesuai rumus | turun sesuai rumus |

- Hadiah penuh untuk **5 pertandingan pertama per hari** per pemain, setelah itu 25%.
- **Bonus kontribusi:** peringkat 1 di tim (MVP) mendapat Lencana Perang +50%, peringkat 2–3 mendapat +25%.
- Pemain dengan skor kontribusi **di bawah 30% rata-rata timnya** hanya mendapat 50% hadiah, supaya tidak ada yang numpang menang.

**Hadiah akhir musim** (untuk anggota yang ikut minimal 5 war ranked di musim itu)
| Peringkat clan | Hadiah |
|---|---|
| 1 | Gelar "Penguasa Lumareth", Aura Mahkota Clan, skin mount *Grifon Perang*, **Cetak Biru Mitos ×1**, 2.000 Lencana Perang |
| 2–3 | Gelar "Panglima Agung", Aura Panji Emas, Cetak Biru Legendary ×2, 1.200 Lencana Perang |
| 4–10 | Gelar "Jenderal Clan", Jubah Perang, Cetak Biru Legendary ×1, 800 Lencana Perang |
| 11–50 | Bingkai lambang Perak, 400 Lencana Perang |
| Semua clan tier Emas ke atas | Lencana tier di profil, 200 Lencana Perang |

Bendera clan juara dipasang di alun-alun Lumenhaven selama musim berikutnya.

### 10.7 Peringkat kontribusi setelah perang
Setiap pemain mendapat **skor kontribusi** selama perang:

| Aksi | Poin |
|---|---|
| Kill | 100 |
| Assist (memberi damage, heal, atau CC dalam 10 dtk sebelum kill) | 50 |
| Damage ke pemain lawan | 1 per 100 damage |
| Heal ke sekutu | 1 per 80 heal |
| Damage yang diserap (perisai & DEF, untuk tank) | 1 per 150 |
| Ikut merebut altar | 150 |
| Menjaga altar milik tim | 10 per 5 dtk |
| Damage ke Penjaga Lembah | 1 per 200; +100 untuk tiap anggota tim yang memenangkan boss |
| Mati | −10 (skor tidak bisa di bawah 0) |

**Layar hasil perang** tampil ke kedua tim, diurutkan dari skor terbesar:
```
🏆 MENANG   [FJR] Fajar Lumen  1000 : 742  [SNJ] Bayang Senja

#  Pemain       Kelas     K/A/D    Damage   Heal     Altar  Skor
1  👑 Raka      Ranger    9/4/2    48.200   0        2      2.640  MVP
2  Sinta        Mystic    1/11/1   9.800    36.500   1      2.210  Penyembuh Terbaik
3  Bima         Vanguard  3/6/4    12.400   0        4      1.980  Penakluk Altar
4  ...
```
- **Gelar per pertandingan:** **MVP** (skor tertinggi di tim pemenang; di tim yang kalah: **MVP Pantang Menyerah**), **Penyembuh Terbaik**, **Tembok Baja** (damage diserap terbanyak), **Penakluk Altar** (paling banyak merebut altar), **Pemburu Kepala** (kill terbanyak).
- Ada tombol **Bagikan** (tangkapan layar hasil) dan **riwayat 20 perang terakhir** di menu clan.
- Skor kontribusi ranked juga dijumlahkan ke leaderboard **Pahlawan Perang** (§11.1).

### 10.8 Arena 20 pemain & performa HP
Perang Besar 10 vs 10 berarti **20 pemain sungguhan bertarung bersamaan di satu tempat**, yaitu satu server arena. Ini mode paling berat di game, jadi dirancang khusus agar tetap lancar di HP.

| Item | Rencana `[ASUMSI]` |
|---|---|
| Kapasitas server arena | 5v5: 10 pemain + 4 cadangan (maks 14). 10v10: 20 pemain + 6 cadangan (maks 26). Cadangan menunggu di ruang tunggu, bukan di medan perang |
| Ukuran peta | Lembah Pertempuran dibuat kecil dan padat, sekitar 300 × 300 stud, dengan 3 altar, 2 basis, dan dekorasi seperlunya |
| Efek skill (VFX) | Efek milik sendiri tampil penuh. Efek sekutu disederhanakan. Efek lawan hanya yang penting (area bahaya/telegraph selalu tampil). Semua efek memakai object pooling dan tetap di bawah budget partikel PLAN.md §5.2 |
| Avatar | Avatar pemain tetap dipakai, tetapi aksesori disederhanakan di arena (maks 4 aksesori per karakter) agar 20 karakter tidak memberatkan |
| Keterbacaan tim | Nama, lingkaran di kaki, dan garis luar berwarna tim (biru = tim sendiri, merah = lawan) |
| Animasi | `Animator.EvaluationThrottled` dihormati; karakter jauh dianimasikan lebih jarang |
| Jaringan | Gerak dan aksi lewat Server Authority. Angka damage dan efek kecil memakai UnreliableRemoteEvent. Tidak ada pengiriman data per frame |
| Target performa | **30 FPS di HP murah** dan 60 FPS di HP menengah saat 20 pemain bertarung bersamaan di satu altar |

**Cara mengujinya:** mode uji multi-klien di Roblox Studio hanya mendukung sampai 8 klien sekaligus. Jadi uji beban 20 pemain harus dilakukan dengan playtest sungguhan (teman, komunitas, atau sesi uji terjadwal) sebelum Perang Besar dibuka untuk umum. Mode 5v5 dirilis lebih dulu, dan 10v10 menyusul setelah lolos uji beban.

### 10.9 Live chat clan
Chat clan berjalan **real-time lintas server**. Anggota yang sedang bermain di server mana pun (kota, dungeon, atau arena) melihat pesan yang sama dalam ±1–2 dtk.

| Fitur | Rincian `[ASUMSI]` |
|---|---|
| Tempat | Tab **Clan** di jendela chat dan panel chat di menu clan. Ikon clan menampilkan jumlah pesan yang belum dibaca |
| Batas pesan | Maks 200 karakter, 1 pesan per 2 dtk per pemain (dicek di server) |
| Riwayat | 50 pesan terakhir tampil saat panel dibuka, disimpan maks 24 jam (lihat catatan teknis §10.10) |
| Pesan sistem | Otomatis: anggota masuk, keluar, atau naik jabatan; "Perang ditemukan"; hasil perang (menang/kalah + MVP); clan naik level; misi mingguan clan selesai; donasi ≥ 5.000 Gold |
| Sebut nama | `@nama` mengirim notifikasi ke anggota itu, juga di layar HP saat panel chat tertutup |
| Pengumuman | Ketua/Wakil bisa menyematkan 1 pengumuman di atas chat (maks 150 karakter, diganti maks 1x per 60 dtk) |
| Chat cepat | Tombol pesan siap pakai untuk HP: "Ayo war!", "Siap", "Butuh party", "Terima kasih", "Sebentar". Teksnya tetap buatan game |
| Aksi dari nama | Ketuk nama pengirim untuk melihat profil, mengundang ke party, atau menawarkan trade |
| Moderasi clan | Ketua/Wakil bisa membisukan anggota di chat clan selama 10 menit, 1 jam, atau 24 jam. Setiap pemain bisa memblokir pemain lain dan melaporkan pesan lewat menu lapor Roblox |

**Chat tim saat Clan War:** di arena, tab Clan diganti tab **Tim**, yang hanya bisa dibaca roster sendiri. Tersedia juga chat cepat khusus perang yang sekaligus memasang penanda di peta: "Serang A/B/C", "Bertahan di sini", "Mundur", "Boss!", dan "Butuh heal". Di HP, ini lebih praktis daripada mengetik sambil bertarung.

**Keamanan & umur**
- Semua pesan ketikan pemain melewati filter chat Roblox. Pesan yang gagal difilter tidak ditampilkan.
- Pemain yang chat-nya dimatikan (oleh pengaturan umur atau orang tua) tidak bisa mengirim atau membaca pesan ketikan. Panel chat menjelaskan hal ini, dan pesan sistem tetap tampil. Apakah pemain ini boleh memakai chat cepat perlu dicek di aturan Roblox.
- Chat clan tidak boleh dipakai untuk jual beli dengan uang nyata (§12.7).

### 10.10 Catatan teknis (Roblox)
- **Data clan:** DataStore `Clans` dengan key `Clan_{clanId}`. Nama unik dipesan lewat DataStore `ClanNames` (key = nama huruf kecil → clanId) memakai `UpdateAsync`, supaya dua clan tidak bisa mengambil nama yang sama. Data pemain (`User_{UserId}`) hanya menyimpan `clanId` dan jabatan.
- **RTBF:** daftar anggota clan berisi UserId pemain lain, dan key clan tidak mengikuti pola `User_{UserId}`. Jadi saat ada permintaan hapus data (RTBF), UserId pemain itu harus dihapus juga dari daftar anggota clan.
- **Filter teks:** nama, tag, dan deskripsi clan difilter di server dengan `TextService:FilterStringAsync` + `GetNonChatStringForBroadcastAsync`, maksimal 1 perubahan per pemain per 60 dtk, dan difilter ulang saat pemiliknya masuk server. Jika filter gagal, teks tidak ditampilkan.
- **Live chat clan:**
  - Dalam satu server, chat memakai `TextChatService` dengan satu `TextChannel` per clan (`Clan_{clanId}`), dan anggota ditambahkan dengan `TextChannel:AddUserAsync`. Filter dan izin chat ditangani TextChatService; pengecekan izin memakai `TextChatService:CanUserChatAsync`.
  - Antar server, pesan diteruskan lewat `MessagingService` dengan satu topik per clan. Perhatikan kuota pesan `MessagingService` per server.
  - **Wajib dicek di dokumentasi TextChatService terbaru sebelum dibangun:** cara memfilter pesan terusan dan riwayat untuk tiap penerima. Studio belum terbuka saat bagian ini ditulis. Jangan memakai API lama seperti `Chat:FilterStringForBroadcast` atau `GetChatForUserAsync`. Jika cara resminya tidak mendukung riwayat, riwayat dibatasi ke pesan sistem saja.
  - Pengumuman yang disematkan adalah teks non-chat yang disimpan. Teks ini difilter dengan `TextService:FilterStringAsync` + `GetNonChatStringForBroadcastAsync`, maksimal 1x per 60 dtk, dan difilter ulang saat penulisnya masuk server.
- **Lintas server:** notifikasi clan dan undangan perang memakai `MessagingService`. Antrean matchmaking (SortedMap berdasarkan CR) dan kode room (HashMap dengan kedaluwarsa) memakai `MemoryStoreService`.
- **Arena:** `TeleportService:ReserveServer` lalu kedua roster diteleport ke sana. Stat tiap pemain dibaca dari gear yang dipakainya, lalu skor dan kontribusi dihitung di server arena (Server Authority), lalu hasilnya ditulis ke DataStore clan dan pemain.

---

## 11. Leaderboard

### 11.1 Leaderboard pemain
| Papan | Yang diukur | Periode | Hadiah |
|---|---|---|---|
| **Level** | Level + total EXP | Sepanjang masa | Tidak ada (prestise saja) |
| **Kekuatan** | Power Score (lihat di bawah) | Sepanjang masa | Tidak ada (prestise saja) |
| **Pahlawan Perang** | Total skor kontribusi Clan War ranked | Musim (4 minggu) | Top 1: gelar unik, Top 10: aura, Top 100: bingkai nama |
| **Pembasmi Raksasa** | Damage ke World Boss | Mingguan (reset Senin 00:00 WIB) | Top 10: aura mingguan, Top 100: Lencana Perang |
| **Pandai Agung** | Keahlian Tempa + jumlah hasil tempa Sempurna | Sepanjang masa | Top 10: gelar "Pandai Agung" |
| **Penakluk Dungeon** | Waktu clear tercepat per dungeon (party) | Musim | Top 10 party: gelar dungeon |

`Power Score = ATK × 2 + DEF × 1,5 + HP × 0,2 + Crit Rate(%) × 10 + total tier Orb × 50` `[ASUMSI]`

Tiap papan punya tab **Global** (Top 100), **Teman**, dan **Posisiku** (peringkat sendiri dan selisih ke peringkat di atasnya). Papan Level dan Kekuatan sengaja tanpa hadiah supaya tidak mendorong grinding berlebihan.

### 11.2 Leaderboard clan
| Papan | Yang diukur | Periode |
|---|---|---|
| **Peringkat Clan War** | Clan Rating (minimal 10 war ranked) | Musim |
| **Clan Terkuat** | Level clan + Clan EXP | Sepanjang masa |
| **Clan Pemburu Raksasa** | Total damage anggota ke World Boss | Mingguan |

Setiap baris menampilkan peringkat, lambang, nama `[TAG]`, tier, CR, menang/kalah musim ini, dan jumlah anggota. Ketuk sebuah clan untuk membuka profilnya: anggota, riwayat perang, dan tombol **Lamar**.

Di alun-alun Lumenhaven ada **papan fisik** berisi Top 10 clan dan Top 10 Pahlawan Perang, diperbarui tiap 5 menit.

### 11.3 Catatan teknis (Roblox)
- Tiap papan = 1 `OrderedDataStore` bernilai integer. Key pemain `User_{UserId}`, key clan `Clan_{clanId}`. Papan musiman/mingguan memakai nama berversi, mis. `WarHero_S1`, `BossDamage_W52`.
- Skor hanya ditulis dari server, setelah kejadian (selesai perang, naik level, World Boss selesai), bukan per detik. Top 100 dibaca dengan `GetSortedAsync` lalu di-cache 60 dtk.
- Tab Teman: `GetFriendsWhoPlayedAsync` + `BatchGetAsync` (maks 100 key per panggilan), dibungkus `pcall` dan di-cache.
- Papan Level bisa didaftarkan sebagai **leaderboard bawaan Roblox** (tab Friends/Global di player list) lewat Creator Hub; ini butuh game yang sudah dipublish.
- Waktu clear (makin kecil makin bagus) disimpan sebagai nilai terbalik agar urutan `OrderedDataStore` tetap benar.

---

## 12. Jual Beli & Gift antar Pemain

### 12.1 Ringkasan
| Fitur | Cara | Lintas server? |
|---|---|---|
| **Trade langsung** | 2 pemain berdekatan saling menukar item dan Gold | Tidak (harus satu server) |
| **Pasar Lumenhaven** | Pasang barang dengan harga Gold; pemain lain membelinya kapan saja, walau penjual sedang offline | Ya |
| **Kirim Hadiah (Gift)** | Kirim item atau Gold ke teman Roblox atau anggota clan lewat Kotak Surat | Ya |

### 12.2 Aturan umum `[ASUMSI]`
- **Syarat:** Lv 10, umur akun Roblox minimal 7 hari, dan sudah bermain minimal 3 jam di game ini. Syarat ini menghambat akun palsu (alt) untuk memindahkan barang.
- **Bisa dipindahtangankan:** Gold, material, consumable, Orb, Cetak Biru dari drop/toko, dan gear yang **belum pernah dipakai**.
- **Tidak bisa dipindahtangankan:**
  - Permata dan semua Lencana (Perang, Clan, Token Dungeon)
  - Item yang dibeli dengan Robux atau Permata
  - Item terikat: gear yang sudah dipakai, item cerita, dan hadiah musim Clan War (termasuk Cetak Biru Mitos dari hadiah musim)
- Jika nanti item berbayar (Robux) ingin dibuat bisa di-trade, wajib cek `PolicyService` (`IsPaidItemTradingAllowed`) untuk kedua pemain.
- Semua transaksi tercatat di log untuk menangani penipuan dan exploit.

### 12.3 Trade langsung
1. Pemain A meminta trade ke pemain B yang berada dalam jarak 20 stud. B menerima.
2. Keduanya memasukkan hingga **8 item + Gold** ke jendela trade.
3. Keduanya menekan **Kunci**. Jika salah satu mengubah isi, kunci kedua sisi lepas otomatis.
4. Setelah keduanya mengunci, tombol **Konfirmasi** baru aktif setelah 3 dtk (mencegah tukar barang di detik terakhir).
5. Keduanya konfirmasi → server memindahkan semua barang sekaligus. Jika satu bagian gagal, semuanya dibatalkan.

- Pajak **5%** dari Gold yang dipindahkan (penyerap Gold di ekonomi).
- Tiap item menampilkan **harga pasar rata-rata 7 hari**, supaya pemain baru tidak mudah tertipu.

### 12.4 Pasar Lumenhaven (jual beli)
Dibuka lewat NPC **Lysa** atau papan pasar di kota. Pemilik Game Pass VIP bisa membukanya dari mana saja.

**Menjual**
- Pilih item, jumlah, dan harga per unit dalam Gold.
- **Biaya pasang 1%** dari total harga (minimal 50 Gold, tidak dikembalikan). Barang langsung ditahan sistem, jadi tidak bisa dijual dua kali.
- **Masa tayang 48 jam.** Jika tidak laku, barang kembali lewat Kotak Surat.
- **Slot jualan:** 8 (VIP +4).
- **Batas harga:** 50%–300% dari harga referensi item. Harga referensi = rata-rata transaksi 7 hari terakhir, atau harga dasar untuk item yang belum pernah dijual. Ini mencegah pencucian Gold dan jual beli dengan uang nyata.
- Saat laku, penjual menerima Gold dikurangi **pajak 5%** di Kotak Surat, walaupun sedang offline.

**Membeli**
- Cari berdasarkan kategori, kelas, rarity, level, atau nama. Hasil diurutkan dari yang termurah.
- Bisa membeli sebagian dari tumpukan (mis. 20 dari 100 Kristal Es).
- Barang langsung masuk tas, atau ke Kotak Surat jika tas penuh.
- Grafik harga 7 hari tampil di setiap item.

### 12.5 Kirim Hadiah (Gift)
- **Penerima:** teman Roblox atau anggota clan yang sama. Gift ke orang asing tidak bisa, untuk mengurangi penipuan dan pemindahan barang dari akun palsu.
- **Isi:** 1–5 item dan/atau Gold, ditambah pesan singkat (maks 100 karakter, difilter).
- **Batas harian:** 5 hadiah dan maksimal 50.000 Gold per hari.
- **Ongkos kirim:** 5% untuk Gold, 100 Gold per item.
- Sebelum terkirim ada konfirmasi kedua. Setelah terkirim, hadiah tidak bisa dibatalkan.
- Hadiah masuk Kotak Surat penerima. Jika tidak diambil dalam 30 hari, hadiah kembali ke pengirim.

### 12.6 Kotak Surat
Tempat semua kiriman lintas server: hasil penjualan pasar, barang pasar yang tidak laku, hadiah dari pemain lain, hadiah musim, dan kompensasi dari tim game. Maksimal 50 surat; surat kedaluwarsa setelah 30 hari (hadiah pemain kembali ke pengirim).

### 12.7 Anti-penipuan & anti-exploit
- Semua proses dijalankan dan divalidasi di server. Klien hanya mengirim permintaan.
- **Escrow:** barang untuk pasar dan gift diambil dari tas pengirim lebih dulu, baru ditayangkan atau dikirim.
- Satu barang di pasar tidak bisa dibeli dua orang sekaligus (klaim pembelian bersifat atomik).
- Setiap transaksi punya **ID unik**, jadi jika server mengulang proses, barang tidak terkirim dua kali.
- **Rate limit** per pemain, mis. 1 aksi pasar per 2 dtk dan 1 permintaan trade per 5 dtk.
- **Penandaan otomatis** untuk ditinjau: transfer besar ke akun baru, harga yang selalu di batas ekstrem, dan satu akun yang menerima barang dari banyak akun baru.
- Peringatan di jendela trade: *"Tim game tidak pernah meminta itemmu."*
- Jual beli item game dengan uang nyata atau Robux di luar game melanggar aturan dan bisa berujung banned.

### 12.8 Catatan teknis (Roblox)
- **Listing pasar:** DataStore `Market` menjadi catatan resmi (escrow), dan `MemoryStoreService` SortedMap per kategori (urut harga) menjadi indeks pencarian cepat. Indeks MemoryStore bisa dibangun ulang dari DataStore jika hilang.
- **Kotak Surat:** DataStore `Mail` dengan key `User_{UserId}` (sesuai pola RTBF), ditulis memakai `UpdateAsync` dari server mana pun dan diambil saat pemain online.
- **Urutan pemindahan barang:** keluarkan dari pengirim → catat transaksi dengan ID unik → masukkan ke penerima. Semua memakai session lock data pemain (PLAN.md §6).
- **Pesan hadiah:** difilter dengan `TextService:FilterStringAsync` lalu `GetNonChatStringForUserAsync` untuk penerima; jika filter gagal, pesan tidak ditampilkan.
- **Pemantauan ekonomi:** aliran Gold (masuk/keluar lewat pajak, pasar, gift) dicatat sebagai economy event di `AnalyticsService`.

---

## Lampiran: Yang perlu diputuskan / dikembangkan berikutnya
1. ~~Tema & nama~~ **Diputuskan 19 Des 2026:** tema fantasi, game **Orbbound: Heirs of Lumen**, dunia **Lumareth** (sebelumnya "Velmora", diganti karena sudah ada MMORPG Steam bernama *Velmora Online*). Nama lain (Lumenhaven, Ordo Senja) masih bisa diubah.
2. Konsep visual per wilayah (moodboard) sebelum Fase 0 mulai membangun scene uji.
3. Dialog lengkap tiap misi utama (naskah).
4. Balancing angka setelah vertical slice bisa dimainkan, termasuk biaya clan, hadiah perang, dan peluang Cetak Biru.
5. Desain peta Lembah Pertempuran (posisi 3 altar, basis, jalur) dan uji 5v5 di HP.
6. Konten v2: wilayah baru Lv 30–50, kelas ke-4, Clan Hall, arena PvP solo/duel, housing.
7. Saat Studio terbuka: cek dokumentasi TextChatService untuk chat clan lintas server (filter pesan terusan, riwayat, dan chat cepat untuk pemain yang chat-nya dimatikan), lihat §10.10.
8. Harga Koleksi Butik (§8.6) dibandingkan dengan game Roblox sejenis sebelum rilis.
