# LOG PERUBAHAN — Universal Item Inspect v1

> Dokumentasi sesi pengerjaan mod. Gaya log "ironman": satu sesi = satu "Test",
> tiap poin (A, B, C, ...) = satu perubahan. Semua deskripsi dalam Bahasa Indonesia.
> Catatan: sebagian besar repositori ini dibuat dengan bantuan AI; perubahan di bawah
> perlu dikonfirmasi ulang di dalam game.

## Test 1 — 2026-12-24 14:26 (WIB)

### A. Sinkronisasi `README_INSTALL.txt` ke `README.md`
File panduan instalasi masih versi lama (Prototype v0.1, 3 file). Disesuaikan dengan
`README.md` yang sudah Beta:
- Status: `Prototype v0.1 (Drink, Smoke & Food)` -> `Beta / WIP`.
- `ISI PAKET`: dari 3 file -> 13 file (8 `.ltx`: base + 6 kategori + live, `st_uni_inspect.xml`, 4 skrip).
- `SYARAT`: tambah FDDA Enhanced Animations + catatan cache `dltx_use_cache` (G.A.M.M.A.).
- Tambah blok `FITUR TAMBAHAN` (MCM aura kilat, Live Editor, Checklist).
- `CATATAN`: tambah error `model has no motion [idle]` + opsi atur pose via Live Editor.
- Tambah blok `LAPOR BUG / KONTRIBUSI` (link Issue + disclaimer AI).
- Nama zip `Universal_Item_Inspect_v0.1.zip` -> `Universal_Item_Inspect.zip`.

### B. Perbaiki item rokok yang tampil jadi roti
- **Root cause:** di `mod_system_uni_inspect_smoking.ltx`, 9 item rokok punya
  `item_visual` yang **dikomentari** -> otomatis warisi base HUD
  (`item_visual = dynamics\artefacts\af_misery_bread_inspect`) -> semua jadi "roti".
- **Perbaikan:** tiap item rokok kini menunjuk asset smokes yang valid:
  - cigarettes, cigarettes_lucky, cigarettes_russian, tobacco -> `dynamics\smokes\joint.ogf`
  - cigar, cigar1, cigar2, cigar3, hand_rolling_tobacco -> `dynamics\smokes\handroll.ogf`
  - joint & marijuana dipertahankan (sudah benar).
- **Catatan (ponytail):** pakai 2 asset smokes untuk semua; kalau mau visual lebih
  pas, ganti per item ke `.ogf` rokok/HUD yang valid di profil.
- File: `mod_system_uni_inspect_smoking.ltx`

### C. Perbaiki crash pada item ransum (mre / ration_ru / ration_ukr)
- **Root cause:** ketiga entry punya baris `anm_idle =`, `anm_bore =`, `anm_idle_aim =`,
  `anm_idle_moving =`, `anm_idle_sprint =` yang **kosong**. Baris itu menimpa motion
  `af_hand_inspect_idle` yang diwarisi dari base -> crash `model has no motion [idle]`.
- **Perbaikan:** baris `anm_*` kosong dihapus; kini diwarisi dari base HUD.
- File: `mod_system_uni_inspect_food.ltx`

### D. Perbaiki tourniquet yang "no asset"
- **Root cause:** `jgut` menunjuk `dynamics\bints\wpn_bint_arm_hud.ogf` yang tidak
  render di HUD inspect.
- **Perbaikan:** `jgut` -> `dynamics\bints\bandage_hud.ogf` (file terkonfirmasi ada).
- File: `mod_system_uni_inspect_medical.ltx`
- **Catatan:** item **cocaine belum diubah** (masih `wpn_cocaine_knife_hud.ogf`),
  karena belum ada `.ogf` HUD valid yang disepakati.

### E. Tambah item "mangkuk mutant" (stroganina / daging mutan matang)
Item makanan baru ini ditambahkan di tiga berkas:
- Hook item: `![stroganina]` (lengkapi `use2_functor` dan `use2_action_functor`) di
  `mod_system_uni_inspect.ltx`.
- Bagian HUD: `[uni_insp_stroganina_hud]` menunjuk bagian animasi
  `[uni_insp_stroganina_anm_hud]` yang memakai
  `item_visual = dynamics\zpf\meat_flesh_cooked.ogf`, di
  `mod_system_uni_inspect_mutant_food.ltx`.
- Kategori: `"stroganina"` ditambahkan ke daftar `mutant_food` di
  `uni_inspect_categories.script`.

### Rangkuman file yang diubah
| File | Perubahan |
| :--- | :--- |
| `README_INSTALL.txt` | sinkronkan ke `README.md` (Beta) |
| `mod_system_uni_inspect_smoking.ltx` | 9 item rokok -> asset smokes |
| `mod_system_uni_inspect_food.ltx` | hapus `anm_*` kosong (fix crash ransum) |
| `mod_system_uni_inspect_medical.ltx` | `jgut` -> `bandage_hud.ogf` |
| `mod_system_uni_inspect.ltx` | tambah hook `![stroganina]` |
| `mod_system_uni_inspect_mutant_food.ltx` | tambah HUD stroganina |
| `uni_inspect_categories.script` | tambah `"stroganina"` ke kategori |

### Perlu konfirmasi in-game (belum bisa diverifikasi di sini)
- Nama section `stroganina` harus cocok item aslinya; kalau beda, ganti `![stroganina]`
  dan `"stroganina"` di script.
- `meat_flesh_cooked.ogf` (model ikon/pickup) kemungkinan tampil "no-asset" di HUD.
- Cocaine masih `wpn_cocaine_knife_hud.ogf` -> konfirmasi / ganti ke `.ogf` yang valid.
- Aset smokes & bandage: cek posisi/pose di Live Editor.

## Test 2 — 2026-12-24 (WIB)

### A. Fitur: pakai item yang sedang di-inspect lewat keybind MCM
- Saat inspect item (makanan/minuman/rokok/medis), tekan keybind yang bisa diubah di
  MCM -> item langsung terpakai (konsumsi) memakai animasi FDDA Redone.
- `uni_inspect.script`: simpan objek item asli (`cur_item_object`); hook di
  `on_key_press` (keybind MCM default `F`) -> `use_inspected_item()` memanggil global
  FDDA `perform_item_use(obj)` (animasi makan/minum + konsumsi), lalu `release_item()`
  menutup inspect. Tanpa fallback vanilla (mod mensyaratkan FDDA).
- `uni_inspect_mcm.script`: default `use/keybind` + grup MCM `use` (keybind + help).
- `st_uni_inspect.xml`: string `ui_mcm_menu_use`, `ui_mcm_use_keybind`, `ui_mcm_use_help`.
- **Catatan:** andalkan global FDDA `perform_item_use` (hook FDDA sendiri, tanpa
  fallback vanilla). Upgrade bila perlu gating FDDA (helmet/strict) = route via
  `itms_manager.actor_on_item_before_use`.

| File | Perubahan |
| :--- | :--- |
| `uni_inspect.script` | `use_inspected_item()` + deteksi keybind + `cur_item_object` |
| `uni_inspect_mcm.script` | default + grup MCM `use` |
| `st_uni_inspect.xml` | 3 string MCM baru |

## Test 3 — 2026-12-24 (WIB)

### A. Perbaiki crash: model HUD stimpack tidak ada
- **Root cause:** `GAME-LOG.log` (crash `2026-12-24_15-03-30`) -> FATAL
  `could not create model dynamics\meds\stimulator_1_hud.ogf, section
  uni_insp_stimpack_anm_hud` saat `level fake_start` / actor init.
  Folder `dynamics\meds` tidak ada di profil AMBASING.
- **Perbaikan:** `item_visual` pada `uni_insp_stimpack_anm_hud` ->
  `dynamics\weapons\wpn_eat\injectors\wpn_injector_big_stimpack_army_hud.ogf`
  (model valid, sama dengan `stimpack_army`).
- **Catatan:** plain stimpack kini tampil big-injector (agak besar); aman, tak crash.

| File | Perubahan |
| :--- | :--- |
| `mod_system_uni_inspect_medical.ltx` | `uni_insp_stimpack_anm_hud` -> `wpn_injector_big_stimpack_army_hud.ogf` |
| `mod_system_uni_inspect_live.ltx` | `uni_insp_stimpack_anm_hud` -> `wpn_injector_big_stimpack_army_hud.ogf` |

### Perlu konfirmasi in-game
- Reload profil AMBASING -> tak ada crash saat load (actor init HUD stimpack).
- Inspect stimpack / makanan mutant -> tekan F -> animasi makan & item berkurang.