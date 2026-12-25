# Scrap Rider — заметки для правок

- Сайт: GitHub Pages из ветки `main` → https://afzal0807.github.io/scraprider/ (Telegram Mini App @ScrapRiderBot).
- **При каждом обновлении** меняй версию в двух местах одинаково: `window.GAME_VERSION` в `index.html` и `version.json`.
  Иначе игроки до 10 минут видят старую копию (кеш GitHub/Telegram).
- Копия файлов игры лежит у пользователя на ПК: `Documents\ScrapRider\telegram\web`.
- Картинки реалистичного стиля лежат в `art/` (рендер своих 3D-моделей в Blender). Их координаты и размеры — в константе `ART` внутри `index.html`;
  номер версии в `ART.v` и в ссылках `art/...?v=` тоже должен совпадать с `GAME_VERSION`, иначе останутся старые картинки.
- Два стиля графики: `cfg.style` = `real` (по умолчанию) или `toon` (старый мультяшный), отрисовка — `drawReal()` и `drawToon()`.
- Байки описаны в `BIKES` (`index.html`): цена, полоски характеристик и множители физики. Картинки: «Ржавый» в `art/bike.webp`, остальные в `art/b_<id>.webp`,
  их координаты в `ART.bikes`. Прочность у каждого своя (`save.hpB[id]`, `save.hp` указывает на выбранный), улучшения общие.
