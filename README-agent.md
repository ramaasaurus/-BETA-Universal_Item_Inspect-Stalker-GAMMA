# Universal Item Inspect — Agent Handoff

Update: 2026-12-23

Dokumen ini merangkum state kerja Universal Item Inspect agar agent berikutnya bisa melanjutkan dari kondisi terakhir, tanpa mengulang investigasi atau menghapus perubahan yang sudah dibuat.

## Tujuan Mod

Mod ini menambahkan aksi **Inspect** untuk item makanan, minuman, rokok, daging mutant, medis, dan obat di S.T.A.L.K.E.R. Anomaly/G.A.M.M.A. Item ditampilkan memakai HUD inspect, dan pemain dapat mengatur posisi tangan, posisi item, serta rotasinya lewat Live Editor.

## Aturan Kerja

- Workspace yang boleh diedit: `F:\GAMMA\mods\Universal_Item_Inspect_v1`.
- Referensi di `D:\AAA Universal Item Inspect\` bersifat baca saja. Gunakan untuk memahami pola config; jangan mengubah folder referensi.
- Log game di `F:\ANOMALY\appdata\logs` juga baca saja.
- Pengguna berkomunikasi dalam bahasa Indonesia santai. Beri update singkat sebelum pekerjaan yang memakai tool dan jelaskan perubahan serta verifikasinya di akhir.
- Pengguna sudah meminta eksekusi perubahan mod secara langsung. Jangan minta izin ulang untuk edit lokal yang relevan.
- Jangan menjalankan test atau game kecuali pengguna meminta. Pemeriksaan statis seperti `git diff --check` dan pemeriksaan format XML diperbolehkan.
- Jangan menghapus `mod_system_uni_inspect.ltx`: file itu berisi hook aksi Inspect dan base HUD yang diwarisi file kategori.
- Hindari memakai model world `.ogf` sebagai HUD tanpa memastikan ada motion yang dibutuhkan. Sebelumnya game crash dengan `model has no motion [idle]`; utamakan asset HUD yang memang punya companion animation/motion.
- Jangan mengubah/menyalin asset biner dari mod referensi atau mod lain ke workspace tanpa kebutuhan yang jelas. Catat asal asset dan cek keberadaan file lebih dulu.

## Arsitektur File

- `gamedata/configs/mod_system_uni_inspect.ltx` — hook `use2_functor` dan `use2_action_functor`, serta section `uni_insp_base_item` / `uni_insp_base_hud`.
- `gamedata/configs/mod_system_uni_inspect_drinks.ltx`
- `gamedata/configs/mod_system_uni_inspect_smoking.ltx`
- `gamedata/configs/mod_system_uni_inspect_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_mutant_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_medical.ltx`
- `gamedata/configs/mod_system_uni_inspect_drugs.ltx`

  File kategori memetakan section item `[uni_insp_<item>_hud]` ke section animasi `[uni_insp_<item>_anm_hud]`, lalu menentukan `item_visual`, `item_position`, dan `item_orientation`.
- `gamedata/configs/mod_system_uni_inspect_live.ltx` — override hasil Live Editor dan checklist. Posisi tangan/item/rotasi ditulis ketika Live Editor ditutup; status checkbox ditulis saat checkbox berubah. File ini memiliki DLTX section `![...]`.
- `gamedata/scripts/uni_inspect.script` — aksi inspect, lifecycle, aura, serta penerapan transform.
- `gamedata/scripts/uni_inspect_mcm.script` — opsi MCM, pembacaan/penulisan live override, dan status checklist.
- `gamedata/scripts/uni_inspect_tuner.script` — satu jendela Live Editor dengan tab **Live Editor** dan **Checklist**.
- `gamedata/scripts/uni_inspect_categories.script` — daftar kategori dan item untuk label di editor.
- `gamedata/configs/ui/ui_uni_inspect_tuner.xml` — layout dua tab dan slider/checkbox.
- `gamedata/configs/text/eng/st_uni_inspect.xml` — label UI Inggris.

Semua LTX kategori memakai prefix `mod_system_uni_inspect_`, sama dengan file live override, supaya mengikuti pola auto-load mod_system yang sudah dipakai proyek. Tetap verifikasi di game jika ada perubahan cara file dimuat.

## Kondisi Fitur Terakhir

- Aksi Inspect dan beberapa asset sudah berfungsi.
- MCM memiliki opsi aura/lightning dan keybind Live Editor.
- Live Editor menerima section item aktif dan slider untuk `hands_position`, `item_position`, serta `item_orientation`.
- Ada dua tab: **Live Editor** dan **Checklist**. Checklist berisi checkbox “Item / asset is correct” dan “Item position and orientation are correct”. Tidak ada shortcut F7/F8 karena F7 dipakai pengguna untuk summon item.
- `set_item_review()` menyimpan status per item pada section seperti `[uni_inspect_review_medkit]` di file live. Status ini hanya snapshot terakhir, tidak memiliki waktu/history.
- Pengguna pernah melaporkan mouse/kursor Live Editor sulit digerakkan. Jangan anggap masalah input sudah pasti selesai sebelum pengguna mengonfirmasi.
- Sebelumnya pernah terjadi crash saat menekan Enter/Esc untuk menyimpan; penulisan file sudah diperbaiki untuk mengambil key/value dari `r_line_ex` dan mengurutkan key string. Belum ada validasi game setelah perubahan paling akhir.

## Checklist Terakhir yang Tersimpan

Status di bawah adalah state file live setelah item yang baru dilaporkan bermasalah ditandai ulang sebagai perlu review. `OK` berarti checkbox item/asset dicentang. Item “perlu review/belum tercatat” jangan dianggap benar.

**Medis — OK:** `medkit`, `medkit_army`, `medkit_scientic`, `stimpack_army`, `stimpack_scientic`.

**Medis — perlu review/belum tercatat:** `bandage`, `jgut` (tourniquet), `survival_kit`, `stimpack`.

**Obat — OK:** `rebirth`, `tetanus`, `glucose`, `glucose_s`, `salicidic_acid`, `adrenalin`, `drug_sleepingpills`, `antirad`, `drug_booster`, `drug_coagulant`, `drug_psy_blockade`, `drug_antidot`, `drug_radioprotector`, `drug_anabiotic`, `akvatab`, `antirad_cystamine`, `antibio_sulfad`, `antiemetic`, `yadylin`.

**Obat — perlu review/belum tercatat:** `cocaine`, `morphine`, `caffeine`, `antirad_kalium`, `antibio_chlor`, `analgetic`.

Untuk item non-medis yang dilaporkan rusak, `joint` dan `marijuana` juga ditandai perlu review.

## Perubahan Asset Medis Terakhir

- `antibio_chlor` sebelumnya mewarisi HUD `medkit_army`, sehingga menampilkan army medkit. Sekarang punya section HUD/animasi sendiri dan memakai tablet HUD `wpn_tabletki_antibio_sulfad_hud.ogf` sebagai model tablet terdekat yang tersedia.
- `analgetic` sebelumnya mewarisi section morphine. Sekarang punya section sendiri dan memakai `wpn_tabletki_caffeine_hud.ogf` sebagai model tablet HUD terdekat yang tersedia.
- `bandage` memakai `dynamics\bints\bandage_hud.ogf`.
- `joint` memakai `dynamics\smokes\joint.ogf`; `marijuana` memakai `dynamics\smokes\handroll.ogf`. Sebelumnya `item_visual` dikomentari sehingga keduanya mewarisi model roti dari base.
- `morphine` memakai `dynamics\weapons\wpn_eat\injectors\syringer_guns.ogf` untuk membedakannya dari generic `wpn_syringe_hud`. Asset ampoule HUD khusus belum ditemukan; ini masih perlu dicek pengguna di game.
- `stimpack` dasar memakai `dynamics\meds\stimulator_1_hud.ogf`, menggantikan injector besar yang tampak seperti suntikan.
- `cocaine` tetap memakai `wpn_cocaine_knife_hud.ogf`, dan `jgut` tetap memakai `dynamics\bints\wpn_bint_arm_hud.ogf`. Keduanya sudah cocok dengan config HUD dari mod sumber dan file asset ditemukan di mod yang aktif pada profile `G.A.M.M.A`. Jika tetap tidak terlihat, butuh log/screenshot setelah item di-inspect; jangan menggantinya sembarang dengan world model.
- Laporan pengguna menyebut list medis nomor 10 lalu mengirim screenshot medkit, tetapi tidak ada deskripsi masalah item nomor 10. Tanyakan apakah yang dimaksud medkit dan apa yang perlu dibetulkan.

Log terbaru yang pernah dibaca: `F:\ANOMALY\appdata\logs\xray_admin.log` (2026-12-23 malam). Tidak ditemukan baris error yang cocok dengan asset medis tersebut. Log itu tidak membuktikan bahwa semua item sudah berhasil diuji.

## Pekerjaan Berikutnya

1. Minta pengguna menjelaskan item nomor 10/screenshot medkit.
2. Setelah pengguna menjalankan build ini, minta screenshot atau potongan log tepat setelah inspect `cocaine` dan `jgut` bila masih kosong. Asset path saat ini memang ada di profile aktif.
3. Konfirmasi tampilan aktual untuk perubahan `antibio_chlor`, `bandage`, `analgetic`, `morphine`, `stimpack`, `joint`, dan `marijuana` sebelum menandai checkbox OK.
4. Periksa bahwa posisi/rotasi Live Editor dan checklist benar-benar bisa dipakai dan tersimpan di game. Jangan menganggap diff statis sebagai tes runtime.
5. Jika menambah kategori/item baru, update tiga tempat: hook item di `mod_system_uni_inspect.ltx`, file kategori `mod_system_uni_inspect_<category>.ltx`, dan mapping `uni_inspect_categories.script`. Pertahankan section dasar/shared HUD.

