# Портфолио — Александр, UX/UI / Product designer

Персональный сайт-портфолио с кейсами по продуктовому и интерфейсному дизайну. Свёрстан на чистом HTML, Tailwind CSS (CDN) и JavaScript без сборщика — сайт можно открыть локально или опубликовать на GitHub Pages как статический.

## Страницы

- `index.html` — главная: hero, карточки кейсов, контакты.
- `case-1.html` — Магазин монет в ВТБ Онлайн.
- `case-2.html` — Онлайн-аренда банковских ячеек.
- `case-3.html` — Переводы металла между клиентами банка.
- `case-4.html` — Редизайн UI-kit и сайта «Университет Синергия».

## Особенности

- Адаптивная вёрстка: мобильные, планшет, десктоп (12-колоночная сетка).
- Единая дизайн-система: палитра, скругления, типографика, отступы (см. `DESIGN.md`).
- Шапка-капсула с матовым стеклом (`backdrop-filter`), мобильное бургер-меню с плавным раскрытием через CSS Grid.
- Плавный скролл по якорям и Scroll Reveal (появление секций только через прозрачность, с поддержкой `prefers-reduced-motion`).
- Все пути к ассетам относительные (`images/...`, `case-1.html` и т. д.) — сайт работает и в корне домена, и в подпапке вида `https://<username>.github.io/<repo>/`.
- У каждой страницы есть `title`, `meta description`, `viewport` и favicon (`images/favicon.svg`).

## Структура проекта

```
.
├── index.html
├── case-1.html
├── case-2.html
├── case-3.html
├── case-4.html
├── burger.css
├── DESIGN.md
├── README.md
├── .gitignore
├── .nojekyll
└── images/
```

Внешние зависимости (нужен интернет при открытии): Tailwind Play CDN и Google Fonts (Manrope, Playfair Display). Все изображения, иконки и логотип лежат локально в `images/`.

## Локальный запуск

Откройте `index.html` в браузере или запустите локальный сервер:

```bash
python -m http.server 8000
```

и перейдите на `http://localhost:8000`.

## Выгрузка на GitHub

### Вариант 1. Через веб-интерфейс (без установки Git)

1. На GitHub нажмите **New repository**, задайте имя (например, `portfolio`), выберите **Public** и создайте репозиторий без README и `.gitignore`.
2. На странице пустого репозитория нажмите **uploading an existing file** (или **Add file → Upload files**).
3. Перетащите в окно загрузки:
   - `index.html`, `case-1.html` … `case-4.html`;
   - `burger.css`, `README.md`, `DESIGN.md`;
   - папку `images/` целиком.
4. Нажмите **Commit changes**.
5. При необходимости добавьте через **Add file → Create new file** файл `.nojekyll` (пустой) — он отключает обработку Jekyll и ускоряет публикацию GitHub Pages. Файл `.gitignore` можно добавить так же или загрузить отдельно (**Add file → Upload files**).

> Файлы, начинающиеся с точки (`.nojekyll`, `.gitignore`), на Windows могут быть скрыты — создайте их через веб-интерфейс GitHub, если не получается перетащить.

### Вариант 2. Через GitHub Desktop

1. Установите [GitHub Desktop](https://desktop.github.com/) и войдите в аккаунт.
2. **File → Add local repository** → выберите папку проекта. Если Git-репозитория ещё нет, выберите **create a repository** для этой папки.
3. Укажите имя репозитория и нажмите **Publish repository**.

### Вариант 3. Через Git в терминале

```bash
git init -b main
git add .
git commit -m "Портфолио: главная и 4 кейса"
git remote add origin https://github.com/<username>/<repo>.git
git push -u origin main
```

## Публикация на GitHub Pages

1. В настройках репозитория откройте **Settings → Pages**.
2. В разделе **Build and deployment** выберите **Deploy from a branch**.
3. Укажите ветку `main` и папку `/ (root)`, нажмите **Save**.
4. Через 1–2 минуты сайт будет доступен по адресу `https://<username>.github.io/<repo>/`.

Обновление сайта: замените изменённые файлы в репозитории (или закоммитьте через GitHub Desktop / Git) — GitHub Pages пересоберёт сайт автоматически.

## Контакты

- Telegram: [t.me/aldo_rain](https://t.me/aldo_rain)
- Email: al_kay93@mail.ru
- Телефон: +7 977 845-65-06
- Резюме: [hh.ru](https://hh.ru/resume/57a7519eff114cbcf90039ed1f6c724a4b5450)
