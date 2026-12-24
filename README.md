# Universal Item Inspect — S.T.A.L.K.E.R. Anomaly / G.A.M.M.A.

**Status:** Beta / WIP · **Type:** in-game item inspection mod · **Focus:** food, drinks, medicine, and mutant meat

> A personal modding project. It is still being tested in game, and some item assets or poses need more work.

**Quick links:** [Open a GitHub Issue](https://github.com/ramaasaurus/-BETA-Universal_Item_Inspect-Stalker-GAMMA/issues/new) · [Click here to download the source ZIP](https://github.com/ramaasaurus/-BETA-Universal_Item_Inspect-Stalker-GAMMA/releases/download/v0.3/Universal_Item_Inspect_v0.3.zip)

---

> **AI Disclaimer (EN):** All notes, drafts, configs, and code changes in this repository are 100% AI-generated / AI-assisted because the author does not know how to code. If you would like to help, fix things, or contribute via an Issue or Pull Request, feel free to do so.
>
> **AI Disclaimer (UK):** Усі нотатки, чернетки, конфіги та зміни коду в цьому репозиторії повністю створено за допомогою ШІ, оскільки автор не вміє програмувати. Якщо хочете допомогти, виправити щось або зробити внесок через Issue чи Pull Request — ласкаво просимо.
>
> **AI Disclaimer (ID):** Catatan, draf, konfigurasi, dan perubahan kode di repositori ini sepenuhnya dibuat dengan bantuan AI karena pembuatnya tidak bisa ngoding. Jika ada yang ingin membantu, mengoreksi, atau berkontribusi lewat *Issue* atau *Pull Request*, silakan saja.

---

## English

Universal Item Inspect adds an **Inspect** action so the player can view an item in hand. Inspect HUDs are configured per item; hand position, item position, and item rotation can be adjusted in the Live Editor.

### Current features

- Per-item Inspect HUDs for food, drinks, smoking items, medicine/drugs, and cooked mutant meat, organized in category configs.
- MCM controls for the inspect aura, use/details keybinds, and an optional Live Editor. The Live Editor is Off by default; saved poses in `mod_system_uni_inspect_live.ltx` remain active and can ship with the mod.
- Live Editor sliders for hand position, item position, and rotation, plus a per-item review checklist.
- Native item Details window in a compact right-side portrait layout. The inspect hint shows both Use and Details keybinds.
- FDDA plate HUD models for cooked mutant meat and distinct FDDA MRE HUD models for standard, Russian, and Ukrainian rations.
- Inspect is disabled on raw mutant parts until suitable HUD assets are available. Some newly mapped HUD assets and poses still need in-game verification.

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

If you find an animation bug or have suggestions for `.ltx` configs, `.ogf`/`.omf` references, or scripts, please [open a GitHub Issue](https://github.com/ramaasaurus/-BETA-Universal_Item_Inspect-Stalker-GAMMA/issues/new) with the item name, a short description, and relevant `xray_*.log` lines if the game crashes. **Please don't expect too much, though; I can't code.**

### Next steps

1. [x] Add an honest contribution note: “Please don't expect too much, though; I can't code.”
2. [x] Make the **Issue** text a blue clickable Markdown link that opens the new Issue page.
3. [x] Add a “Click here” download link to the source ZIP on branch `main`.
4. [ ] Verify the Details panel, ration HUD assets, and Live Editor toggle in game.
5. [ ] Find suitable inspect idle animation references in Arrival Anomaly and check rig/motion compatibility.
6. [ ] Add a per-item asset scale control to Live Editor and save/load its values.
7. [ ] Find valid HUD assets for raw mutant parts before restoring Inspect to those items.
8. [ ] Add missing food, drink, and medicine items; verify poses and assets with the checklist.
9. [ ] Add further item categories and polish GitHub metadata when the item coverage is ready.

---

## Українська

Universal Item Inspect додає дію **Inspect**, щоб гравець міг розглядати предмет у руці. HUD огляду налаштовується для кожного предмета; положення рук, положення предмета та його обертання можна змінювати у Live Editor.

### Поточні функції

- Персональні HUD Inspect для їжі, напоїв, предметів для куріння, ліків і готового м'яса мутантів; конфіги розділені за категоріями.
- Налаштування аури, клавіш Use/Details і необов'язкового Live Editor у MCM. Live Editor вимкнений за замовчуванням; записані пози з `mod_system_uni_inspect_live.ltx` залишаються активними.
- Повзунки положення рук, предмета й обертання та чеклист для кожного предмета.
- Вбудоване вікно Details у компактному макеті праворуч. Підказка Inspect показує клавіші Use і Details.
- Для готового м'яса використовуються plate HUD-моделі FDDA, а для стандартного, російського й українського раціону — окремі MRE HUD-моделі FDDA.
- Inspect вимкнений для сирих частин мутантів, доки не буде знайдено відповідні HUD-моделі. Частину моделей і поз ще потрібно перевірити у грі.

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

Якщо ви знайшли помилку анімації або маєте пропозиції щодо `.ltx`, посилань на `.огf`/`.omf` чи скриптів, [створіть Issue на GitHub](https://github.com/ramaasaurus/-BETA-Universal_Item_Inspect-Stalker-GAMMA/issues/new) і вкажіть предмет, короткий опис та рядки з `xray_*.log`, якщо гра вилітає. **Але не очікуйте забагато — я не вмію програмувати.**

### Наступні кроки

1. [x] Додати чесне застереження для тих, хто хоче допомогти: «Але не очікуйте забагато — я не вмію програмувати».
2. [x] Зробити слово **Issue** синім клікабельним Markdown-посиланням на сторінку створення нового Issue.
3. [x] Додати посилання «Click here» на ZIP із вихідним кодом гілки `main`.
4. [ ] Перевірити у грі вікно Details, моделі раціонів і перемикач Live Editor.
5. [ ] Знайти придатні анімації inspect idle у Arrival Anomaly та перевірити сумісність rig/motion.
6. [ ] Додати в Live Editor масштаб asset окремо для кожного предмета та збереження значень.
7. [ ] Знайти сумісні HUD-моделі для сирих частин мутантів перед поверненням Inspect.
8. [ ] Додати відсутні їжу, напої та ліки; перевірити моделі й пози через checklist.
9. [ ] Додати інші категорії та впорядкувати метадані GitHub після розширення списку предметів.

---
