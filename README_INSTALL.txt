Universal Item Inspect - Prototype v0.1 (Drink, Smoke & Food)
=============================================================

ISI PAKET (42 item aktif; vodka_script dilewati karena item skrip/quest):
- gamedata/configs/mod_system_uni_inspect*.ltx (hook/base, per-category assets, and live editor overrides)
- gamedata/configs/text/eng/st_uni_inspect.xml
- gamedata/scripts/uni_inspect.script

SYARAT:
- S.T.A.L.K.E.R. Anomaly / G.A.M.M.A. dengan modded exes (DLTX aktif)
- Mod Artifacts Inspection Redone / Leer's Artifact Inspect terpasang
  (karena prototipe ini meminjam animasi tangan af_hand_inspect_draw/idle/hide)

CARA PASANG DI MOD ORGANIZER 2 (MO2):
1. Buka MO2 -> klik ikon "Install a new mod from an archive" (pojok kiri atas).
2. Pilih file Universal_Item_Inspect_v0.1.zip.
3. Centang mod di panel kiri, taruh posisinya di BAWAH Leer's Artifact Inspect
   / Artifacts Inspection Redone (dan di bawah mod FDDA).
4. Tes dulu di dalam game (pakai save cadangan!). Klik kanan 1 item makanan,
   minuman, atau rokok -> pilih "Inspect". Tekan tombol keyboard apa saja
   untuk menutup inspect.

CATATAN PENTING SAAT UJI COBA PERTAMA:
1. Jika menu "Inspect" tidak muncul atau menimpa menu lain:
   Cek apakah ada mod lain yang memakai use2_functor pada item tersebut.
   Kamu bisa mengganti semua "use2_functor" / "use2_action_functor" di
   mod_system_uni_inspect.ltx menjadi "use3_functor" / "use3_action_functor"
   (atau "use1_functor" / "use1_action_functor").
2. Jika game crash saat klik "Inspect" (terutama dengan error di log seperti
   "Can't find motion" / "motion not found" / crash render visual):
   Itu karena file .ogf item asli di folder meshes adalah model dunia (world model),
   bukan model khusus *_inspect.ogf yang memiliki tulang/animasi HUD seperti artefak.
   Jika itu terjadi, kirim isi bagian paling bawah file log error di
   Anomaly/appdata/logs/xray_<nama>.log supaya bisa kita cek solusinya.
3. Jika item muncul tapi posisinya miring/kurang pas di tangan:
   Ubah angka item_position (X, Y, Z) dan item_orientation (yaw, pitch, roll)
   di seksi [uni_insp_<nama_item>_anm_hud] pada mod_system_uni_inspect.ltx.
