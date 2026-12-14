# Робо Кликер 2.0

**Инкрементальная игра · браузерная демоверсия**

[Играть в браузере](https://laubakhmilena.github.io/RoboClicker/) · [Кейс](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/clicker/README.md) · [Дизайн](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/clicker/ECONOMY_DESIGN.md) · [Видео](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/clicker/media/play.mp4) · [Запуск](#запуск) · [Портфолио](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/README.md)

Я спроектировала переход от ручных нажатий к пассивному заработку и обновила оформление сцены и магазина. Это основная версия серии.

![Игровой процесс на GitHub Pages](https://raw.githubusercontent.com/laubakhmilena/laubakhmilena/portfolio-design/projects/clicker/media/robot.jpg)

## Игровое решение

За 200 монет можно купить робота или дважды усилить клик. Первый вариант приносит монету в секунду, второй оставляет 18 монет и повышает базовую силу с 1 до 3. В модели сравниваю доход при разной частоте нажатий.

<details>
<summary>Другие экраны исходной версии</summary>

![Главное меню сборки RoboClicker в Chromium](docs/screenshots/start.webp)

![Игровой экран и магазин улучшений](docs/screenshots/02-clicks-and-upgrades.webp)

![Каталог скинов](docs/screenshots/03-skin-catalog.webp)

![Статистика роботов](docs/screenshots/04-robot-statistics.webp)

</details>

## Управление

Кликайте или касайтесь робота. Разделы, покупки и настройки открываются кнопками.

## Проверка 14 декабря 2026 года

В демо Codex получил 97 монет за 36 нажатий, купил улучшение за 85, затем накопил на робота и проверил автоматическое начисление. Семь файлов ZIP совпадают с исходной версией 1f43c6b.

[Проверки покупок](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/clicker/CHECKS.md) · [Общий отчёт](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/QA.md)

[Таблица баланса](https://github.com/laubakhmilena/laubakhmilena/blob/portfolio-design/projects/clicker/BALANCE.xlsx) · [Предыдущая версия](https://github.com/laubakhmilena/Clicker2.0/tree/portfolio-design)

## Запуск

В корне репозитория выполните `python -m http.server 8000` и откройте `http://localhost:8000/`. Для запуска без платформенного SDK используйте [ветку демоверсии](https://github.com/laubakhmilena/RoboClicker/tree/portfolio-demo). В ней прогресс хранится в браузере. Интеграции Яндекс Игр в демо отключены.

## Файлы проекта

`index.html` — интерфейс; `style.css` и `scene.css` — оформление; `script.js` — игровой цикл; `store-assets/` — материалы.

## Автор и лицензия

[Милена Лаубах (laubakhmilena)](https://github.com/laubakhmilena). Отдельная лицензия не указана.
