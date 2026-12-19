# Plan — MMORPG Roblox (grafik bagus, lancar di HP)

> Versi 0.1 · 19 Des 2026 · status: draft, menunggu keputusan di bagian **Pertanyaan Terbuka**
> Nama game: **Orbbound: Heirs of Lumen** · dunia: **Lumareth**

---

## 1. Visi singkat

MMORPG fantasi orisinal di Roblox, **mobile-first**: dimainkan nyaman dengan jempol, tampil cantik di HP kelas menengah, dan tetap stabil di HP murah. Pemain bertualang bersama di kota hub, berburu di zona terbuka, masuk dungeon bersama party, dan naik level dari gear serta skill.

**Prinsip utama "bagus tapi lancar":**
1. **Gaya visual stylized, bukan realistis.** Warna kuat, tekstur hand-painted, pencahayaan dramatis. Tampil indah tanpa poligon dan tekstur besar.
2. **Budget dulu, konten kemudian.** Setiap zona punya batas part, triangle, tekstur, lampu, dan partikel (lihat §5). Konten yang melebihi batas tidak di-merge.
3. **Server yang memutuskan, klien yang menampilkan.** Logika game ada di server (anti-cheat). Efek visual dan suara hanya di klien.
4. **Uji di HP sungguhan sejak minggu pertama**, bukan hanya di emulator Studio.

---

## 2. Target teknis

| Item | HP murah (≈3 GB RAM, Android) | HP menengah | PC |
|---|---|---|---|
| FPS | 30 stabil | 60 | 60+ |
| Memori klien | < 1 GB | < 1.5 GB | bebas |
| Waktu masuk ke kota | < 20 dtk | < 12 dtk | < 8 dtk |
| Pemain per server | 30–40 (rekomendasi awal, dinaikkan setelah profiling) | | |
| Arena Clan War 10v10 | 30 FPS dengan 20 pemain bertarung bersamaan | 60 FPS | 60+ |

> Angka di atas adalah target kerja, akan disesuaikan setelah profiling di perangkat sungguhan (Fase 0).

---

## 3. Gameplay inti (rekomendasi untuk v1)

- **Kamera & kontrol:** kamera orang ketiga, joystick kiri, di kanan ada 1 tombol serang + 4 tombol skill + 1 tombol dodge. **Auto-target** ke musuh terdekat agar nyaman di layar sentuh.
- **Combat:** action-lite (hit di-validasi server, cooldown skill, i-frame saat dodge). Tidak berbasis fisika rumit, jadi ringan di server.
- **Kelas (v1):** 3 kelas: Vanguard (tank/melee), Ranger (jarak jauh), Mystic (sihir/support). Tiap kelas punya 5 skill aktif (4 bisa dipasang) + 1 Ultimate di Lv 25. Detail di GDD §3.
- **Progresi:** level 1–30 di v1, stat (HP/ATK/DEF/SPD/CRIT), gear dengan rarity (Common → Legendary), upgrade/enhance gear.
- **Loop harian:** quest utama + quest harian, berburu monster di zona, dungeon party (2–4 orang), world boss terjadwal.
- **Sosial:** party, clan (dibuat dengan Gold) + **Clan War** 5v5/10v10 antar pemain sungguhan (stat sesuai gear masing-masing), chat, leaderboard pemain & clan.
- **Ekonomi pemain:** trade langsung, Pasar Lumenhaven (jual beli dengan Gold), dan gift item/Gold ke teman atau anggota clan lewat Kotak Surat.
- **Menempa:** item eksklusif (Epic/Legendary/Mitos) yang hanya bisa didapat dari tempa.

---

## 4. Arsitektur teknis

### 4.1 Fitur Roblox terkini yang dipakai (per best practice Roblox Des 2026)

| Kebutuhan | Pakai | Bukan (cara lama) |
|---|---|---|
| Anti-cheat gerak & combat | **Server Authority** (`Workspace.AuthorityMode = Server`, `RunService:BindToSimulation`) | `SetNetworkOwner`, cek speed manual |
| Input HP/PC/gamepad | **Input Action System** (`InputContext`, `InputAction`, `InputBinding`) | `ContextActionService`, `UserInputService.InputBegan` |
| Layout UI per perangkat | `UserInputService.PreferredInput` | cek `TouchEnabled` |
| Gerak karakter (lari, dash) | **Character Controller Library** (AbilityManager) | ubah `WalkSpeed`/`ChangeState` |
| Animasi (idle/lari/serang) | **Animation Graphs** (`track:SetParameter`) | blend manual pakai `AdjustWeight` |
| Rig karakter | AnimationConstraint joints (wajib untuk semua R15 mulai 18 Feb 2027) | edit `Motor6D.C0/C1` |
| Dunia besar tetap ringan | **StreamingEnabled** + **SLIM** untuk model statis & avatar jauh | menaikkan radius streaming |
| Variasi terrain | `Terrain:SetMaterialSlot` (material kustom per area) | `SetMaterialColor` global |
| Audio | Audio API (`AudioPlayer`, `AudioEmitter`, `Wire`) | `Sound`, `SoundGroup` |
| Mulai gameplay | tunggu `Player.Presence == Connected` (ada pre-roll ad di mobile) | langsung di `PlayerAdded` |
| Party lintas server | **Party API** (`Player.PartyId`, `SocialService`) | `TeleportPartyAsync` (deprecated) |
| Save data | DataStore dengan key `User_{UserId}` + session lock (siap untuk RTBF) | key dari nama / GUID |
| Leaderboard | `OrderedDataStore` | papan custom |
| Gacha/loot berbayar | wajib `PolicyService` + tampilkan % peluang | tanpa cek kebijakan |

### 4.2 Struktur dunia (places)

```
Universe
├── Hub Town (place utama)      → kota, NPC quest, toko, bank, NPC clan & arena
│   └── Zona terbuka 1–3        → dalam place yang sama, di-stream
├── Dungeon place               → reserved server per party (TeleportService)
├── Clan War arena              → reserved server per pertandingan (matching via MemoryStoreService)
└── World Boss arena (Fase 4)   → server khusus terjadwal
```
"Terasa MMO" walau tiap server terbatas pemainnya: chat global, clan, dan party lintas server lewat **MessagingService** dan **MemoryStoreService**.

### 4.3 Struktur kode

```
ReplicatedStorage/
  Shared/        → modul dipakai server & klien (Config, Types, Combat sim, Util)
  InputContexts/ → InputContext + InputAction
  Assets/        → VFX, UI template (di-clone, bukan dibuat per frame)
ServerScriptService/
  Services/      → DataService, CombatService, MobService, QuestService,
                   InventoryService, CraftService, PartyService, ClanService,
                   ClanWarService, LeaderboardService, TradeService,
                   MarketService, MailService, ShopService
StarterPlayerScripts/
  Controllers/   → CameraController, UIController, VFXController, AudioController
StarterGui/      → HUD, Inventory, Quest, Shop (responsive)
```
- **Tooling:** kode Luau disimpan di folder ini dan di-sync ke Studio dengan **Rojo**, supaya bisa versioning dengan git. Map dan aset 3D dikerjakan di Studio.
- **Data config** (item, mob, skill, quest) dalam bentuk tabel di `Shared/Config`, supaya balancing tidak perlu mengubah logika.
- **Jaringan:** RemoteEvent hanya untuk aksi pemain (pakai skill, beli, equip). Efek yang sering (hit spark, angka damage) memakai **UnreliableRemoteEvent**. Tidak ada kirim data per frame.

---

## 5. Strategi grafik & performa mobile

### 5.1 Arah visual
- Stylized/hand-painted, palet warna per zona (mis. Hutan = hijau-emas, Gurun = oranye-ungu senja).
- Lighting: `ShadowMap` + `Atmosphere` + `ColorCorrection` + `Bloom` ringan. `SunRays` hanya di zona tertentu. Roblox otomatis menurunkan kualitas di perangkat lemah, jadi pastikan scene tetap bagus di setting grafik rendah.
- Tampilan "mahal" didapat dari **komposisi, warna, kabut, dan skybox**, bukan dari jumlah detail.

### 5.2 Budget per zona (aturan merge)
| Item | Batas |
|---|---|
| Instance total di zona | ≤ 15.000 |
| Triangle per MeshPart | props ≤ 2k, hero asset ≤ 10k |
| Tekstur | 512 px default, 1024 px hanya untuk hero asset |
| SurfaceAppearance (PBR) | hanya hero asset |
| Lampu dinamis (Point/Spot) terlihat bersamaan | ≤ 8 |
| Partikel aktif | ≤ 300 partikel di layar; `Rate` rendah, `LightEmission` hemat |
| Mob aktif per zona | ≤ 40, AI di-update 5–10x/detik (bukan per frame) |

### 5.3 Teknik
- **StreamingEnabled** dengan radius wajar; bangunan/gunung statis dikelompokkan dalam `Model` dengan `LevelOfDetail = SLIM` (perlu place dipublish + Team Create aktif; fitur ini masih beta).
- Dekorasi: `CanCollide`, `CanQuery`, `CanTouch` = false; `CastShadow` = false untuk props kecil; `CollisionFidelity = Box`.
- **Pakai ulang mesh yang sama** (Roblox meng-instance mesh identik), hindari Union berlebihan.
- **Object pooling** untuk VFX, proyektil, dan angka damage.
- `Animator.EvaluationThrottled` dihormati; mob jauh tidak dianimasikan penuh.
- Menu **Graphics Preset** di game: Low / Medium / High (matikan bloom, partikel dikurangi, rumput dikurangi).
- Profiling rutin: MicroProfiler, Developer Console (Memory), Device Simulator Studio, ditambah **2 HP Android asli** (murah & menengah).

---

## 6. Data & ekonomi

- **Satu key per pemain:** `User_{UserId}` berisi profil (level, exp, gold, inventory, equipment, quest, setting). Session lock agar tidak terjadi duplikasi item saat pindah server.
- Autosave tiap 2–3 menit + saat keluar + `BindToClose`.
- **Ekonomi:** gold dari mob/quest, sink gold dari enhance, repair, dan pajak trade. Log transaksi penting (trade, beli) untuk deteksi exploit.
- Trade, Pasar, dan Gift: semua divalidasi server dengan escrow dan ID transaksi unik; detail aturannya di GDD §12. Item berbayar (Robux) terikat di v1; jika nanti bisa ditrade, wajib cek `IsPaidItemTradingAllowed`.

---

## 7. Monetisasi (adil, tidak pay-to-win keras)

- Game Pass: VIP (exp +20%, slot bank tambahan), kosmetik.
- Developer Product: gem untuk kosmetik, skip waktu, slot inventaris.
- Kosmetik (skin senjata, aura, mount) adalah sumber utama.
- **Koleksi Butik:** senjata & armor bernama yang dibeli dengan Robux (Developer Product). Stat dan efeknya setara item gratis di tier yang sama, stat tambahannya dikunci di nilai tengah, rarity maksimal Epic, terikat akun, dan tampilannya bisa dipakai sebagai skin. Detail di GDD §8.6.
- **Tidak ada loot box berbayar di v1.** Kalau nanti ditambah, wajib cek `PolicyService` dan tampilkan peluang %.

---

## 8. Roadmap bertahap

### Fase 0 — Fondasi & uji performa (±2 minggu)
- [ ] Repo git sendiri di folder ini, setup Rojo, struktur folder §4.3
- [ ] Place baru: `AuthorityMode = Server`, `PlayerScriptsUseInputActionSystem = Enabled`, StreamingEnabled, Character Controller Library *(beberapa setting ini harus kamu nyalakan manual di Studio)*
- [ ] Scene uji: 1 area kecil dengan gaya visual target, lalu ukur FPS & memori di HP asli
- [ ] Tetapkan budget final §5.2 dari hasil ukur

**Selesai jika:** scene uji jalan 30 FPS di HP murah dan gaya visual disetujui.

### Fase 1 — Vertical slice (±4–6 minggu)
- [ ] DataService (save/load, session lock)
- [ ] Gerak + kamera + kontrol sentuh (Input Action System)
- [ ] Combat: 1 kelas (Vanguard), serangan dasar + 4 skill + dodge, server authority
- [ ] 3 jenis mob + 1 mini boss, spawn & AI sederhana
- [ ] Level/exp, inventory, equip gear, drop loot
- [ ] 5 quest, HUD mobile (HP bar, skill bar, minimap sederhana)
- [ ] 1 zona hutan + bagian kecil kota

**Selesai jika:** 10 orang bisa main bareng 20 menit di HP tanpa lag, dan progres tersimpan.

### Fase 2 — Konten inti (±6–8 minggu)
- [ ] Kelas Ranger & Mystic
- [ ] Kota hub lengkap + 3 zona (Hutan, Gurun, Salju) level 1–30
- [ ] Toko NPC, enhance gear, bank
- [ ] 1 dungeon party (reserved server + Party API)
- [ ] Animation Graph untuk semua karakter & mob

### Fase 3 — Sosial, clan & ekonomi (±9 minggu)
- [ ] Party, chat (TextChatService)
- [ ] Live chat clan lintas server, chat cepat, dan chat tim di Clan War (GDD §10.9)
- [ ] Trade langsung, Pasar Lumenhaven, Kotak Surat, dan Gift (GDD §12)
- [ ] Clan: buat (Gold), jabatan, level, kas, misi & toko clan, filter nama (GDD §10.1–10.2)
- [ ] Clan War 5v5: arena Lembah Pertempuran, auto-matching (CR + Power Score) + room, cadangan, skor kontribusi & layar hasil (GDD §10.3–10.7)
- [ ] Clan War 10v10: optimasi arena 20 pemain + uji beban dengan 20 pemain sungguhan sebelum dibuka (GDD §10.8)
- [ ] Clan Rating, musim, hadiah perang
- [ ] Leaderboard pemain & clan (GDD §11)
- [ ] Tempa item eksklusif + Keahlian Tempa (GDD §8.5)
- [ ] Quest harian, login reward
- [ ] Logging ekonomi & anti-exploit (termasuk deteksi win trading dan transfer mencurigakan)

**Selesai jika:** 2 clan (5v5) bisa saling menemukan lewat matching dan room, perang selesai dengan skor yang benar, hadiah & CR tersimpan, leaderboard terbarui, dan barang dari pasar/gift sampai ke pemain di server lain tanpa hilang atau dobel. 10v10 dibuka setelah uji 20 pemain mencapai target FPS.

### Fase 4 — Polish & launch (±4 minggu)
- [ ] World boss terjadwal
- [ ] Monetisasi (Game Pass, Dev Product, toko kosmetik, Koleksi Butik GDD §8.6)
- [ ] Tutorial onboarding (5 menit pertama)
- [ ] Analytics (funnel tutorial, retensi D1/D7, ekonomi)
- [ ] Profiling akhir di 3+ perangkat, graphics preset
- [ ] Soft launch → perbaikan → rilis publik

**Total perkiraan: ±7 bulan** untuk 1 developer + bantuan AI (bisa lebih cepat jika ada 3D artist).

---

## 9. Risiko & mitigasi

| Risiko | Mitigasi |
|---|---|
| Grafik bagus tapi lag di HP | Budget per zona + uji di HP asli tiap fase; graphics preset |
| Duplikasi item / exploit | Server authority, session lock, validasi semua Remote di server, log ekonomi |
| Scope terlalu besar ("MMO") | Vertical slice dulu; fitur baru hanya setelah slice stabil |
| Fitur beta (SLIM, RTBF) belum aktif di place | Punya fallback: streaming biasa + skybox/kabut untuk menyembunyikan jarak |
| Aset 3D butuh waktu | Pakai generator Roblox (mesh/material/texture) untuk prototipe, lalu ganti aset final secara bertahap |
| Perubahan joint R15 (Feb 2027) | Sejak awal tidak menyentuh `Motor6D`, pakai `AnimationConstraint`/IKControl |
| Antrean Clan War sepi saat pemain masih sedikit | Awal rilis: perang dipusatkan di jam tertentu, room war sebagai alternatif, rentang matching melebar otomatis |
| Clan War berat sebelah karena gear/level jauh berbeda | Stat sengaja mengikuti gear; matching memakai CR + rata-rata Power Score, aturan PvP (damage −40%, kebal CC), item Robux hanya setara item gratis (maks Epic), pantau win rate per kelas |
| Pemain menganggap Koleksi Butik pay-to-win | Stat sama dengan item gratis dan dikunci di nilai tengah, maks Epic, tanpa Legendary/Mitos/bahan enhance; tulis jelas di toko "stat sama dengan [pasangan gratis]" |
| Chat clan lintas server melanggar aturan filter Roblox | Pakai TextChatService, cek dokumentasi terbaru sebelum membangun relai lintas server, batasi 1 pesan/2 dtk, sediakan bisukan/blokir/lapor (GDD §10.9–10.10) |
| 20 pemain di satu arena membuat HP murah lag | Peta kecil, budget VFX per pemain, aksesori disederhanakan, 5v5 dirilis dulu, 10v10 menunggu uji beban (GDD §10.8) |
| Penipuan, akun palsu, jual beli uang nyata, duplikasi lewat pasar/gift | Escrow, ID transaksi unik, syarat umur akun & jam main, gift hanya ke teman/clan, batas harga & harian, log dan penandaan otomatis (GDD §12.7) |

---

## 10. Pertanyaan terbuka (perlu keputusanmu)

> Desain konten (story, misi, kelas, NPC, Orb, monster, senjata, item) ada di [GDD.md](GDD.md). GDD itu memakai asumsi fantasi orisinal (dunia Lumareth) dan combat action-lite.

### Keputusan (19 Des 2026)
| # | Topik | Keputusan |
|---|---|---|
| 1 | Tema | **Fantasi (dunia Lumareth, [GDD.md](GDD.md))** ✅. Konsep Nusantara hanya arsip dan tidak disimpan di repo ini |
| 2 | Gaya combat | **Action-lite + auto-target** ✅ |
| 3 | Tim | **Sendiri + AI** ✅. Aset 3D memakai generator Roblox, Creator Store, dan aset bebas lisensi; scope dijaga ketat |
| 4 | Target pemain | **13+** ✅. Isi kuesioner Maturity & Compliance di Creator Hub (kemungkinan label Mild/Moderate karena kekerasan fantasi & makhluk mistis). UI dua bahasa: Indonesia + Inggris |
| 5 | Nama | Game: **Orbbound: Heirs of Lumen** (singkat *Orbbound*) ✅. Dunia: **Lumareth** ✅ (menggantikan "Velmora") |
| 6 | Clan War | Pemain sungguhan tanpa bot, stat sesuai gear masing-masing, aturan PvP sama untuk semua (damage −40%, heal −30%, CC −50%, kebal CC 3 dtk) ✅. Lihat GDD §10.3 |
| 7 | Item Robux | Senjata & armor Robux punya stat setara item gratis di tier yang sama dengan tampilan eksklusif, maks Epic ✅. Lihat GDD §8.6 |

**Catatan cek nama (web, 19 Des 2026):**
- Belum ketemu yang memakai: *Orbbound*, *Heirs of Lumen*, *Lumareth*.
- Sudah dipakai sehingga dihindari: *Lumenfall* (Roblox & Steam), *Velmora Online* (MMORPG di Steam), *Aurendor* (Steam, mirip "Aurendal"), dan nama berkata "Shard" yang sudah ramai di Roblox (ShardFall Online, Shards of Genesis).

### Masih terbuka
1. Cek langsung "Orbbound" di pencarian Roblox dan merek di PDKI sebelum dipakai final (pengecekan web terbatas).
2. Apakah place sudah dibuat/dipublish di akun Roblox kamu.
