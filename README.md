# [Beta]-Universal-Item-Inspect-Stalker-Anomaly

**S.T.A.L.K.E.R. Anomaly / G.A.M.M.A. — Modding Notes & Progress (WIP)**

> **AI Disclaimer (ID):** Catatan, draf, konfigurasi, dan perubahan kode di repositori ini sepenuhnya dibuat dengan bantuan AI (termasuk Google Antigravity) karena pembuatnya tidak bisa ngoding. Jika ada yang ingin membantu, mengoreksi, atau berkontribusi lewat *Issue* atau *Pull Request*, silakan saja.
>
> **AI Disclaimer (EN):** All notes, drafts, configs, and code changes in this repository are 100% AI-generated / AI-assisted (including Google Antigravity) because the author does not know how to code. If you would like to help, fix things, or contribute via an Issue or Pull Request, feel free to do so.
>
> **AI Disclaimer (UK):** Усі нотатки, чернетки, конфіги та зміни коду в цьому репозиторії повністю створено за допомогою ШІ (зокрема Google Antigravity), оскільки автор не вміє програмувати. Якщо хочете допомогти, виправити щось або зробити внесок через Issue чи Pull Request — ласкаво просимо.

---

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

## (EN) English

Experiment notes, `.ltx` configs, and progress logs while developing a universal item inspection feature for S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

- **Current status:** Beta / WIP — **partially working.** The inspect button now appears in-game and works on some items.
- **Known issues:** Animations on several items are still messy / misaligned and need further tuning.
- **Main target file:** `mod_system_uni_inspect.ltx` (HUD setup and per-item position/orientation tuning).
- **Cache note:** `dltx_use_cache 1` is active in G.A.M.M.A. — make sure `.ltx` edits are actually picked up when testing in-game.
- **References & tools:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, `Blender 5.2 LTS` (`blender-xray v2.47.0`), `VS Code` (`AziatkaVictor.ltx-support`), `Google Antigravity`, `OMF Editor`, `OGF Editor`.

### Progress Log

| Date | Change | Result / Log | Next Action |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Initial test with `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` in `[uni_insp_bread_anm_hud]` | Crash on `level fake_start` (`attachable_hud_item::load`) | Temporarily swap to a known HUD `.ogf` |
| 2026-12-23 | Further config edits assisted by Google Antigravity | Inspect button appears and works on some items; animations on several items are still messy | Clean up animations and per-item HUD position/orientation |

### Contributing

If you spot an animation bug or know how to improve the `.ltx` configs, `.ogf`/`.omf` references, or scripts, feel free to open an **Issue** (include the item name, short description, or relevant `xray_*.log` lines for crashes) or submit a **Pull Request**.

---

## (UK) Українська

Нотатки з експериментів, конфіги `.ltx` та лог прогресу під час розробки функції огляду предметів для S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

- **Поточний статус:** Бета / WIP — **частково працює.** Кнопка огляду вже з'являється у грі й працює для частини предметів.
- **Відомі проблеми:** Анімації для кількох предметів усе ще відображаються некоректно (криво / зі зсувом) і потребують налаштування.
- **Основний цільовий файл:** `mod_system_uni_inspect.ltx` (налаштування HUD та позиції/орієнтації для кожного предмета).
- **Примітка про кеш:** У G.A.M.M.A. увімкнено `dltx_use_cache 1` — перевіряйте, що зміни у `.ltx` справді застосовуються під час тесту.
- **Посилання та інструменти:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, `Blender 5.2 LTS` (`blender-xray v2.47.0`), `VS Code` (`AziatkaVictor.ltx-support`), `Google Antigravity`, `OMF Editor`, `OGF Editor`.

### Лог прогресу

| Дата | Зміна | Результат / Лог | Наступний крок |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Перший тест `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` у `[uni_insp_bread_anm_hud]` | Краш на `level fake_start` (`attachable_hud_item::load`) | Тимчасово підставити перевірений HUD `.ogf` |
| 2026-12-23 | Подальші правки конфігів за допомогою Google Antigravity | Кнопка огляду з'явилася й працює для частини предметів; анімації деяких предметів ще некоректні | Виправити анімації та вирівняти позицію/орієнтацію HUD по предметах |

### Як допомогти

Якщо помітили помилку в анімації або знаєте, як покращити `.ltx`, посилання на `.ogf`/`.omf` чи скрипти — відкривайте **Issue** (бажано вказати назву предмета, опис проблеми або фрагмент `xray_*.log` у разі крашу) або надсилайте **Pull Request**.
