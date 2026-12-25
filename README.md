# of the Devil — Русификатор (Episodes 0–3)

Автор: **ByteLoc Studio** ([Boosty](https://boosty.to/bytelocstudio) | [GitHub](https://github.com/ByteLoc))

## О переводе
Переведены все вышедшие главы киберпанк-детектива **of the Devil**, включая свежевышедший **Episode 3** (сюжет, диалоги, судебные заседания и описания улик).

* Перевод выполнен с помощью нейросетей с предварительной сборкой глоссария и ручной правкой кривых склеек.
* Стандартный шрифт заменён на киберпанк-шрифт **Play** с полной поддержкой кириллицы.
* Системные кнопки меню и настройки оставлены в оригинале, чтобы не ломать родную вёрстку игры. Текстуры не переводились.

## Установка (Windows)
1. Скачайте архив `of_the_Devil_RU_Full_Ep0-3.zip` из раздела [Releases]([https://github.com](https://github.com/ByteLoc/of-the-devil-ru/releases/tag/v1.0.0)).
2. В Steam нажмите правой кнопкой по игре → **Управление → Посмотреть локальные файлы**.
3. Распакуйте всё содержимое архива в открывшуюся папку (рядом с `of the Devil.exe`).
4. Запускайте игру как обычно.

## Установка (Linux / Steam Deck)
1. Распакуйте содержимое архива в папку с игрой так же, как на Windows.
2. В Steam откройте **Свойства игры → Общие → Параметры запуска** и вставьте строку:
   ```text
   WINEDLLOVERRIDES="winhttp=n,b" %command%
   ```

## Удаление
Просто удалите из папки игры файлы `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version` и папку `BepInEx/`. Оригинальные файлы игры не затронуты.

## Благодарности и лицензии
* Загрузчик модов: **BepInEx 6** (Unity Doorstop, LGPL-2.1).
* Плагин перехвата и подмены текста: **OTD_ChineseLocalization** (MIT License) от RandolphVI — [GitHub](https://github.com/RandolphVI/oftheDevil_Chinese.git)
* Шрифт: **Play** (SIL Open Font License).
