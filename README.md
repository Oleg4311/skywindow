# SkyWindow

Учебный по масштабу веб-дашборд погоды и веб-камер. Сделан в октябре 2026 года (коммиты от 20.10.2026). Автор по истории коммитов — Олег ([`Oleg4311`](https://github.com/Oleg4311)), full-stack разработчик.

**Развёрнутое приложение: [skywindow.onrender.com](https://skywindow.onrender.com/)**

Фронтенд React и API NestJS работают вместе на одном сервисе Render.
GitHub Pages для этого развёртывания не нужен.

Погода и веб-камеры 19 городов: React + TypeScript + Vite и NestJS.
Россия: Москва, Санкт-Петербург, Казань, Сочи, Екатеринбург, Новосибирск.
Бельгия: Брюссель, Антверпен, Гент, Брюгге, Льеж.
Прогноз на пять дней, местное время, поиск города и камеры в радиусе 30 км.
Обновление данных каждые пять минут. Источники: Open-Meteo и Windy Webcams API v3.

## Локальный запуск

Нужны Node.js 22+ и npm.

```powershell
npm ci
Copy-Item apps/api/.env.example apps/api/.env
# Укажите WINDY_WEBCAMS_API_KEY в apps/api/.env
npm run dev
```

Сайт: http://localhost:5173. API: http://localhost:3001/api/health.
Без ключа погода работает, камеры показывают сообщение о настройке.
В Linux/macOS используйте `cp` вместо `Copy-Item`.

```sh
npm run typecheck
npm run build
npm test
npm start
```

После сборки `npm start` отдаёт API и фронтенд вместе на порту 3001 (или `PORT`).
Тесты запускаются после сборки и проверяют настоящий HTTP-сервер.

## Получение ключа

1. Откройте [Windy API Keys](https://api4.windy.com/keys), войдите или зарегистрируйтесь.
2. Создайте ключ **Webcams API**, выбрав подходящий тариф. Ключи Map Forecast и Point Forecast не подходят.
3. Активация может занять несколько минут. Проверьте ключ через **Authorize** в [документации](https://api4.windy.com/webcams/docs).
4. Локально добавьте `WINDY_WEBCAMS_API_KEY=ваш_ключ` в `apps/api/.env` и перезапустите API.
5. На Render добавьте ключ в **Environment → WINDY_WEBCAMS_API_KEY**, сохраните и дождитесь перезапуска.

Ключ используется только сервером. Не добавляйте его в `VITE_*`, исходники или GitHub Actions.
Open-Meteo для этого приложения отдельного ключа не требует.
Камеры могут показывать таймлапсы, запрещать встраивание или временно не работать;
используйте ссылку «Открыть источник» у выбранной камеры.
Для своего сценария проверьте [условия Windy](https://api4.windy.com/webcams/terms)
и [Open-Meteo](https://open-meteo.com/en/terms).

## Развёртывание на Render из GitHub

Render собирает обе части проекта и запускает NestJS, который обслуживает
`/api/*` и готовый фронтенд. Запросы идут на тот же домен, отдельный адрес API
для браузера и настройка GitHub Pages не требуются. Конфигурация — `render.yaml`.

### Создание сервиса

1. Войдите в [Render](https://dashboard.render.com/) через GitHub.
2. **New → Blueprint**: выберите `Oleg4311/skywindow`, ветку `main`.
3. Render прочитает `render.yaml`. Введите `WINDY_WEBCAMS_API_KEY`.
4. Оставьте `VITE_API_URL` пустым и `VITE_BASE_PATH=/`.
   `WEB_ORIGIN` задайте равным адресу сервиса, например `https://skywindow.onrender.com`.
5. Создайте сервис и дождитесь успешной сборки. Скопируйте HTTPS URL,
   например `https://skywindow-xxxx.onrender.com`.
6. Откройте `<URL>/api/health`: ожидается `{"ok":true}`.
   `<URL>/api/weather/krakow` возвращает погоду при доступном серверном Open-Meteo,
   `<URL>/api/cameras/krakow` — статус `ok` при рабочем ключе.

Откройте адрес сервиса: это и есть готовый сайт. Бесплатный сервис может засыпать;
после пробуждения обновите страницу или нажмите «Повторить».
Актуальные условия смотрите в [документации Render](https://render.com/docs/web-services).

### Обновление приложения

При включённом **Auto Deploy** Render пересобирает приложение после push в `main`.
Вручную: сервис → **Manual Deploy → Deploy latest commit**.
После изменения `VITE_*` нужна новая сборка, поскольку Vite подставляет их при сборке.

Workflow GitHub Pages оставлен как необязательный вариант отдельного размещения
фронтенда. Для текущего сайта его запускать не требуется.

### Если погода не загружается

Браузер сначала обращается к `/api/weather/:id`. Если серверный запрос не удался,
он получает тот же прогноз напрямую из публичного Open-Meteo без ключа.
Это помогает при ограничении общего IP хостинга. Если не работают оба пути,
интерфейс показывает ошибку и кнопку повторной загрузки.
Камеры по-прежнему запрашиваются сервером: ключ Windy не передаётся в браузер.

`/api/health` проверяет запуск приложения, но не доступность внешних сервисов.
При HTTP 503 на `/api/weather/:id` смотрите **Render → Logs**:
там записываются город, код ответа Open-Meteo и причина ошибки.
Open-Meteo [предупреждает](https://open-meteo.com/en/terms), что на общих IP Render
ограничение запросов может наступать раньше ожидаемого. Это возможная причина,
а не подтверждённый диагноз без серверных логов.

## Переменные и API

| Переменная | Где | Назначение |
| --- | --- | --- |
| `WINDY_WEBCAMS_API_KEY` | API | Секрет камер |
| `WEB_ORIGIN` | API | Допустимые origins через запятую |
| `PORT` | API | По умолчанию 3001, Render задаёт сам |
| `VITE_API_URL` | Сборка фронтенда | URL API, пусто для одного домена |
| `VITE_BASE_PATH` | Сборка фронтенда | `/skywindow/` для Pages, иначе `/` |

API: `GET /api/health`, `/api/cities`, `/api/weather/:id`, `/api/cameras/:id`.
Неизвестный город: 404; недоступная погода: 503.
Статусы камер: `ok`, `configuration_required`, `provider_error`.
При проблемах проверьте URL API, CORS origin, логи Render, тип ключа и квоту Windy.

## Ограничения

- Список городов задан в коде (в API и во фронтенде отдельно); произвольный город добавить из интерфейса нельзя.
- Кеш ответов хранится в памяти процесса и сбрасывается при перезапуске.
- На 01.12.2026 при проверке развёрнутого сайта `/api/weather/krakow` отвечал 503, а камеры — `ok`. В этом случае прогноз должен загружаться запасным путём из браузера (покрыто тестом; в браузере на сайте при этой проверке не открывалось).
- Автотесты подменяют Open-Meteo и Windy; компоненты интерфейса и браузерные сценарии ими не покрыты.

## English

Weather and webcam dashboard for 19 cities (October 2026): React + TypeScript + Vite front end and a NestJS API, deployed together on [Render](https://skywindow.onrender.com/) (the free instance may take a while to wake up). Run `npm ci`, copy `apps/api/.env.example` to `apps/api/.env`, then `npm run dev`; cameras need a Windy Webcams API key. Cities are hard-coded, the cache is in memory, tests stub the external services.
