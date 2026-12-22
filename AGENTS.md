# AGENTS.md — Гарна галерея фото товару зі збільшенням на телефоні

Завдання DevGuide: https://devguide.com.ua/practice/product-gallery-lightbox · starter v1.0.0 · категорія: website

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `thumbs`: Вибір мініатюри змінює велике фото; дані не дублюються.
- `lightbox`: Велике фото відкривається в окремому повноекранному перегляді.
- `navigation`: Гортання кнопками, стрілками й свайпом працює; Esc закриває.
- `focus`: Фокус залишається всередині перегляду та повертається після закриття.
- `loading`: Мініатюри легкі, основне фото не lazy; інші вантажаться за потреби.
- `variants`: Товари з одним і п’ятьма фото працюють на телефоні та ПК.

Паспорт: `task.slug` = `product-gallery-lightbox`, `task.version` = `1.0.0`.
