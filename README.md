# Timely Solutions — timelypros.com

Professional Handyman Services | Phoenix, AZ

## Как задеплоить на timelypros.com

### Шаг 1: GitHub
1. Зайдите на github.com и войдите (или зарегистрируйтесь)
2. Нажмите "+" → "New repository"
3. Назовите: `timelypros-site`
4. Нажмите "Create repository"
5. Загрузите ВСЕ файлы из этой папки в репозиторий:
   - Можно через кнопку "uploading an existing file" на странице репозитория
   - Или через Git CLI (см. ниже)

### Шаг 2: Vercel
1. Зайдите на vercel.com → Sign Up (через GitHub)
2. Нажмите "Add New..." → "Project"
3. Найдите репозиторий `timelypros-site` → нажмите "Import"
4. Framework Preset: выберите **Vite**
5. Нажмите "Deploy" — подождите ~1 минуту
6. Ваш сайт будет доступен по адресу типа `timelypros-site.vercel.app`

### Шаг 3: Привязать домен timelypros.com
1. В Vercel → ваш проект → Settings → Domains
2. Введите `timelypros.com` → Add
3. Vercel покажет DNS-записи, которые нужно добавить
4. Зайдите в Squarespace Domains (domains.squarespace.com):
   - Выберите timelypros.com → DNS → DNS Settings
   - Добавьте записи, которые показал Vercel:
     - A запись: `76.76.21.21`
     - CNAME запись: `cname.vercel-dns.com` для `www`
5. Подождите 5-30 минут пока DNS обновится
6. Vercel автоматически выпустит SSL-сертификат (https)

### Готово! 🎉
Ваш сайт будет доступен на https://timelypros.com

## Контакты
- Phone: (602) 396-6053
- Email: contact@timelypros.com
- Phoenix, AZ

## Tech Stack
- React 18
- Vite
- Vercel (hosting)
