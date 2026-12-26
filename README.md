# Root Double -Before Crime * After Days- Xtend Edition — Japanese PC Patch

Японский порт / патч для ПК-версии (Steam) **Root Double -Before Crime * After Days- Xtend Edition**, переносящий оригинальный японский текст, графику и видеоролики из **PS3 Xtend Edition** на современный ПК-клиент, с исправлениями движка и готовым скриптом для текстокхукера **Agent**.

*(English instructions below)*

---

## Что входит в патч (Features)

- **Полный японский скрипт (`data/sn.bin`)** — перенесён из японской PS3 Xtend Edition на нативный формат ПК-движка.
- **Патченный `rwxe.exe`**:
  - Переведены все 1 576 встроенных строк и таблиц интерфейса (названия сцен, системные сообщения, подсказки, меню).
  - **Фикс переноса строк после `%N`** во всех 4 текстовых рендерерах (исправлена ошибка английского порта, из-за которой строки после `%N` в Route Select и подсказках настроек выходили за рамку окна).
  - **Встроенный ASLR-совместимый ограничитель 60 FPS** (исправляет ускорение тайминг-анимаций и интро в 2–3 раза на мониторах 120/144/180+ Гц).
- **Гибридный UI (`data/sys.cpk`)** — японские текстуры интерфейса из PS3 Xtend Edition с сохранением ПК-специфичных элементов (`Window / Full`, `ACCEPT`, подсказки клавиатуры/геймпада ПК без PS3-кнопок `L1/R1/□/△`).
- **Интерактивный патчер в 1 клик (`apply_bg_jp_patch.bat`)**:
  - Патчит ваш оригинальный `data/bg.cpk` без сторонних программ (чистый PowerShell, заменяет только 198 различающихся файлов из 5 380).
  - **Спрашивает про установку японских видеороликов** и при согласии (`Y`) сам скачивает с GitHub Releases и распаковывает оба архива с роликами прямо в `data\movie\` (поочерёдно, автоматически удаляя временные ZIP-файлы; также умеет подхватывать уже скачанные вручную `Movies_Part1/2.zip` в папке игры).
- **Все 16 японских видеороликов (`Movies Part 1` + `Part 2`)** — перекодированы из PS3 Xtend Edition (без вшитых английских субтитров и без хвоста Kickstarter-титров в истинной концовке `MOV_DTD.wmv`).
- **Скрипт для Agent (`agent/PC_Steam_Root_Double_Xtend.js`)**:
  - Хукает все реплики, имена персонажей, системные вставки, выборы, экран выбора рутов и TIPS.
  - В реальном времени выводит японский текст закадровых библейских эпиграфов (привязано к `play_se`) и тайминговые японские субтитры для сюжетных видеороликов (синхронизировано с `IMediaControl::Run/Stop`).
  - Фильтрует чисто английские строки.

---

## Установка (Русский)

Требуется установленная оригинальная английская ПК/Steam-версия **Root Double -Before Crime * After Days- Xtend Edition**.

1. Скачайте **`RootDouble_Xtend_JP_Patch_v1.0.zip`** (~178 МБ) со страницы [**Releases**](../../releases/latest).
   *(Архивы с видео `Movies_Part1.zip` и `Movies_Part2.zip` качать вручную не обязательно — установщик сам предложит их скачать и поставить!)*
2. Распакуйте **`RootDouble_Xtend_JP_Patch_v1.0.zip`** в корневую папку игры (туда, где лежит `rwxe.exe`) с заменой файлов (`rwxe.exe`, `data\sn.bin`, `data\sys.cpk`).
3. Запустите **`apply_bg_jp_patch.bat`** в корневой папке игры:
   - Скрипт автоматически пропатчит `data\bg.cpk` (создаст бэкап `data\bg.cpk.eng.bak`).
   - Затем спросит, установить ли **японские видеоролики (~2.42 ГБ)** — нажмите **`Y`** для автоматического скачивания и установки (или **`N`**, чтобы пропустить).
4. После проверки работы игры можно удалить `data\bg.cpk.eng.bak`, папку `bg_jp_patch\` и `apply_bg_jp_patch.bat`.
5. Запускайте игру через `rwxe.exe` (или через Steam).

### Использование скрипта Agent (опционально)
Скопируйте `agent/PC_Steam_Root_Double_Xtend.js` в папку скриптов вашего **Agent** (`data/scripts/`) и выберите его при подключении к `rwxe.exe`.

---

## Installation (English)

Requires an existing installation of the English PC / Steam release of **Root Double -Before Crime * After Days- Xtend Edition**.

### What's Included
- **Full Japanese Xtend script (`data/sn.bin`)** ported from PS3 Xtend Edition to the native PC engine format.
- **Patched `rwxe.exe`** with all 1,576 embedded UI/scene strings localized back to Japanese, a **`%N` word-wrap overflow fix** across all 4 text renderers, and a **built-in ASLR-safe 60 FPS frame limiter** (fixes sped-up animations on 120/144/180+ Hz displays).
- **Hybrid PC/PS3 UI (`data/sys.cpk`)** combining Japanese PS3 Xtend textures with PC-only options (`Screen Mode: Window/Full`, `ACCEPT`, PC gamepad prompts).
- **1-click interactive installer (`apply_bg_jp_patch.bat`)** that patches only the 198 Japanese text/CG entries inside your existing `data/bg.cpk`, then asks whether to **auto-download & install all 16 Japanese videos** from GitHub Releases directly into `data\movie\`.
- **All 16 Japanese videos (`Movies Part 1` + `Part 2`)** without hardcoded English subtitles, with `MOV_DTD.wmv` properly trimmed to match the original Japanese PS3 True Ending duration (`4:20`, no Kickstarter backer audio overhang).
- **Agent texthooker script (`agent/PC_Steam_Root_Double_Xtend.js`)** supporting dialogue, speaker names, choices, overlays, Route Select, TIPS, real-time Japanese Bible epigraph voiceovers, and timed Japanese movie subtitles.

### Steps
1. Download **`RootDouble_Xtend_JP_Patch_v1.0.zip`** (~178 MB) from [**Releases**](../../releases/latest).
   *(You don't need to download `Movies_Part1/2.zip` manually — the installer can download & extract them automatically!)*
2. Extract **`RootDouble_Xtend_JP_Patch_v1.0.zip`** into your game root directory (next to `rwxe.exe`), overwriting existing files.
3. Run **`apply_bg_jp_patch.bat`** in the game root directory:
   - It patches `data\bg.cpk` (backing up the original to `data\bg.cpk.eng.bak`).
   - When prompted about **Japanese movies (~2.42 GB)**, enter **`Y`** to auto-download and install them (or **`N`** to skip).
4. Once verified, you may delete `data\bg.cpk.eng.bak`, `bg_jp_patch\`, and `apply_bg_jp_patch.bat`.
5. Launch the game via `rwxe.exe` or Steam.
