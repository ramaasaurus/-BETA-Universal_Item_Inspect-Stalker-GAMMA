# Universal Item Inspect — S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

<<<<<<< HEAD
**Status:** Beta / WIP · **Type:** in-game item inspection mod · **Focus:** food, drinks, medicine, and mutant meat

> A personal modding project. It is still being tested in game, and some item assets or poses need more work.

**Quick links:** [Open a GitHub Issue](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new) · [Click here to download the source ZIP](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/archive/refs/heads/main.zip)

---

## Bahasa Indonesia

Universal Item Inspect menambahkan aksi **Inspect** untuk melihat item di tangan pemain. Item dan pose inspect diatur lewat konfigurasi HUD; posisi tangan, posisi item, dan rotasi bisa disesuaikan lewat Live Editor.

### Progres signifikan

1. **Prototipe awal:** aksi Inspect dibuat memakai hook DLTX (`use2_functor` dan `use2_action_functor`) untuk makanan, minuman, dan rokok. HUD inspect memakai pola dummy item dari binocular.
2. **Perbaikan model dan animasi:** referensi animasi tangan diambil dari Artifacts Inspection Redone. Model dunia yang tidak punya motion HUD dapat menyebabkan crash `model has no motion [idle]`, jadi asset HUD yang sesuai lebih aman dipakai.
3. **Cakupan item diperluas:** sistem sekarang mencakup makanan, minuman, rokok, daging mutant, item medis, dan obat.
4. **Pengaturan aura MCM:** ditambahkan lightning aura dengan kontrol enable, warna RGB, dan brightness/opacity.
5. **Live Editor:** ditambahkan keybind MCM untuk membuka editor saat sedang inspect, slider per item untuk posisi tangan, posisi item, dan rotasi, serta penyimpanan override ke file live.
6. **Checklist per item:** jendela editor dibagi menjadi tab **Live Editor** dan **Checklist**. Checkbox mencatat apakah asset/item serta pose sudah benar; status terakhir disimpan per item.
7. **Config kategori:** pemetaan HUD dan asset dipisah menjadi file Drinks, Smoking, Food, Mutant Food, Medical, dan Drugs agar lebih mudah dicari dan dirawat.
8. **Perbaikan medis terbaru:** Chlortetracycline tidak lagi mewarisi army medkit; analgetic punya section tablet sendiri; bandage, joint, marijuana, morphine, dan stimpack mendapat mapping asset yang diperbarui. Beberapa hasil masih perlu dikonfirmasi dalam game.

### File utama

- `gamedata/configs/mod_system_uni_inspect.ltx` — hook Inspect dan base HUD.
- `gamedata/configs/mod_system_uni_inspect_drinks.ltx`
- `gamedata/configs/mod_system_uni_inspect_smoking.ltx`
- `gamedata/configs/mod_system_uni_inspect_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_mutant_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_medical.ltx`
- `gamedata/configs/mod_system_uni_inspect_drugs.ltx` — pemetaan section item ke HUD dan `item_visual` per kategori.
- `gamedata/configs/mod_system_uni_inspect_live.ltx` — override pose dan status checklist dari Live Editor.
- `gamedata/scripts/uni_inspect.script`, `uni_inspect_mcm.script`, `uni_inspect_tuner.script`, `uni_inspect_categories.script` — logic inspect, MCM, editor, dan kategori.

> `mod_system_uni_inspect.ltx` jangan dihapus: file kategori memerlukan base HUD dan hook item dari file tersebut.

### Item yang masih perlu dicek

Laporan terbaru pengguna menyebut beberapa masalah asset: Chlortetracycline tampil seperti army medkit; bandage, cocaine, dan tourniquet tidak terlihat; joint dan marijuana tampil seperti roti; morphine memakai syringe yang salah; metamizole/analgetic perlu model seperti tablet; stimpack dasar tampil seperti suntikan. Mapping beberapa di antaranya sudah diubah, tetapi belum semuanya diuji ulang dalam game.

Checklist yang tersimpan adalah status terakhir, bukan riwayat bertanggal. `cocaine` dan `jgut` (tourniquet) saat ini menunjuk ke asset HUD yang ditemukan di mod aktif, tetapi pengguna masih perlu memastikan tampil di game. Keterangan untuk item nomor 10 pada laporan sebelumnya belum ada; screenshot-nya tampak menunjukkan medkit.

### Instalasi dan catatan

- Jalankan di Anomaly/G.A.M.M.A. dengan modded exes dan DLTX aktif.
- Letakkan mod di bawah mod inspect/animasi yang menjadi sumber referensi assetnya, termasuk Artifacts Inspection Redone dan FDDA.
- G.A.M.M.A. memakai cache DLTX; perubahan `.ltx` mungkin perlu cache dimuat ulang sebelum hasilnya terlihat.
- Asset HUD harus cocok dengan motion yang dipakai. Menggunakan model dunia biasa sebagai HUD bisa membuat item tidak tampil atau menyebabkan crash.

### Kontribusi dan laporan bug

Kalau kamu menemukan bug animasi atau punya saran perbaikan (konfigurasi `.ltx`, referensi `.ogf`/`.omf`, atau skrip), silakan [buka Issue di GitHub](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new) dengan menyertakan nama item, deskripsi masalah, atau potongan log `xray_*.log` jika terjadi crash. **Tapi jangan berharap banyak, aku gabisa ngoding soalnya.**

### To-do berikutnya

1. [x] Tambahkan catatan jujur di kontribusi: “tapi jangan berharap banyak, aku gabisa ngoding soalnya”.
2. [x] Buat teks **Issue** berwarna biru dan langsung membuka halaman pembuatan Issue dengan link Markdown: `[buka Issue](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new)`.
3. [x] Tambahkan link unduhan bergaya “Click here” ke ZIP source branch `main`.
4. [ ] Tambahkan item makanan, minuman, dan obat yang belum masuk daftar sekarang.
5. [ ] Buat daftar kategori baru untuk item lain di luar fokus saat ini.
6. [ ] Rapikan posisi item di tangan lewat Live Editor dan tandai hasilnya di checklist.
7. [ ] Pertimbangkan pemisahan logic/config lebih lanjut per kategori: makanan, minuman, medis, daging mutant, dan makanan dari daging mutant.
8. [ ] Buat daftar item per section yang masih berantakan, memakai asset yang salah, atau belum menampilkan item saat inspect.
9. [ ] Rapikan metadata GitHub: deskripsi singkat repository, topics, serta info status/download yang sesuai.

=======
**S.T.A.L.K.E.R. Anomaly / G.A.M.M.A. — Modding Notes & Progress (WIP)**
>
> **AI Disclaimer (EN):** All notes, drafts, configs, and code changes in this repository are 100% AI-generated / AI-assisted (including Google Antigravity) because the author does not know how to code. If you would like to help, fix things, or contribute via an Issue or Pull Request, feel free to do so.
>
> **AI Disclaimer (UK):** Усі нотатки, чернетки, конфіги та зміни коду в цьому репозиторії повністю створено за допомогою ШІ (зокрема Google Antigravity), оскільки автор не вміє програмувати. Якщо хочете допомогти, виправити щось або зробити внесок через Issue чи Pull Request — ласкаво просимо.
>
>**AI Disclaimer (ID):** Catatan, draf, konfigurasi, dan perubahan kode di repositori ini sepenuhnya dibuat dengan bantuan AI (termasuk Google Antigravity) karena pembuatnya tidak bisa ngoding. Jika ada yang ingin membantu, mengoreksi, atau berkontribusi lewat *Issue* atau *Pull Request*, silakan saja.
>>>>>>> dd3e60bc8dc9597753315fdfddf2be0938eb969d
---

## English

Universal Item Inspect adds an **Inspect** action so the player can view an item in hand. Inspect HUDs are configured per item; hand position, item position, and item rotation can be adjusted in the Live Editor.

### Major progress

1. **Initial prototype:** added the Inspect action with DLTX hooks (`use2_functor` and `use2_action_functor`) for food, drinks, and smoking items. The HUD uses a dummy item based on the binocular pattern.
2. **Model and animation fixes:** borrowed hand animation references from Artifacts Inspection Redone. World models without HUD motions can crash with `model has no motion [idle]`, so a compatible HUD asset is needed.
3. **Expanded item coverage:** the system now includes food, drinks, smoking items, mutant meat, medical supplies, and drugs.
4. **MCM aura controls:** added a lightning aura with enable, RGB color, and brightness/opacity settings.
5. **Live Editor:** added an MCM keybind that opens the editor while inspecting, per-item sliders for hand position, item position, and rotation, and saving of overrides to a live config file.
6. **Per-item checklist:** the editor window has **Live Editor** and **Checklist** tabs. Checkboxes record whether an item/asset and its pose look correct; the latest state is saved per item.
7. **Category configs:** HUD and asset mappings were split into Drinks, Smoking, Food, Mutant Food, Medical, and Drugs files for easier maintenance.
8. **Recent medical fixes:** Chlortetracycline no longer inherits the army medkit; analgetic has its own tablet section; bandage, joint, marijuana, morphine, and the basic stimpack have updated asset mappings. Some results still need in-game confirmation.

### Main files

- `gamedata/configs/mod_system_uni_inspect.ltx` — Inspect hooks and shared HUD base.
- `gamedata/configs/mod_system_uni_inspect_drinks.ltx`
- `gamedata/configs/mod_system_uni_inspect_smoking.ltx`
- `gamedata/configs/mod_system_uni_inspect_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_mutant_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_medical.ltx`
- `gamedata/configs/mod_system_uni_inspect_drugs.ltx` — per-category item-to-HUD and `item_visual` mappings.
- `gamedata/configs/mod_system_uni_inspect_live.ltx` — Live Editor pose overrides and checklist state.
- `gamedata/scripts/uni_inspect.script`, `uni_inspect_mcm.script`, `uni_inspect_tuner.script`, and `uni_inspect_categories.script` — inspect logic, MCM, editor, and categories.

> Do not delete `mod_system_uni_inspect.ltx`: the category files rely on its base HUD and item hooks.

### Items that still need review

The latest user report mentions these asset problems: Chlortetracycline appears as an army medkit; bandage, cocaine, and tourniquet are invisible; joint and marijuana appear as bread; morphine uses the wrong syringe; metamizole/analgetic needs a tablet-like model; and the basic stimpack looks like an injection. Some mappings have been changed, but not all have been retested in game.

The checklist stores the latest state, not a dated history. `cocaine` and `jgut` (tourniquet) currently point to HUD assets found in enabled mods, but still need in-game confirmation. The previous report had no description for item 10; its screenshot appears to show a medkit.

### Installation and notes

- Use with Anomaly/G.A.M.M.A., modded executables, and DLTX enabled.
- Place the mod below the inspect/animation mods that provide its reference assets, including Artifacts Inspection Redone and FDDA.
- G.A.M.M.A. uses a DLTX cache; config changes may need the cache to reload before they take effect.
- HUD assets must support the motions used by the inspect HUD. A regular world model may be invisible or crash the game when used as a HUD model.

### Contributing and bug reports

If you find an animation bug or have suggestions for `.ltx` configs, `.ogf`/`.omf` references, or scripts, please [open a GitHub Issue](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new) with the item name, a short description, and relevant `xray_*.log` lines if the game crashes. **Please don't expect too much, though; I can't code.**

### Next steps

1. [x] Add an honest contribution note: “Please don't expect too much, though; I can't code.”
2. [x] Make the **Issue** text a blue clickable Markdown link that opens the new Issue page.
3. [x] Add a “Click here” download link to the source ZIP on branch `main`.
4. [ ] Add food, drink, and medicine items missing from the current list.
5. [ ] Add new categories for item types beyond the current focus.
6. [ ] Adjust item-in-hand positions in the Live Editor and mark confirmed results in the checklist.
7. [ ] Consider splitting more logic/config by category: food, drinks, medical, mutant meat, and food made from mutant meat.
8. [ ] List items in each section whose inspect appearance is messy, uses the wrong asset, or shows no asset.
9. [ ] Polish GitHub metadata: repository description, topics, and accurate status/download information.

---

## Українська

Universal Item Inspect додає дію **Inspect**, щоб гравець міг розглядати предмет у руці. HUD огляду налаштовується для кожного предмета; положення рук, положення предмета та його обертання можна змінювати у Live Editor.

### Основні етапи

1. **Початковий прототип:** додано дію Inspect через DLTX-хуки (`use2_functor` і `use2_action_functor`) для їжі, напоїв і предметів для куріння. HUD побудовано на схемі фіктивного предмета з бінокля.
2. **Виправлення моделей та анімацій:** використано посилання на анімації рук з Artifacts Inspection Redone. Звичайні моделі світу без HUD-анімацій можуть спричинити виліт `model has no motion [idle]`, тому потрібна сумісна HUD-модель.
3. **Розширення списку предметів:** система тепер охоплює їжу, напої, предмети для куріння, м'ясо мутантів, медичні засоби та ліки.
4. **Налаштування аури в MCM:** додано блискавичну ауру з параметрами увімкнення, кольору RGB і яскравості/прозорості.
5. **Live Editor:** додано клавішу в MCM для відкриття редактора під час огляду, повзунки окремо для положення рук, положення предмета й обертання, а також збереження змін у live-конфіг.
6. **Чеклист для кожного предмета:** вікно має вкладки **Live Editor** і **Checklist**. Прапорці позначають, чи правильні предмет/модель і поза; останній стан зберігається для кожного предмета.
7. **Конфіги за категоріями:** зіставлення HUD і моделей розділено на Drinks, Smoking, Food, Mutant Food, Medical та Drugs, щоб їх було легше підтримувати.
8. **Останні виправлення медичних предметів:** Chlortetracycline більше не успадковує HUD армійської аптечки; для analgetic створено окрему секцію з таблеткою; оновлено зіставлення моделей для бандажа, joint, marijuana, morphine та звичайного stimpack. Частину змін ще треба перевірити у грі.

### Основні файли

- `gamedata/configs/mod_system_uni_inspect.ltx` — хуки Inspect і спільна базова HUD-секція.
- `gamedata/configs/mod_system_uni_inspect_drinks.ltx`
- `gamedata/configs/mod_system_uni_inspect_smoking.ltx`
- `gamedata/configs/mod_system_uni_inspect_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_mutant_food.ltx`
- `gamedata/configs/mod_system_uni_inspect_medical.ltx`
- `gamedata/configs/mod_system_uni_inspect_drugs.ltx` — зіставлення предметів з HUD і `item_visual` у кожній категорії.
- `gamedata/configs/mod_system_uni_inspect_live.ltx` — позиції з Live Editor і стан чеклисту.
- `gamedata/scripts/uni_inspect.script`, `uni_inspect_mcm.script`, `uni_inspect_tuner.script` та `uni_inspect_categories.script` — логіка огляду, MCM, редактор і категорії.

<<<<<<< HEAD
> Не видаляйте `mod_system_uni_inspect.ltx`: категорії використовують базовий HUD і хуки предметів із цього файлу.

### Предмети, які ще треба перевірити

В останньому звіті користувач вказав такі проблеми з моделями: Chlortetracycline показує армійську аптечку; бандаж, cocaine і турнікет не видно; joint і marijuana показують хліб; для morphine показується не та модель шприца; metamizole/analgetic має виглядати як таблетка; звичайний stimpack виглядає як ін'єкція. Частину зіставлень змінено, але ще не все перевірено в грі.

Чеклист зберігає лише останній стан, без історії та дат. `cocaine` і `jgut` (турнікет) зараз посилаються на HUD-моделі, знайдені в увімкнених модах, але це ще треба підтвердити у грі. У попередньому звіті не було пояснення для предмета №10; на зображенні, схоже, медична аптечка.

### Встановлення та примітки

- Потрібні Anomaly/G.A.M.M.A., модифіковані виконувані файли та DLTX.
- Розмістіть мод нижче модів огляду/анімацій, з яких беруться моделі, зокрема Artifacts Inspection Redone і FDDA.
- У G.A.M.M.A. використовується кеш DLTX; іноді конфіг треба перечитати з кешу, щоб зміни набули чинності.
- HUD-модель має підтримувати потрібні анімації. Звичайна модель предмета зі світу може не відображатися або спричинити виліт у HUD.

### Допомога та повідомлення про помилки

Якщо ви знайшли помилку анімації або маєте пропозиції щодо `.ltx`, посилань на `.ogf`/`.omf` чи скриптів, [створіть Issue на GitHub](https://github.com/ramaasaurus/Universal_Item_Inspect_v1/issues/new) і вкажіть предмет, короткий опис та рядки з `xray_*.log`, якщо гра вилітає. **Але не очікуйте забагато — я не вмію програмувати.**

### Наступні кроки

1. [x] Додати чесне застереження для тих, хто хоче допомогти: «Але не очікуйте забагато — я не вмію програмувати».
2. [x] Зробити слово **Issue** синім клікабельним Markdown-посиланням на сторінку створення нового Issue.
3. [x] Додати посилання «Click here» на ZIP із вихідним кодом гілки `main`.
4. [ ] Додати відсутні предмети їжі, напої та ліки до поточного списку.
5. [ ] Створити нові категорії для інших типів предметів.
6. [ ] Налаштувати положення предметів у руці через Live Editor і позначити перевірені результати у чеклисті.
7. [ ] Розглянути подальший поділ логіки/конфігів за категоріями: їжа, напої, медичні предмети, м'ясо мутантів і страви з м'яса мутантів.
8. [ ] Скласти список предметів у кожній секції з поганим виглядом, неправильною моделлю або без моделі під час огляду.
9. [ ] Упорядкувати метадані GitHub: короткий опис репозиторію, topics і точну інформацію про статус/завантаження.
=======
Якщо помітили помилку в анімації або знаєте, як покращити `.ltx`, посилання на `.ogf`/`.omf` чи скрипти — відкривайте **Issue** (бажано вказати назву предмета, опис проблеми або фрагмент `xray_*.log` у разі крашу) або надсилайте **Pull Request**.

## (ID) Bahasa Indonesia

Catatan eksperimen, konfigurasi `.ltx`, dan log selama mengembangkan fitur inspeksi item di S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

- **Status saat ini:** Beta / WIP — **sebagian sudah berfungsi.** Tombol inspeksi sudah muncul dan beberapa item sudah bisa dijalankan.
- **Kendala yang masih ada:** Animasi pada beberapa item masih kacau / belum pas dan sedang dalam tahap perbaikan.
- **File target utama:** `mod_system_uni_inspect.ltx` (beserta penyesuaian HUD & posisi/orientasi per item).
- **Catatan cache:** `dltx_use_cache 1` aktif di G.A.M.M.A. — pastikan perubahan config `.ltx` benar-benar terbaca saat tes ulang di game.
- **Referensi & tools:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, `Blender 5.2 LTS` (`blender-xray v2.47.0`), `VS Code` (`AziatkaVictor.ltx-support`), `Google Antigravity`, `OMF Editor`, `OGF Editor`.

### Log Progres

| Tanggal | Perubahan | Hasil / Log | Langkah Selanjutnya |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Tes awal `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` pada `[uni_insp_bread_anm_hud]` | Crash di `level fake_start` (`attachable_hud_item::load`) | Ganti sementara ke `.ogf` HUD referensi |
| 2026-12-23 | Edit lanjutan konfigurasi mod dengan bantuan Google Antigravity | Tombol inspeksi sudah muncul dan sebagian item bisa dijalankan; animasi beberapa item masih kacau | Rapikan animasi serta penyesuaian posisi/orientasi item yang bermasalah |

### Kontribusi

Kalau kamu menemukan bug animasi atau punya saran perbaikan (konfigurasi `.ltx`, referensi `.ogf`/`.omf`, atau skrip), silakan buka **Issue** dengan menyertakan nama item, deskripsi masalah, atau potongan log `xray_*.log` jika terjadi crash.

---
>>>>>>> dd3e60bc8dc9597753315fdfddf2be0938eb969d
