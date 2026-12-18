# Segmo: черновики постов для запуска

Ссылка: https://anastasiya798-sudo.github.io/segmo/

## Reddit (r/puzzles, r/webgames, r/SideProject) — English

**Title:** I made a free minimalist logic puzzle game (Segmo) inspired by One Up mechanics

**Body:**
I built Segmo, a small browser puzzle game inspired by One Up-style rules: the board is split
into segments by walls, and every segment of L cells must contain the numbers 1..L with no repeats.
Each puzzle has exactly one solution (checked by a full solver).

- 100 puzzles, 7×7 to 10×10
- works offline, no accounts, no ads, no tracking
- notes mode, conflict highlighting, timer, local progress

Play: https://anastasiya798-sudo.github.io/segmo/

I'd love feedback on difficulty tuning and the level generator.
Source: https://github.com/anastasiya798-sudo/segmo

## Telegram-каналы про головоломки / математику

Сделала бесплатную минималистичную веб-головоломку Segmo по мотивам механики One Up:
поле делится стенками на сегменты, в каждом сегменте из L клеток должны стоять числа 1..L без
повторов. Все пазлы имеют единственное решение (проверено полным решателем). 100 пазлов от 7×7
до 10×10, работает офлайн, без рекламы и аккаунтов.

Играть: https://anastasiya798-sudo.github.io/segmo/

Буду рада фидбеку по сложности генератора.

## Habr / vc.ru — статья

**Заголовок:** Как я сделала генератор головоломок One Up: CSP, уникальность решений и 100 пазлов без бэкенда

**План статьи:**
1. Механика One Up: сегменты-перестановки, домены клеток.
2. Первая попытка: латинский квадрат → нарезка. Почему она гарантированно вырождается
   (каждый сегмент обязан содержать 1, а в латинской строке единица одна).
3. Переворот подхода: сначала нарезка, потом заполнение CSP-решателем
   (naked/hidden singles, MRV backtracking).
4. Удаление подсказок и проверка уникальности решения: `solve_count(limit=2)`.
5. Почему почти все нарезки невыполнимы: измеренные цифры по разным правилам стенок.
6. Фильтры эстетики: швы, замкнутые комнаты, почти-квадраты.
7. Фронтенд: React + TS + Vite, single-file сборка для `file://`, localStorage вместо бэкенда.
8. Итоги и что дальше.

Ссылка на игру и репозиторий в конце статьи.
