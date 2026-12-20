# Quiet.md — Полное руководство на русском языке (v0.2.13)

> **Quiet** — быстрое, локальное приложение для заметок, досок и баз данных, написанное на **Rust + GPUI** без Electron и WebView. Создано с нуля так, чтобы **люди и AI-агенты работали в одной базе знаний одновременно** — безопасно, без конфликтов и без лишнего расхода токенов.
>
> *Актуально для версии `quiet 0.2.13` (декабрь 2026). Проверено по исходникам репозитория `s1dashu/quiet-md` и живому CLI.*

---

## Содержание

1. [Философия и архитектура Quiet.md](#1-философия-и-архитектура-quietmd)
2. [Установка, интерфейс и фишки приложения](#2-установка-интерфейс-и-фишки-приложения)
3. [Синхронизация, приватность и self-hosting](#3-синхронизация-приватность-и-self-hosting)
4. [Полный справочник `quiet` CLI (v0.2.13)](#4-полный-справочник-quiet-cli-v0213)
   - [Установка CLI и адресация](#41-установка-cli-и-адресация)
   - [Чтение, поиск и диагностика](#42-чтение-поиск-и-диагностика)
   - [Создание, редактирование и форматирование](#43-создание-редактирование-и-форматирование)
   - [Организация, защита и свойства](#44-организация-защита-и-свойства)
   - [Комментарии и ревью с агентом](#45-комментарии-и-ревью-с-агентом)
   - [Базы данных (`quiet table`)](#46-базы-данных-quiet-table)
   - [Доски Excalidraw (`quiet board`)](#47-доски-excalidraw-quiet-board)
   - [История версий, аудит и откат](#48-история-версий-аудит-и-откат)
   - [Управление окном и визуальный рендер (`render --png`)](#49-управление-окном-и-визуальный-рендер-render---png)
5. [AI-агенты, `quiet run` (QuickJS) и MCP](#5-ai-агенты-quiet-run-quickjs-и-mcp)
   - [Экономия токенов: принцип CLI-first](#51-экономия-токенов-принцип-cli-first)
   - [Интеграция с Antigravity (AGY), Gemini CLI, ресерч-скиллами и macOS](#52-интеграция-с-antigravity-agy-gemini-cli-ресерч-скиллами-и-macos)
   - [Скриптовый движок `quiet run` и API `lib`](#53-скриптовый-движок-quiet-run-и-api-lib)
   - [Другие агенты (Codex и Claude) — кратко](#54-другие-агенты-codex-и-claude--кратко)
6. [Практические воркфлоу и автоматизация (0 токенов + AI)](#6-практические-воркфлоу-и-автоматизация-0-токенов--ai)
7. [Частые грабли и шпаргалка по ошибкам](#7-частые-грабли-и-шпаргалка-по-ошибкам)

---

## 1. Философия и архитектура Quiet.md

### Почему Quiet, а не очередной Electron-комбайн?

- **Обычные файлы на диске (Local-First):** каждая папка в сайдбаре — реальная папка на компьютере, а каждая заметка — обычный файл с именем по заголовку. Никакого vendor lock-in: если вы закроете Quiet навсегда, все ваши файлы останутся на месте.
- **Нативная скорость (Rust + GPUI):** интерфейс рисуется напрямую на GPU (тот же движок, что в редакторе Zed). Нет Electron, нет WebView, нет фоновых сервисов. Дистрибутив весит **~18 МБ** на macOS и **~14 МБ** на Windows.
- **Замеры на документе в 1 000 000 символов (549 глав):**
  - Набор текста: **5.06 мс** (P50) / 5.78 мс (P95)
  - Backspace: **4.99 мс** (P50)
  - Скроллинг: **2.08 мс** (P50)
  *(На экране 120 Гц бюджет кадра — 8.3 мс, то есть остаётся запас даже на мегабайтном документе.)*
- **Сделано для людей и AI-агентов:** утилита `quiet` встроена прямо в приложение и работает через тот же движок, что и GUI. Если вы держите документ открытым в приложении, правка агента аккуратно подхватывается на лету, а при конфликте CLI **откажется перезаписывать ваши несохранённые изменения**.

```mermaid
flowchart LR
  User["Человек (Quiet GUI / Rust + GPUI)"] --> Engine["Общий движок Quiet"]
  Agent["AI-агент (Antigravity / Gemini CLI)"] --> CLI["quiet CLI / quiet run (QuickJS) / quiet mcp"]
  CLI --> Engine
  Engine --> Files["Локальные файлы (.md, .xml, .excalidraw, .sqlite)"]
  Engine --> Meta[".quiet/ (версии, комментарии, метаданные)"]
  Files -.-> Sync["Sync: Quiet Cloud / Cloudflare Workers / Git / iCloud"]
```

### Форматы хранения

| Расширение | Что это | Когда выбирать |
|---|---|---|
| `.md` | Чистый Markdown (поддерживает front matter, `[[wikilinks]]`, LaTeX, таблицы, HTML/MDX-блоки) | **По умолчанию** для заметок, статей, ресерча, совместимости с Git и Obsidian |
| `.xml` | Богатый документ в формате **Feishu (Lark) DocxXML** | Когда нужны колонки, объединённые ячейки таблиц, встроенные доски, сложная вёрстка или автонумерация заголовков |
| `.excalidraw` | Векторная доска Excalidraw | Схемы, архитектура, майндмэпы (открываются и на `excalidraw.com`) |
| `.sqlite` | Локальная база данных (как в Notion/Feishu Bitable) | Трекеры задач, списки чтения, CRM, каталоги с фильтрами, формулами и канбаном |
| `.quiet/` | Служебная скрытая папка библиотеки | Хранит историю версий, комментарии к `.md`-файлам, корзину и метаданные. **Никогда не редактируйте руками!** |

### Честное сравнение с аналогами

| Критерий | Quiet.md (v0.2.13) | Obsidian | Notion |
|---|---|---|---|
| **Движок и вес** | Rust + GPUI (~18 МБ), нативный GPU | Electron (~150+ МБ) | Облако / Electron |
| **Файлы на диске** | `.md`, `.xml`, `.excalidraw`, `.sqlite` | `.md` | Нет (проприетарное облако) |
| **Встроенные базы данных** | Да, нативные `.sqlite` (в активном развитии) | Через плагины (Dataview / Bases) | Да (эталон) |
| **Встроенные доски** | Нативный порт Excalidraw (до 10 000 фигур) | Canvas / плагин Excalidraw | Нет |
| **Работа с AI-агентами** | Встроенный `quiet` CLI, QuickJS-транзакции, `render --png`, MCP App | Плагины / сторонние MCP | Встроенный Notion AI (платный) |
| **Синхронизация** | Бесплатный self-host на Cloudflare Workers, Quiet Sync, Git/iCloud | Платный Sync / iCloud / Git | Встроенная (облако) |
| **Зрелость** | **Beta** (быстро развивается, возможны мелкие баги, мобильные клиенты в бете) | Очень зрелый, огромная экосистема плагинов | Очень зрелый |

---

## 2. Установка, интерфейс и фишки приложения

### Установка

- **macOS (Apple Silicon / Intel, macOS 13+):**
  - Самый удобный способ (сразу добавляет `quiet` в `PATH`):
    ```sh
    brew install --cask quiet-md
    ```
  - Или скачать `.dmg` с [quiet.md](https://quiet.md/?lang=en) / [GitHub Releases](https://github.com/s1dashu/quiet-md/releases). Приложение подписано и нотаризовано Apple.
- **Windows (x64, Win 10 1809+):**
  - Установщик `quiet-md-windows-x64-setup.exe` (автоматически добавляет `quiet.exe` в `PATH`).
  - Есть **Portable ZIP** (`quiet-md-windows-x64-portable.zip`) — хранит настройки в папке `data` рядом с программой, можно носить на флешке.
- **Linux (x86_64, экспериментально):**
  - `AppImage` (поддерживает автообновление внутри приложения) или `.deb` (`sudo apt install ./quiet-md_*_amd64.deb`) или пакет для Arch (`sudo pacman -U ./quiet-md-bin-*.pkg.tar.zst`).

### Фишки редактора и интерфейса

- **Живой Markdown и `/` меню:** набирайте `#`, `-`, `[]`, `>` — форматирование применяется мгновенно. Команда `/` открывает вставку блоков: коллауты, колонки, таблицы с объединёнными ячейками, код с подсветкой, LaTeX-формулы, вложения, обложки и встроенные доски.
- **Новинки последних релизов (0.2.4 – 0.2.13):**
  - **Блокировка документов и папок (`Lock`)** — защита важных заметок от случайных правок человеком или агентом.
  - **`[TOC]`** — вставьте `[TOC]` на отдельной строке, чтобы вывести интерактивное оглавление документа.
  - **Закладка места чтения** — отмечайте, где остановились, и возвращайтесь туда при повторном открытии.
  - **Вкладки и сплит-панели** — работа с несколькими заметками рядом.
  - **Режимы письма:** Focus Mode, Typewriter Mode (пишущая машинка), Paragraph Focus (`⌘⇧F`), **Vim-режим** и масштабирование только текста (`View › Zoom In`).
  - **Quick Note (`⌥ Space` на macOS):** глобальный хоткей открывает компактное окно быстрой заметки поверх любого приложения.
  - **Умная вставка из AI-чатов:** в 0.2.10+ убраны лишние пустые строки при копировании ответов из ChatGPT/Claude.
  - **Пин папок и заметок**, карточный вид папок, табличный вид папок, галерея (masonry) для картинок и поиск с регулярными выражениями (`⌘ J` — глобальный поиск по всей библиотеке).
  - **Горячие клавиши:** нажмите `⌘ /` (`Ctrl /` на Win/Linux), чтобы увидеть все шорткаты и переназначить любой из них.

### Базы данных и доски Excalidraw

- **Базы данных (`.sqlite`):** поддерживают поля `text`, `single_select`, `multi_select`, `person`, `date`, `attachment`, `number`, `checkbox`, `url`, `formula`, `lookup`, `auto_number`, `phone`, `email`, `location`, `barcode`, `progress`, `currency`, `rating`, `link` (связи между таблицами), `created_time`, `modified_time`. Представления (views) с фильтрами, сортировкой, группировкой, канбаном и итогами по колонкам.
- **Доски (`.excalidraw`):** нативный порт Excalidraw — фигуры, привязанные стрелки, свободное рисование, стикеры, фреймы, картинки. Плавный зум трекпадом даже на 10 000 элементах. Можно встроить прямо внутрь `.xml`-документа или хранить отдельным файлом.

### Темы оформления (CSS)

Встроены 4 стиля: **Feishu** (по умолчанию), **Craft**, **Notion** и **Obsidian**. Тёмная тема (`⌃ ⌘ D`) рассчитывается автоматически из светлой палитры.

Свою тему легко сделать через `Settings › Appearance › Edit CSS` (или положить `.css` в папку `themes/` внутри библиотеки):

```css
:root {
  --theme-name: "Warm Paper";
  --theme-base: craft;          /* craft или feishu */
  --accent: hsl(254, 80%, 68%);
  --color-red: #d44c47;
}

.page { color: #37352f; font-size: 16px; line-height: 1.5; max-width: 720px; }
h1 { font-size: 1.875em; font-weight: 600; margin-top: 32px; }
blockquote { border-left: 3px solid var(--accent); }
```

> Поддерживаются `var()`, `/* комментарии */`, Prism-классы подсветки кода (`.token.keyword`, `.token.string` и т.д.), а также именованные цвета (`--highlight-light-*`, `--background-light-*`, `--callout-light-*`).

### Импорт и экспорт

- **Импорт (`File › Import from Another App…` или `quiet import`):** автоматически находит и копирует (не трогая оригиналы) базы **Obsidian** (сохраняя рабочие `[[wikilinks]]`), **Logseq**, **SiYuan** (включая базы данных!), **Typora**, **iA Writer**, а также любые `.md`/`.csv`/`.excalidraw`.
- **Экспорт:** в Markdown (с картинками в `.assets/`), PDF, SVG (для досок), печать или **ZIP-архив целой папки** (с 0.2.13).

---

## 3. Синхронизация, приватность и self-hosting

### Приватность и полный офлайн

По умолчанию без включения синхронизации заметки никуда не отправляются. Чтобы сделать Quiet **на 100% офлайновым**:
1. Отключите анонимную телеметрию:
   ```sh
   quiet telemetry off
   # или переменная окружения DO_NOT_TRACK=1
   ```
   *(Либо в приложении: `Settings › Network & Privacy › Anonymous usage statistics` и `Send crash reports`.)*
2. Отключите автопроверку обновлений — начиная с **0.2.13**, при выключенной проверке обновлений Quiet вообще не выходит в сеть.

### Бесплатный Self-Hosted Sync на Cloudflare Workers

Если не хочется заводить аккаунт Quiet Cloud, можно за 20 секунд поднять собственный сервер синхронизации на бесплатном тарифе Cloudflare (карта не требуется, веб-версия тоже подключается):

1. В приложении: `Settings › Sync › Your own server › Deploy to Cloudflare` → откроется страница создания API-токена Cloudflare с нужными правами → вставьте токен → **Deploy**.
2. Или через CLI:
   ```sh
   quiet sync deploy --token-stdin < token.txt
   quiet sync pair   # выдаст ссылку для подключения второго устройства
   ```
3. **Нюанс для РФ/СНГ и Китая:** если провайдер блокирует `*.workers.dev`, при деплое укажите собственный домен/поддомен, привязанный к вашему аккаунту Cloudflare.

*(Подробная пошаговая инструкция лежит рядом в [docs/cloudflare-sync-guide.md](file:///Users/aj/Documents/ai_projects/ai-setup-quiet/docs/cloudflare-sync-guide.md).)*

Также ничто не мешает синхронизировать папки через **Git** или **iCloud** — формат хранения `FORMAT 6` раскладывает метаданные по устройствам в `.quiet/meta/`, чтобы избегать конфликтов.

---

## 4. Полный справочник `quiet` CLI (v0.2.13)

### 4.1. Установка CLI и адресация

Проверка установки:
```sh
quiet version
# quiet 0.2.13
```

Если команда не найдена:
- **macOS:** `Settings › Agent › Install Command` (создаст симлинк в `~/.local/bin/quiet`), либо вручную:
  ```sh
  mkdir -p ~/.local/bin && ln -sf /Applications/Quiet.app/Contents/MacOS/quiet ~/.local/bin/quiet
  ```
- **Linux (AppImage):** `ln -sf /path/to/quiet-md-*.AppImage ~/.local/bin/quiet`

#### Как устроена адресация

| Сущность | Синтаксис | Примеры и правила |
|---|---|---|
| **Документ (`DOC`)** | `Папка/Путь` или уникальное имя | `Knowledge/10-Projects/План` (расширение `.md`/`.xml` можно опускать). Если имя уникально во всей библиотеке — достаточно `План`. |
| **Папка (`FOLDER/`)** | Путь со слэшем на конце | `Knowledge/00-Inbox/` (важно для `mv`, `rm`, `rename`, чтобы отличить папку от документа). |
| **Блок (`REF`)** | `#позиция~отпечаток` | `#3~k7f2` — выдаётся командами `outline`, `blocks`, `find`. Отпечаток защищает от правок не того блока! |
| **Заголовок как `REF`** | Текст заголовка | `'## Итоги'`, `'#Итоги'` или `'Итоги'`. Если заголовков с таким именем два — вернётся ошибка `ambiguous_ref` со списком точных `REF`. |
| **Секция** | `--section` / `--no-heading` | `--section` берёт заголовок и всё содержимое до следующего заголовка того же или более высокого уровня. |

#### Глобальные флаги и коды возврата

- `--dry-run` — есть у **каждой** команды записи: показывает diff, ничего не меняет.
- `--expect-rev REV` — оптимистичная блокировка: если документ изменился после чтения, команда упадёт с `stale_rev` (код `4`), не затирая чужие правки.
- `--json` (или `--format json`) — машиночитаемый вывод и ошибки в stderr (`{"error": {"code", "message", "hint"}}`).
- `--library DIR` — работать с произвольной папкой на диске, не добавляя её в приложение.
- **Коды выхода:** `0` — успех; `1` — прочие ошибки (`io`, `confirm`, `exists`); `2` — неверные аргументы; `3` — не найдено / нет изменений (`not_found`, `no_match`, `no_change`, `stale_ref`, `ambiguous`); `4` — конфликт версий (`stale_rev`, `conflict`).

---

### 4.2. Чтение, поиск и диагностика

```sh
# Список верхнеуровневых папок (или содержимого папки)
quiet ls
quiet ls Knowledge/10-Projects -r --kind md --sort modified
quiet ls --paths                                  # чистые пути, готовые для передачи в скрипты

# Полнотекстовый поиск (документы, содержащие ВСЕ слова)
quiet find архитектура cloudflare --in Knowledge --limit 10

# Оглавление документа с REF и размером секций (ОБЯЗАТЕЛЬНО перед чтением длинных заметок!)
quiet outline Knowledge/30-Knowledge/Guide

# Чтение одной секции или всего документа
quiet read 'Guide#3~k7f2' --section               # только нужная секция
quiet read Guide --as md --max-chars 0            # весь документ без обрезки (по умолчанию лимит 40 000 симв.)

# Фильтрация блоков внутри документа
quiet blocks Guide --kind todo --undone           # все невыполненные чекбоксы
quiet blocks Guide --grep "TODO"                  # блоки, содержащие текст

# Ссылки (исходящие и обратные backlinks), путь на диске, метаданные и аудит
quiet links Guide                                 # кто ссылается на Guide и куда ссылается он
quiet path Guide                                  # абсолютный путь к файлу на диске
quiet info Guide                                  # статистика: слова, символы, размер, кол-во версий
quiet check                                       # аудит всей базы: битые ссылки, пустые страницы, лишние файлы
```

---

### 4.3. Создание, редактирование и форматирование

```sh
# Создание заметок, папок и заметок из шаблонов
quiet new "План релиза" --in Knowledge/10-Projects --kind md --md $'## Цели\n- [ ] Собрать билд'
quiet new "Встреча" --template Daily --in Knowledge/00-Inbox    # подставит {{date}}, {{title}}
quiet templates --in Knowledge/80-Templates                     # список шаблонов
quiet template save Knowledge/10-Projects/Эталон                # сохранить заметку как шаблон
quiet mkdir "Sprint-12" --in Knowledge/10-Projects

# Точечная вставка (--start | --end | --after REF | --before REF | --into REF | --end-of HEADING)
quiet insert "План релиза" --end-of "Цели" --md '- [ ] Написать changelog'
cat draft.md | quiet insert "План релиза" --end --md -          # чтение Markdown из stdin

# Замена, удаление и перемещение блоков/секций
quiet replace 'План релиза#3~k7f2' --section --md $'## Цели\nОбновлённый текст' --dry-run
quiet delete 'План релиза#5~ab12' --section
quiet move 'План релиза#5~ab12' --after '#2~cd34' --section

# Изменение одного блока (текст, чекбокс, тип, стиль, автонумерация заголовков)
quiet set 'План релиза#4~ef56' --done                           # отметить todo выполненным
quiet set 'План релиза#2~cd34' --text 'Новые цели' --color blue --bg none
quiet set 'План релиза#2~cd34' --seq-auto                       # автонумерация заголовка (только .xml)

# Поиск и замена по документу (сохраняет стили!)
quiet replace-text "План релиза" "v0.2.12" "v0.2.13"
quiet replace-text "План релиза" "task-(\d+)" "ISSUE-$1" --regex

# Конвертация и экспорт
quiet convert "План релиза" --to doc                            # .md -> .xml (или обратно: --to md --force)
quiet export "План релиза" --to ./release.md --all              # с картинками в release.assets/
```

---

### 4.4. Организация, защита и свойства

```sh
# Переименование, перемещение (ссылки [[...]] переписываются автоматически!), дублирование
quiet rename "План релиза" "Релиз 1.0"
quiet mv "Релиз 1.0" Knowledge/90-Archive/
quiet mv "Релиз 1.0" --before "Другой документ"                 # порядок в сайдбаре
quiet duplicate "Релиз 1.0" "Релиз 1.1"

# Закрепление в сайдбаре и блокировка от изменений (новинка 0.2.13)
quiet pin "Релиз 1.0"
quiet lock Knowledge/30-Knowledge/Важно                         # нельзя изменить, пока не сделаешь unlock
quiet unlock Knowledge/30-Knowledge/Важно

# Свойства страницы и YAML Front Matter
quiet props "Релиз 1.0" --icon 🚀 --width wide --set status=active --add tags=release --type priority=number

# Корзина, неиспользуемые ассеты и управление папками сайдбара
quiet rm "Старый черновик"                                      # в корзину (хранится 30 дней)
quiet trash && quiet untrash "Старый черновик"
quiet assets                                                    # найти неиспользуемые картинки/файлы
quiet assets clean                                              # очистить неиспользуемые ассеты
quiet folders add ~/Documents/WorkNotes                         # подключить папку в сайдбар на месте
```

---

### 4.5. Комментарии и ревью с агентом

Комментарии в Quiet работают как в Feishu/Google Docs: вы выделяете фразу в приложении (`⌘⌥M`), пишете замечание, а AI-агент читает открытые треды, вносит правки, отвечает от своего имени (`--author`) и закрывает комментарий.

```sh
# Посмотреть все открытые комментарии (по документу, папке или всей библиотеке)
quiet comments "Статья"
quiet comments --in Knowledge/10-Projects --status open

# Прочитать блок, к которому привязан комментарий (REF берётся из вывода comments)
quiet read 'Статья#2~xs96'

# Ответить и закрыть тред (всегда указывайте --author или $QUIET_AUTHOR!)
quiet comment reply "Статья" cl9w7ikg5flx2 "Исправил формулировку и добавил источник" --author Antigravity
quiet comment solve "Статья" cl9w7ikg5flx2 --author Antigravity

# Оставить собственный комментарий агента на конкретную фразу или всю страницу
quiet comment 'Статья#2~xs96' "Уточнить цифру: в исходнике указано 14 дней" --quote "две недели" --author Antigravity
quiet comment "Статья" --page "Общее ревью: структура отличная, не хватает выводов" --author Antigravity
```

---

### 4.6. Базы данных (`quiet table`)

Строки имеют постоянные ID (`r12`). Значения передаются так же, как вы вводите их в приложении.

```sh
# Создать базу данных (с нуля или из CSV)
quiet new "Задачи" --in Knowledge/50-Databases --kind table --fields Название,Статус,Приоритет,Дедлайн
quiet new "Книги" --kind table --csv books.csv

# Выборка с фильтрацией, сортировкой, группировкой и статистикой
quiet table Задачи --where 'Статус != Готово' --where 'Приоритет = P1' --sort Дедлайн:asc --as md
quiet table Задачи --group Статус --stats --as md

# Операторы --where: = != ~ !~ > >= < <= empty notempty before after
# Даты понимают относительные значения: today, this_week, past_7, this_month

# Добавление, массовое обновление и удаление строк
quiet table add Задачи --set Название="Настроить бэкап" --set Статус=В_работе --set Приоритет=P1
quiet table update Задачи --where 'Статус = Бэклог' --set Статус=В_работе --dry-run
quiet table delete Задачи r12

# Управление схемой: поля и представления (views)
quiet table field add Задачи Оценка --type rating --format stars=5
quiet table view add Задачи Канбан --kind kanban
quiet table view set Задачи Канбан --where 'Статус != Готово' --stack Статус
```

---

### 4.7. Доски Excalidraw (`quiet board`)

Агент может программно рисовать схемы на досках, используя упрощённый формат Excalidraw skeletons (стрелки со `start`/`end` сами привязываются к границам фигур!):

```sh
# Создать доску и посмотреть её элементы
quiet new "Архитектура" --in Knowledge/60-Boards --kind board
quiet board Архитектура

# Добавить связанные блоки
quiet board add Архитектура --elements '[
  {"type":"rectangle","id":"a","x":0,"y":0,"width":180,"height":70,"label":{"text":"Quiet GUI"}},
  {"type":"rectangle","id":"b","x":280,"y":0,"width":180,"height":70,"label":{"text":"quiet CLI"}},
  {"type":"arrow","start":{"id":"a"},"end":{"id":"b"}}
]'

# Выравнивание, стилизация и группировка
quiet board align Архитектура middle a b
quiet board set Архитектура a --stroke '#2f6feb' --fill '#ddf4ff'
```

---

### 4.8. История версий, аудит и откат

Каждое сохранение создаёт снимок (по умолчанию хранится 20 версий, до 30). В синхронизируемых папках дополнительно ведётся подробный журнал изменений (`log`, `diff`, `blame`, `revert`) с указанием, какой именно агент или устройство внесли правку.

```sh
# Локальная история документа
quiet history "План релиза"                 # список версий (1 = самая свежая)
quiet history "План релиза" 1               # diff относительно последней версии
quiet restore "План релиза" 1               # откатить (безопасно: текущая версия сохранится перед откатом)
quiet history save "План релиза" --label "Перед рефакторингом"

# Журнал и откат целой сессии агента (для синхронизируемых папок)
quiet log --by Claude --since 2026-12-19
quiet diff "План релиза"
quiet blame "План релиза"                   # кто и когда менял каждый блок
quiet revert <CHANGE_ID>                    # откат конкретного изменения
```

---

### 4.9. Управление окном и визуальный рендер (`render --png`)

Новинки **0.2.13**, превращающие мультимодального агента в полноценного соавтора:

```sh
# Открыть заметку в приложении на нужном блоке (не забирает фокус клавиатуры, если не указан --focus)
quiet open 'План релиза#Цели'

# Отрендерить документ, секцию или доску в PNG глазами Quiet (macOS/Windows, приложение может быть закрыто!)
quiet render 'План релиза#3~k7f2' --section --png --theme dark --width 1200 --out /tmp/preview.png
quiet render Архитектура --png --frame "Main" --out /tmp/board.png

# Управление окном Quiet
quiet window status --json
quiet window front
quiet window size 1280x800
quiet window center
```

> **Зачем нужен `quiet render --png`?** После генерации сложной таблицы, формулы LaTeX, диаграммы или доски Excalidraw агент может отрендерить блок в PNG и «посмотреть» на результат, чтобы убедиться, что вёрстка не поехала.

---

## 5. AI-агенты, `quiet run` (QuickJS) и MCP

### 5.1. Экономия токенов: принцип CLI-first

Типичная ошибка при работе AI с базой знаний — читать файлы целиком через `cat`/`read_file`. В Quiet правильный цикл выглядит так:

1. `quiet find` / `quiet ls` — найти нужные пути (десятки токенов).
2. `quiet outline DOC` — получить структуру заголовков и их `REF`.
3. `quiet read DOC#REF --section` — прочитать **только нужную секцию**.
4. `quiet insert` / `quiet replace` / `quiet set` — внести точечную правку с `--expect-rev`.
5. Для массовых операций по десяткам заметок — **`quiet run script.js`** (выполняется локально за миллисекунды, **0 токенов на промежуточные данные**, одна атомарная транзакция).

### 5.2. Интеграция с Antigravity (AGY), Gemini CLI, ресерч-скиллами и macOS

В **Antigravity** и **Gemini CLI** связка с Quiet.md на macOS строится на трёх слоях: **глобальные скиллы** (`~/.agents/skills/`), **проектные правила** (`AGENTS.md`) и **CLI-first доступ** к `/Users/aj/.local/bin/quiet`.

#### 1. Подключение Quiet к Antigravity и Gemini CLI
- **Скилл `quiet-md`** установлен в `~/.agents/skills/quiet-md/SKILL.md` (для Gemini CLI при необходимости можно также добавить симлинк или установить через `npx skills add s1dashu/quiet-md -g -y`). Агент автоматически подхватывает команды `quiet` при любых запросах про заметки, базу знаний и комментарии.
- **Проектные правила** [AGENTS.md](file:///Users/aj/Documents/ai_projects/ai-setup-quiet/AGENTS.md) закрепляют режим **CLI-first** (сначала `quiet outline`, затем `quiet read --section`, для массовых правок — `quiet run` и обязательный снапшот `quiet-backup.sh`).
- **Gemini CLI (`gemini`):** работает с `quiet` напрямую через терминал по тем же правилам CLI-first, либо через MCP (добавьте блок `quiet` из [configs/mcp-quiet.json](file:///Users/aj/Documents/ai_projects/ai-setup-quiet/configs/mcp-quiet.json) в `~/.gemini/settings.json`).
- **MCP (опционально для клиентов без терминала):**
  ```json
  {
    "mcpServers": {
      "quiet": {
        "command": "/Users/aj/.local/bin/quiet",
        "args": ["mcp", "--library", "/Users/aj/Documents/Knowledge"]
      }
    }
  }
  ```

#### 2. Связка с ресерч-скиллами и скриптами на macOS

| Скилл / Команда | Расположение | Что делает и куда сохраняет в Quiet |
|---|---|---|
| **`/last30days <тема>`** | `~/.agents/skills/last30days/` | Мониторит свежие тренды за последние 30 дней; сырые брифы попадают в `Last30Days/` и `Knowledge/40-Research/` и сразу ищутся в Quiet через `⌘ J`. |
| **`/cis-research <тема>`** | `~/.agents/skills/cis-research/` | Кросс-поиск по первичным EN-источникам + СНГ-площадкам (Хабр, VC.ru, 4PDA, Telegram) с учётом региональных нюансов. Итоговый бриф сохраняется в `Knowledge/40-Research/` через `quiet new ... --kind md`. |
| **`research`** (скилл и субагент) | `~/.agents/skills/research/` | Делегирует широкий поиск и чтение в read-only субагент, не засоряя основной контекст Antigravity/Gemini, и возвращает выжимку для сохранения в `Knowledge/30-Knowledge/` или `40-Research/`. |
| **`quiet-md`** | `~/.agents/skills/quiet-md/` | Учит агента работать с заметками, SQLite-базами, досками Excalidraw и комментариями строго через `quiet` CLI. |

#### 3. Типовой пайплайн «Ресерч → База знаний → Задача» в Antigravity / Gemini
1. Запускаете `/cis-research <тема>` или `/last30days <тема>`.
2. Агент собирает факты (при необходимости через `research`-субагента) и сохраняет структурированный Markdown-бриф прямо в Quiet:
   ```sh
   quiet new "Бриф: Тема" --in Knowledge/40-Research --kind md --md - <<'EOF'
   ## Вывод
   ...
   EOF
   ```
3. Если по итогам ресерча появились действия — агент добавляет строку в базу задач:
   ```sh
   quiet table add Knowledge/50-Databases/Projects-Tasks --set Title="Проверить инструмент X" --set Status=Todo --set Priority=P2
   ```
4. Открывает готовый бриф в окне Quiet: `quiet open "Бриф: Тема"`.

#### 4. macOS-автоматизация вокруг Quiet
- **Мгновенный захват:** `⌥ Space` (Quick Note) для мыслей + `scripts/clip-url.sh <URL>` для сохранения веб-статей в `00-Inbox/` без расхода токенов.
- **Фоновое расписание:** через слэш-команду `/schedule` в Antigravity или нативный `launchd` / Hazel на macOS удобно запускать:
  - ежедневно: `quiet run .../scripts/todo-digest.js` (обновление `10-Projects/Todo-Digest.md`);
  - раз в неделю: `.../scripts/library-audit.sh` (проверка битых ссылок и лишних ассетов) и `quiet-backup.sh snapshot "weekly"`.

### 5.3. Скриптовый движок `quiet run` и API `lib`

`quiet run` запускает JavaScript во встроенной песочнице **QuickJS** (без доступа к сети и ФС, только объект `lib`, таймаут 60 сек). **Главное свойство — транзакционность:** если скрипт выбросит исключение, в библиотеку не запишется ни байта.

- Запуск из файла: `quiet run script.js`
- Однострочник: `quiet run -e 'return lib.ls().map(f => f.path)'`
- Из stdin: `quiet run -`
- Также доступны `quiet call OP JSON` (одна операция) и `quiet batch` (массив операций одним коммитом).

#### Основные методы `lib` и `doc`

| Объект | Методы |
|---|---|
| **`lib`** | `ls(folder?, opts)`, `find(words, opts)`, `doc(path, {rev})`, `create(title, opts)`, `mkdir(name, opts)`, `check()`, `comments(folder?, opts)`, `rename`, `move`, `remove`, `pin`, `duplicate`, `info`, `trash`, `untrash`, `unusedAssets`, `call(op, args)` |
| **`doc` (чтение)** | `outline()`, `blocks(opts)`, `block(ref)`, `section(ref)`, `markdown(ref?, opts)`, `text(ref?, opts)`, `links()`, `info()`, `history(v?)` |
| **`doc` (правка)** | `insert(md, where)`, `append(md)`, `prepend(md)`, `replace(ref, md, opts)`, `remove(ref, opts)`, `move(ref, where, opts)`, `setText`, `setDone`, `setKind`, `style`, `replaceText`, `tidySpacing`, `props`, `convert` |
| **`doc` (базы и доски)** | `table(opts)`, `addRows`, `updateRow`, `updateWhere`, `deleteWhere`, `addField`, `views`, `addView`, `board(opts)`, `addToBoard`, `setOnBoard`, `boardAction` |
| **`doc` (комментарии)** | `comments(opts)`, `comment(ref, text, opts)`, `reply(id, text, opts)`, `solve(id, opts)`, `reopen(id)`, `deleteComment(id)` |

#### Рецепт 1: собрать все открытые задачи со всех заметок в одну сводку
```js
const notes = lib.ls("Knowledge/10-Projects", { recursive: true })
  .filter(e => e.kind === "doc" || e.kind === "md");

let md = "";
for (const e of notes) {
  const open = lib.doc(e.path).blocks({ kind: "todo", done: false });
  if (open.length) {
    md += `## [[${e.path}]]\n` + open.map(t => `- [ ] ${t.text}`).join("\n") + "\n\n";
  }
}
return md ? lib.create("Открытые задачи", { folder: "Knowledge/10-Projects", kind: "md", md }).path : "Задач нет";
```

#### Рецепт 2: нарезать длинный документ на отдельные страницы по заголовкам H2
```js
const doc = lib.doc("Спецификация");
lib.mkdir("Спецификация-главы", { folder: "Knowledge/10-Projects" });
for (const h of doc.outline().headings.filter(h => h.level === 2)) {
  lib.create(h.text, {
    folder: "Knowledge/10-Projects/Спецификация-главы",
    kind: "md",
    md: doc.markdown(h.ref, { section: true, heading: false }),
  });
}
```

#### Рецепт 3: автоматически построить схему на доске Excalidraw из заголовков документа
```js
const steps = lib.doc("Процесс").outline().headings.filter(h => h.level === 2);
const board = lib.create("Схема процесса", { folder: "Knowledge/60-Boards", kind: "board" });
board.addToBoard(steps.flatMap((h, i) => [
  { type: "rectangle", id: `s${i}`, x: i * 260, y: 0, width: 200, height: 80, label: { text: h.text } },
  ...(i ? [{ type: "arrow", start: { id: `s${i - 1}` }, end: { id: `s${i}` } }] : []),
]));
```

### 5.4. Другие агенты (Codex и Claude) — кратко

Если когда-нибудь понадобится подключить Quiet к другим клиентам:
- **Универсальный скилл:** `npx skills add s1dashu/quiet-md -g -y`
- **Codex (боковая панель ChatGPT app):** `codex plugin marketplace add s1dashu/quiet-md && codex plugin add quiet@quiet`
- **Claude Code / Desktop:** `claude plugin marketplace add s1dashu/quiet-md && claude plugin install quiet@quiet` (или `quiet mcp --app` в `claude_desktop_config.json`).

---

## 6. Практические воркфлоу и автоматизация (0 токенов + AI)

### Структура PARA в базе `Knowledge`

| Папка | Назначение | Формат |
|---|---|---|
| `00-Inbox/` | Быстрые заметки (`⌥ Space`), веб-клиппер, входящие | `.md` |
| `10-Projects/` | Активные проекты и `Todo-Digest.md` | `.md` / `.xml` |
| `20-Areas/` | Постоянные зоны ответственности | `.md` |
| `30-Knowledge/` | Вечнозелёные заметки, справочники, мануалы | `.md` |
| `40-Research/` | Брифы исследований (`/last30days`, `/cis-research`) | `.md` |
| `50-Databases/` | SQLite-базы (`Projects-Tasks.sqlite`, `Reading-Bookmarks.sqlite`) | `.sqlite` |
| `60-Boards/` | Доски Excalidraw | `.excalidraw` |
| `80-Templates/` | Шаблоны (`Project.md`, `Meeting.md`, `Daily.md`, `Research.md`) | `.md` |
| `90-Archive/` | Архив и официальный `Quiet-Guide/` | `.md` / `.xml` |

### Готовые скрипты автоматизации из `ai-setup-quiet/scripts/` (0 токенов)

1. **Веб-клиппер в `00-Inbox/`:**
   ```sh
   /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/clip-url.sh "https://example.com/article"
   ```
2. **Сборка дайджеста всех незакрытых `- [ ]` по базе:**
   ```sh
   quiet run /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/todo-digest.js
   ```
3. **Аудит здоровья библиотеки** (`quiet check`, неиспользуемые ассеты, размер инбокса, Git):
   ```sh
   /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/library-audit.sh
   ```
4. **Архивация старых заметок (всегда сначала `--dry-run`!):**
   ```sh
   quiet run /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/archive-stale.js --dry-run
   ```
5. **Страховочный Git-снапшот перед массовыми правками агента:**
   ```sh
   /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/quiet-backup.sh snapshot "перед рефакторингом"
   /Users/aj/Documents/ai_projects/ai-setup-quiet/scripts/quiet-backup.sh undo
   ```

### Два любимых AI-сценария

- **Сценарий «Ревью через комментарии»:** открываете черновик в Quiet → выделяете спорные места и жмёте `⌘⌥M` → пишете короткие пометки («сократи», «добавь пример», «проверь дату») → говорите агенту: *«Разбери мои комментарии в заметке X»*. Агент читает `quiet comments`, правит, отвечает с `--author` и закрывает решённые треды.
- **Сценарий «Визуальная проверка»:** просите агента сверстать таблицу или схему на доске → агент вызывает `quiet render 'DOC#REF' --png` → сам проверяет картинку на наложения/обрезания → открывает вам готовый результат командой `quiet open DOC`.

---

## 7. Частые грабли и шпаргалка по ошибкам

| Ситуация / Ошибка | Почему случилось | Что делать |
|---|---|---|
| `stale_ref` или `stale_rev` (код 3/4) | Документ изменился после того, как вы его прочитали (например, вы дописали строку в GUI) | **Никогда не форсить.** Прочитать `outline` / `read` заново и повторить правку с новым `REF`/`REV`. |
| `ambiguous_ref` | В документе два заголовка с одинаковым названием | Взять точный `REF` с отпечатком (`#7~p2ka`) из подсказки в тексте ошибки. |
| `no_match` / `no_change` | `replace-text` ничего не нашёл или `set` ничего не меняет | В Quiet запись без реального изменения считается ошибкой — проверьте текст без Markdown-разметки (`важно`, а не `**важно**`). |
| Пропали или сломались ссылки | Файлы переименовали/переместили в Finder в обход Quiet | Перемещайте и переименовывайте через приложение или `quiet mv` / `quiet rename` — они автоматически обновляют `[[wikilinks]]`. |
| Ошибка оболочки с `#` | Zsh/Bash интерпретирует `#` или пробелы в аргументах | Всегда берите `DOC#REF` в кавычки: `'План#3~k7f2'`, `--after '## Итоги'`. |
| Неизвестный флаг проигнорирован | CLI не падает на лишнем флаге, а пишет `note: --foo was ignored` в stderr | Читайте stderr и проверяйте `quiet help <команда>`. |
| Что-то пошло не так | Агент или скрипт внесли неудачную правку | `quiet history DOC` → `quiet restore DOC 1` (или `quiet-backup.sh undo`). |

---

*Собрано с любовью для работы с Quiet.md. Официальный репозиторий: [s1dashu/quiet-md](https://github.com/s1dashu/quiet-md) · Сайт: [quiet.md](https://quiet.md/?lang=en).*
