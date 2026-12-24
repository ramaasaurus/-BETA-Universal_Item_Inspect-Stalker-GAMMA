Universal Item Inspect - Beta / WIP (makanan, minuman, rokok, daging mutan, medis, obat)
==========================================================================================

Status: Beta / WIP — sebagian sudah berfungsi. Tombol inspeksi sudah muncul,
sebagian item sudah bisa dijalankan; animasi/posisi beberapa item masih dalam
tahap perbaikan.

ISI PAKET:
- gamedata/configs/mod_system_uni_inspect.ltx            (hook + base HUD, JANGAN dihapus)
- gamedata/configs/mod_system_uni_inspect_drinks.ltx
- gamedata/configs/mod_system_uni_inspect_smoking.ltx
- gamedata/configs/mod_system_uni_inspect_food.ltx
- gamedata/configs/mod_system_uni_inspect_mutant_food.ltx
- gamedata/configs/mod_system_uni_inspect_medical.ltx
- gamedata/configs/mod_system_uni_inspect_drugs.ltx       (mapping item->HUD & item_visual)
- gamedata/configs/mod_system_uni_inspect_live.ltx        (override pose Live Editor + state checklist)
- gamedata/configs/text/eng/st_uni_inspect.xml
- gamedata/scripts/uni_inspect.script                     (logika inspeksi)
- gamedata/scripts/uni_inspect_mcm.script                 (MCM + aura kilat)
- gamedata/scripts/uni_inspect_tuner.script               (Live Editor)
- gamedata/scripts/uni_inspect_categories.script          (kategori)

File-file kategori (drinks, smoking, food, mutant_food, medical, drugs)
bergantung pada base HUD di mod_system_uni_inspect.ltx, jadi file base itu
wajib ada.

SYARAT:
- S.T.A.L.K.E.R. Anomaly / G.A.M.M.A. dengan modded exes (DLTX aktif)
- Mod referensi aset/animasi inspeksi harus terpasang, khususnya:
  * Artifacts Inspection Redone (mod ini meminjam animasi tangan
    af_hand_inspect_draw/idle/hide)
  * FDDA Enhanced Animations
- Catatan cache: di G.A.M.M.A. dltx_use_cache aktif — kadang config .ltx
  harus dibaca ulang dari cache sebelum perubahan benar-benar terbaca saat tes ulang.

CARA PASANG DI MOD ORGANIZER 2 (MO2):
1. Buka MO2 -> klik ikon "Install a new mod from an archive" (pojok kiri atas).
2. Pilih file Universal_Item_Inspect.zip.
3. Centang mod di panel kiri, taruh posisinya di BAWAH mod referensi aset/
   inspeksi (Artifacts Inspection Redone dan FDDA).
4. Tes dulu di dalam game (siapkan save cadangan!). Klik kanan satu item lalu
   pilih "Inspect". Tekan tombol keyboard apa saja untuk menutup inspect.

FITUR TAMBAHAN:
- Aura (panel MCM): bisa diaktifkan; atur warna RGB serta tingkat cahaya/kekaburan.
- Live Editor: tombol pintas di MCM membuka editor saat memeriksa item. Ada
  slider untuk posisi tangan, posisi item, dan rotasi; hasilnya disimpan ke
  mod_system_uni_inspect_live.ltx.
- Checklist: tab "Live Editor" dan "Checklist". Kotak centang menandai apakah
  aset dan pose item sudah benar; kondisi terakhir disimpan per item.

CATATAN PENTING SAAT UJI COBA PERTAMA:
1. Jika menu "Inspect" tidak muncul atau menimpa menu lain:
   Cek apakah ada mod lain yang memakai use2_functor pada item tersebut.
   Kamu bisa mengganti semua "use2_functor" / "use2_action_functor" di
   mod_system_uni_inspect.ltx menjadi "use3_functor" / "use3_action_functor"
   (atau "use1_functor" / "use1_action_functor").
2. Jika game crash saat klik "Inspect" (terutama dengan error di log seperti
   "Can't find motion" / "motion not found" / "model has no motion [idle]"):
   Itu karena file .ogf item asli adalah model dunia (world model), bukan
   model HUD *_inspect.ogf yang memiliki tulang/animasi HUD seperti artefak.
   Aset HUD harus mendukung motion yang dipakai HUD inspeksi; model dunia
   biasa bisa tak terlihat atau bikin crash. Jika terjadi, kirim bagian
   bawah file log error di Anomaly/appdata/logs/xray_<nama>.log.
3. Jika item muncul tapi posisinya miring/kurang pas di tangan:
   Ubah angka item_position (X, Y, Z) dan item_orientation (yaw, pitch, roll)
   di bagian [uni_insp_<nama_item>_anm_hud] pada mod_system_uni_inspect.ltx,
   atau atur lewat Live Editor (hasilnya disimpan ke mod_system_uni_inspect_live.ltx).

LAPOR BUG / KONTRIBUSI:
Jika menemukan bug animasi atau punya saran (.ltx, referensi .ogf/.omf,
skrip), buka Issue di GitHub:
https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new
sertakan nama item, deskripsi masalah, dan potongan log xray_*.log jika crash.
Catatan: sebagian besar repositori ini dibuat dengan bantuan AI — silakan
membantu, tapi jangan berharap terlalu banyak.
