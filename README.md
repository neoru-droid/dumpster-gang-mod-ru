<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/dumpster-gang/)

# Dumpster Gang - Polie's Heist Board Mod Menu v1.0.1 [EN / RU], Cheat Engine Table (.CT) & Starter Save

In-game kraft clipboard overlay (`winhttp.dll`), standalone UE 5.8 Cheat Engine table (`.CT`, +10), and Free Start Starter Save verified on Steam build `27058657` (`v1.0.0 (7138)`). Toggle the board with `F1`, `F2`, or gamepad `L3 + R3`, switch `EN / RU` and `80% / 100% / 125%` scale on the fly, and press `Alt+0` to restore all modified values. All packages and updates are open to everyone; support on [Boosty](https://boosty.to/cd_tixo) is voluntary.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/dumpster-gang/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/e709e74e-2654-42f8-a34e-31eda3700cc8)

Included packages:
- **Mod Menu (`Dumpster-Gang-ModMenu-v1.0.1.zip`)**: bilingual `EN / RU` overlay with live Catcher Attention dial, 6-hat wardrobe, and Steam Deck 80% auto-scale.
- **Cheat Engine Table (`DumpsterGang_CheatTable_v1.0.1.zip`, `DumpsterGang_RU_EN_v1.0.1.CT`, `DumpsterGang_v1.0.CT`)**: +10 reversible UE 5.8 reflection scripts for Cheat Engine `7.5+`.
- **Starter Save (`Dumpster-Gang-Save-FreeStart-v1.0.zip`)**: Free Start Hideout save with all ability hats, cosmetics, furniture, 50,000 garbage currency, and 50 vouchers (all heist crowns and challenges untouched).

![Polie's Heist Board v1.0 - Catcher & Live Attention Dial](docs/screenshots/tab0_catcher_en.png)

## Features

- **Catcher & Alarm**: live spring-damped Attention dial gauge with Catcher John Polaroid status card, freeze Attention at 0%, instant reset to 0%, Catcher and guard dog stealth, no grab and no knockout, disable yard traps and sensors, clear Catcher from the yard, escape cage, and complete the mission To-Do list.
- **Raccoon & Solo Comfort**: infinite stamina, solo heavy carry strength up to x3.5, run and climb speed boost, high jump, raccoon fly mode, world speed multiplier, no-HUD photo mode, and instant return to Hideout burrow.
- **Hats & Missions**: 6-hat live 3D wardrobe swap, temporary 1-click unlock for all missions on Polie's board, free Hideout shop, and protected 2-click permanent unlocks with automatic timestamped save backup.
- **Presets & Safety**: 1-click Silent Heist and Solo Chaos presets, 1-click save backup, `Alt+0` full rollback, and automatic 80% scaling on `1280x800` (Steam Deck).
- **Cheat Engine Table (+10)**: Freeze Catcher Attention (0%), Stealth Mode (Catcher & Dogs Ignore), No Grab & No Knockout, Infinite Raccoon Stamina, Solo Heavy Carry x2.5, Move & Climb Speed x1.6, High Jump x1.6, Raccoon Fly Mode, Free Hideout Shop, and Game Speed x1.5.
- **Free Start Starter Save**: intro tutorial finished, all ability hats, skins, emotes, and Hideout furniture unlocked, 50,000 trash currency and 50 vouchers ready, mission challenges and crowns left clean.

## Screenshots

| Catcher & Live Attention Dial | Raccoon & Solo Heavy Carry |
| :---: | :---: |
| ![Catcher & Live Attention Dial](docs/screenshots/tab0_catcher_en.png) | ![Raccoon & Solo Heavy Carry](docs/screenshots/tab1_raccoon_en.png) |

| 6-Hat Wardrobe & Missions | About, Diagnostics & Steam Deck 80% |
| :---: | :---: |
| ![6-Hat Wardrobe & Missions](docs/screenshots/tab2_hats_en.png) | ![Steam Deck 1280x800 80% scale](docs/screenshots/deck80_en.png) |

| Cheat Engine Table (+10) | Free Start Starter Save |
| :---: | :---: |
| ![Cheat Engine Table live in Hideout](docs/screenshots/ce_live.png) | ![Free Start Save in Hideout Shop](docs/screenshots/starter_save.png) |

## Install

### Mod Menu (Windows)
1. Close Dumpster Gang.
2. Download `Dumpster-Gang-ModMenu-v1.0.1.zip` from [GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest).
3. Extract the `RaccoonGame` folder into the game root directory so `RaccoonGame/Binaries/Win64/winhttp.dll` sits next to `RaccoonGame-Win64-Shipping.exe`.
4. Launch the game and press `F1`, `F2`, or `L3 + R3`. To remove, delete `winhttp.dll` and `dumpster_gang_mod.ini`.

### Mod Menu (Steam Deck / Linux)
1. Extract the archive and run `sh install-steamdeck.sh`.
2. Add to Steam Launch Options:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Cheat Engine Table (.CT)
Open `DumpsterGang_v1.0.CT` (English) or `DumpsterGang_RU_EN_v1.0.1.CT` (bilingual) in Cheat Engine `7.5+`, attach to `RaccoonGame-Win64-Shipping.exe` after loading into the Hideout or a mission, and toggle the options you want.

### Free Start Starter Save
1. Close Dumpster Gang and temporarily disable Steam Cloud for the game.
2. Press `Win+R` and open `%LOCALAPPDATA%\RaccoonGame\Saved\SaveGames\<your SteamID64>\`.
3. Back up your existing `.sav` files, then copy all `.sav` files from `saves\` inside `Dumpster-Gang-Save-FreeStart-v1.0.zip` into that folder.
4. Launch the game; once the Hideout loads, you can re-enable Steam Cloud.

## VirusTotal & SHA-256

| File | Result | SHA-256 | Report |
| :--- | :---: | :--- | :--- |
| `Dumpster-Gang-ModMenu-v1.0.1.zip` | 0 / 67 | `311c570cdde02fa0f3059b2ffb51585066f9c3136e21f2012c74e8db796ba8a2` | [Open](https://www.virustotal.com/gui/file/311c570cdde02fa0f3059b2ffb51585066f9c3136e21f2012c74e8db796ba8a2) |
| `winhttp.dll` (inside ZIP) | 0 / 69 | `e48d85959e20f5cb8644f1feef1aaa6a7e2d417e02cc8a595f75ae177354f9c6` | [Open](https://www.virustotal.com/gui/file/e48d85959e20f5cb8644f1feef1aaa6a7e2d417e02cc8a595f75ae177354f9c6) |
| `DumpsterGang_CheatTable_v1.0.1.zip` | 0 / 57 | `7a994c6801178b85da97783aee2247033b2feed258c6ae3a495b075a389777fa` | [Open](https://www.virustotal.com/gui/file/7a994c6801178b85da97783aee2247033b2feed258c6ae3a495b075a389777fa) |
| `DumpsterGang_RU_EN_v1.0.1.CT` | 0 / 61 | `a8e426375c03e0438d9de4d8bdd9e92b7d1ff05a2eeafc186f52d826c9fd256b` | [Open](https://www.virustotal.com/gui/file/a8e426375c03e0438d9de4d8bdd9e92b7d1ff05a2eeafc186f52d826c9fd256b) |
| `DumpsterGang_v1.0.CT` | 0 / 60 | `bcccfdcb640ddd7a571b3fe28f2e869c2e5f142d4e8471f9f7f376d6333aa3de` | [Open](https://www.virustotal.com/gui/file/bcccfdcb640ddd7a571b3fe28f2e869c2e5f142d4e8471f9f7f376d6333aa3de) |
| `Dumpster-Gang-Save-FreeStart-v1.0.zip` | 0 / 64 | `619eb928387cdc7a0fba3eef687a20a17e83357e361c7ce186bca70b78024787` | [Open](https://www.virustotal.com/gui/file/619eb928387cdc7a0fba3eef687a20a17e83357e361c7ce186bca70b78024787) |

## Links

- [GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest)
- [Game page with demo video and screenshots](https://neoru-droid.github.io/en/games/dumpster-gang/)
- [Boosty (voluntary support)](https://boosty.to/cd_tixo)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# Dumpster Gang - Мод-меню «Планшет-досье Поли» v1.0.1 [EN / RU], таблица .CT и стартовое сохранение

Сделал для Dumpster Gang внутриигровой планшет-досье Поли (`winhttp.dll`), отдельную таблицу Cheat Engine (`.CT`, +10) и стартовое сохранение «Свободный старт» под билд Steam `27058657` (`v1.0.0 (7138)`). Меню открывается по `F1`, `F2` или `L3 + R3` на геймпаде, язык (`RU / EN`) и масштаб (`80% / 100% / 125%`) переключаются прямо в шапке, а `Alt+0` сбрасывает все активные режимы. Все файлы открыты сразу для всех, поддержка на [Boosty](https://boosty.to/cd_tixo) добровольная.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/dumpster-gang/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/e709e74e-2654-42f8-a34e-31eda3700cc8) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![Планшет-досье Поли v1.0 - Контроль Ловца и шкала тревоги](docs/screenshots/tab0_catcher_ru.png)

## Что умеет комплект

- **Ловец и тревога:** живой стрелочный циферблат тревоги с карточкой Ловца Джона, заморозка тревоги на 0%, мгновенный сброс, невидимость для Ловца и собак, защита от захвата и нокаутов, отключение капканов и сенсоров, убрать Ловца с участка, побег из клетки и закрытие Списка дел целиком.
- **Енот и соло-комфорт:** бесконечная выносливость, переноска тяжестей в одиночку до x3.5, ускорение бега и лазанья, высокий прыжок, полёт енота, темп мира, режим без HUD и возврат в Убежище.
- **Шляпы и миссии:** гардероб из 6 шляп с мгновенной сменой модели на еноте, временный доступ ко всем миссиям на доске Поли в 1 клик, бесплатный магазин Убежища и защищённые 2-кликовые разблокировки с автоматическим бэкапом сейва.
- **Пресеты и откат:** пресеты «Тихий налёт» и «Соло-хаос» в 1 клик, ручной бэкап сейва, полный сброс по `Alt+0` и авто-масштаб 80% на экране `1280x800` (Steam Deck).
- **Таблица Cheat Engine (+10):** заморозка тревоги Ловца (0%), невидимость для Ловца и собак, защита от захвата и нокаута, бесконечная выносливость, переноска тяжестей x2.5, ускорение бега и лазанья x1.6, высокий прыжок x1.6, полёт енота, бесплатный магазин Убежища и ускорение темпа мира x1.5.
- **Стартовое сохранение «Свободный старт»:** вступительное обучение пройдено, открыты все шляпы со способностями, скины, эмоции и вся мебель Убежища, на счету 50 000 мусора и 50 ваучеров, а короны и испытания миссий оставлены чистыми.

## Скриншоты

| Ловец и живая шкала тревоги | Енот, выносливость и соло-переноска |
| :---: | :---: |
| ![Ловец и шкала тревоги](docs/screenshots/tab0_catcher_ru.png) | ![Енот и соло-переноска](docs/screenshots/tab1_raccoon_ru.png) |

| Гардероб из 6 шляп и миссии | Steam Deck 1280x800 (масштаб 80%) |
| :---: | :---: |
| ![Гардероб шляп и миссии](docs/screenshots/tab2_hats_ru.png) | ![Планшет в масштабе 80% на 1280x800](docs/screenshots/deck80_ru.png) |

| Таблица Cheat Engine v1.0 (+10) | Стартовое сохранение «Свободный старт» |
| :---: | :---: |
| ![Таблица Cheat Engine в работе](docs/screenshots/ce_live.png) | ![Помойная лавка со всеми открытыми предметами](docs/screenshots/starter_save.png) |

## Установка

### Мод-меню (Windows)
1. Закрой Dumpster Gang.
2. Скачай `Dumpster-Gang-ModMenu-v1.0.1.zip` из [GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest).
3. Распакуй папку `RaccoonGame` в корень игры, чтобы файл `RaccoonGame/Binaries/Win64/winhttp.dll` оказался рядом с `RaccoonGame-Win64-Shipping.exe`.
4. Запусти игру и нажми `F1`, `F2` или `L3 + R3`. Для удаления достаточно убрать `winhttp.dll` и `dumpster_gang_mod.ini`.

### Мод-меню (Steam Deck / Linux)
1. Распакуй архив и выполни `sh install-steamdeck.sh`.
2. Добавь в параметры запуска Steam:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

### Таблица Cheat Engine (.CT)
Открой `DumpsterGang_RU_EN_v1.0.1.CT` в Cheat Engine `7.5+`, выбери процесс `RaccoonGame-Win64-Shipping.exe` после загрузки Убежища или миссии и отмечай нужные пункты.

### Стартовое сохранение
1. Закрой Dumpster Gang и на время отключи Steam Cloud в свойствах игры в Steam.
2. Нажми `Win+R` и открой `%LOCALAPPDATA%\RaccoonGame\Saved\SaveGames\<ваш SteamID64>\`.
3. Сделай копию своих текущих `.sav`, затем перенеси все `.sav` из папки `saves\` архива `Dumpster-Gang-Save-FreeStart-v1.0.zip` с заменой.
4. Запусти игру; после загрузки Убежища Steam Cloud можно включить обратно.

## Ссылки

- [Скачать в GitHub Releases](https://github.com/neoru-droid/dumpster-gang-mod-ru/releases/latest)
- [Страница игры с видео-демо и скриншотами](https://neoru-droid.github.io/games/dumpster-gang/)
- [Telegram @neoru_droid - обновления и фиксы под патчи](https://t.me/neoru_droid)
- [Поддержать проект на Boosty (добровольно)](https://boosty.to/cd_tixo)

Автор: **neoru-droid**
