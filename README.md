# Mitsume ga Tooru - Endless Challenge

A hack of the Japanese NES game *Mitsume ga Tooru* (1992). The truck ride from the first level never ends. You have one life. Score as many points as you can.

By Ramaloke (Dragon). Version 1.1. [Русская версия ниже.](#русский)

| Title screen | On the truck | Game Over |
|---|---|---|
| ![Title screen](screenshots/title.png) | ![On the truck](screenshots/truck.png) | ![Game Over](screenshots/gameover.png) |

## Download
Get the patch (`.bps`) from the [latest release](../../releases/latest). There are two patches for the two common dumps of the game; see [Applying the patch](#applying-the-patch) for which one you need. The [RGG-LAND edition](#rgg-land-edition) has its own two patches. This repository holds no game files: you need your own copy of the original game.

## Rules
- Press Start on the title screen. EASY and NORMAL play the same.
- The run starts on the moving truck with 0 points and one life.
- Enemies come in waves: dogs; then skeletons, bats and ghosts; then flying heads and skeletons; then dogs and Easter Island heads without end. A short break follows each wave once the screen is clear.
- Defeated enemies drop coins. Shoot a coin several times to raise its value (10 to 60 points), then pick it up. Coins vanish after a few bounces.
- No power-ups. When your health runs out, the run is over.
- Game Over: CONTINUE starts a new run, END returns to the title screen.
- Your result is the score on the Game Over screen.

## RGG-LAND edition
The same game, made for the RGG-Land event: "FOR RGG-LAND" on the title screen and a still picture, easier on the eyes: the background does not scroll, the truck does not shake, no poles pass by. Its patches have "(RGG-LAND edition)" in the name and are chosen by your ROM file in the same way (table below).

![RGG-LAND edition title screen](screenshots/title_rgg.png)

## Applying the patch
1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) in a browser (or use [Flips](https://github.com/Alcaro/Flips) or any other BPS patcher).
2. Choose your ROM file and the matching `.bps` patch (table below), then apply.
3. Play the patched file in an NES emulator.

The game is *Mitsume ga Tooru (Japan)*, mapper 4, 262160 bytes. Two common dumps differ only in the 16-byte header. Pick the patch by your file's whole-file hash; both patches of an edition give the same game.

| Your ROM | CRC32 | SHA-1 | Patch | RGG-LAND edition patch |
|---|---|---|---|---|
| No-Intro `Mitsume ga Tooru (Japan).nes` (NES 2.0 header) | `73542B44` | `935a8f0c6af755f2f06382f94cb2fd02247b2287` | `Mitsume ga Tooru - Endless Challenge (No-Intro).bps` | `Mitsume ga Tooru - Endless Challenge (RGG-LAND edition) (No-Intro).bps` |
| GoodNES `Mitsume ga Tooru (J) [!].nes` (iNES header) | `E27EC1EC` | `f79d87d9b32498477ec2bf1939979d0d1d7bab7f` | `Mitsume ga Tooru - Endless Challenge (GoodNES).bps` | `Mitsume ga Tooru - Endless Challenge (RGG-LAND edition) (GoodNES).bps` |
| Without the header (both dumps, 262144 bytes) | `C8EDC97E` | `260d54b2605075945767e1adee382c81ce9c4513` | | |

A patch checks the whole file, header included. If the hash without the header matches but neither whole-file hash does, your copy has another header and the patches will refuse it.

## Credits
- Hack: Ramaloke (Dragon).
- *Mitsume ga Tooru* for the Famicom: published by Tomy (1992), based on the manga by Osamu Tezuka.
- Tools: [asm6f](https://github.com/freem/asm6f), [Flips](https://github.com/Alcaro/Flips), [Mesen](https://www.mesen.ca/).

The original game belongs to its rights holders. This project is not affiliated with them. The patches contain no part of the original game.

## Русский
Хак японской игры для NES *Mitsume ga Tooru* (1992). Бесконечная поездка на грузовике из первого уровня, одна жизнь, бесконечные выстрелы и враги, которые пытаются прервать поездку трехглазика. Наберите как можно больше очков.

Автор: Ramaloke (Dragon). Версия 1.1.

### Скачать
Патч (`.bps`) - в [последнем релизе](../../releases/latest); какой из двух выбрать, сказано ниже. У RGG-LAND edition свои два патча. Файлов игры здесь нет: нужна собственная копия (.nes) оригинальной игры.

### Правила
- Нажмите Start на начальном экране. EASY и NORMAL играются одинаково.
- Забег начинается на едущем грузовике: 0 очков и одна жизнь.
- Враги идут волнами: собаки; потом скелеты, летучие мыши и призраки; потом летающие головы и скелеты; потом собаки и головы с острова Пасхи без конца. После каждой волны следует короткая передышка перед следующей волной.
- Из побежденных врагов выпадают монетки. Выстрелите в монетку несколько раз, чтобы поднять ее номинал (от 10 до 60 очков), и затем подберите. Монетки исчезают через несколько отскоков.
- Бонусов нет. Кончилось здоровье - окончился забег.
- Game Over: CONTINUE начинает новую попытку, END возвращает на начальный экран.
- Ваш результат - счет на экране Game Over.

### RGG-LAND edition
Та же игра, сделанная для события RGG-Land: надпись "FOR RGG-LAND" на начальном экране и неподвижная картинка, чтобы не уставали глаза: фон не едет, грузовик не трясется, столбы не проезжают. В названии патчей есть "(RGG-LAND edition)"; патч выбирается по файлу ROM так же (таблица выше).

![RGG-LAND edition](screenshots/title_rgg.png)

### Как пропатчить
1. Откройте в браузере [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) (или используйте [Flips](https://github.com/Alcaro/Flips) либо другой BPS-патчер).
2. Выберите файл ROM и патч `.bps` и примените патч.
3. Запустите получившийся файл в эмуляторе NES.

Патчей два, по одному на каждый распространенный дамп игры: No-Intro `Mitsume ga Tooru (Japan).nes` и GoodNES `Mitsume ga Tooru (J) [!].nes`. Они отличаются только 16-байтным заголовком; выберите патч по хэшу всего файла (таблица выше). Оба патча одной версии дают одну и ту же игру. Патч проверяет весь файл вместе с заголовком. Если хэш без заголовка совпадает, а хэш всего файла ни с одним не совпадает, у вашей копии другой заголовок, и патчи ее не примут.

Оригинальная игра принадлежит правообладателям. Проект с ними не связан. Патчи не содержат оригинальной игры.