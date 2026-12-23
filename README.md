# -Beta-Universal-Item-Inspect-Stalker-Anomaly
# G.A.M.M.A. Modding Notes — `uni_insp_bread_anm_hud`

> AI Disclaimer (ID): Catatan, draf, dan percobaan konfigurasi di repositori ini **sepenuhnya dibuat dengan bantuan AI** karena pembuatnya tidak bisa ngoding. Jika ada yang ingin membantu, mengoreksi, atau berkontribusi, silakan saja.
>
> AI Disclaimer (EN):All notes, drafts, and initial configuration attempts in this repository are **100% AI-generated** because the author does not know how to code. If you would like to help, fix things, or contribute, feel free to do so.
>
> AI Disclaimer (UK): Усі нотатки, чернетки та початкові спроби конфігурації в цьому репозиторії **повністю створені за допомогою ШІ**, оскільки автор не вміє програмувати. Якщо хочете допомогти, виправити щось або зробити внесок — ласкаво просимо.

---

(ID) Bahasa Indonesia

Catatan eksperimen, konfigurasi `.ltx`, dan log crash selama ngulik animasi inspeksi roti di S.T.A.L.K.E.R. G.A.M.M.A.

- **Status saat ini:** target section `[uni_insp_bread_anm_hud]` di `mod_system_uni_inspect.ltx`; kendala terakhir `attachable_hud_item::load` gagal membuat model `dynamics\devices\dev_bred\dev_bred.ogf`.
- **Cache:** `dltx_use_cache 1` aktif — pastikan nama file `.ogf` di log berubah setelah edit config.
- **Referensi & tools:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, Blender 5.2 LTS (`blender-xray` v2.47.0), VS Code (`AziatkaVictor.ltx-support`), OMF Editor, OGF Editor.

| Tanggal | Perubahan | Hasil / Log | Next Action |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Tes awal `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` | Crash di `level fake_start` | Ganti sementara ke `.ogf` HUD referensi |

---

(EN) English

Experiment notes, `.ltx` config snippets, and crash logs while tinkering with bread inspection animations in S.T.A.L.K.E.R. G.A.M.M.A.

- **Current status:** target section `[uni_insp_bread_anm_hud]` in `mod_system_uni_inspect.ltx`; last issue was `attachable_hud_item::load` failing to create `dynamics\devices\dev_bred\dev_bred.ogf`.
- **Cache:** `dltx_use_cache 1` is active — verify whether the `.ogf` path in the crash log changes after editing the config.
- **References & tools:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, Blender 5.2 LTS (`blender-xray` v2.47.0), VS Code (`AziatkaVictor.ltx-support`), OMF Editor, OGF Editor.

| Date | Change | Result / Log | Next Action |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Initial test with `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` | Crash on `level fake_start` | Temporarily swap to a known HUD `.ogf` |

---

(UK) Українська

Нотатки з експериментів, фрагменти конфігів `.ltx` та логи крашів під час налаштування анімації огляду хліба в S.T.A.L.K.E.R. G.A.M.M.A.

- **Поточний статус:** цільова секція `[uni_insp_bread_anm_hud]` у `mod_system_uni_inspect.ltx`; остання проблема — `attachable_hud_item::load` не зміг створити модель `dynamics\devices\dev_bred\dev_bred.ogf`.
- **Кеш:** увімкнено `dltx_use_cache 1` — перевірте, чи змінюється шлях до `.ogf` у лозі після редагування конфіга.
- **Посилання та інструменти:** `FDDA Enhanced Animations`, `Artifacts Inspection Redone (1.3)`, Blender 5.2 LTS (`blender-xray` v2.47.0), VS Code (`AziatkaVictor.ltx-support`), OMF Editor, OGF Editor.

| Дата | Зміна | Результат / Лог | Наступний крок |
| :--- | :--- | :--- | :--- |
| 2026-12-23 | Перший тест `item_visual = dynamics\devices\dev_bred\dev_bred.ogf` | Краш на `level fake_start` | Тимчасово підставити перевірений HUD `.ogf` |
