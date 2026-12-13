<div align="center">

# Movies Explorer API

**REST API личных коллекций фильмов на Cloudflare Workers и Cloudflare D1.**

![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers-F38020?logo=cloudflare&logoColor=white)
![D1](https://img.shields.io/badge/Cloudflare-D1-F38020?logo=cloudflare&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)

[Открыть приложение](https://goldlexx.github.io/movies-explorer-frontend/) · [Frontend](https://github.com/goldlexx/movies-explorer-frontend)

</div>

## О проекте

Movies Explorer API обслуживает учётные записи и персональные коллекции фильмов. Каталог демонстрационных фильмов поставляется frontend-приложением отдельно; сервер отвечает за регистрацию, вход, профиль пользователя и сохранённые записи.

API развёрнут как Cloudflare Worker, а данные хранятся в D1. Пароли хешируются с PBKDF2 через Web Crypto, JWT подписывается алгоритмом HS256.

## Возможности

- Регистрация пользователя и вход по email/паролю.
- Выдача и проверка Bearer JWT.
- Получение и изменение профиля.
- Просмотр списка сохранённых фильмов.
- Добавление фильма в личную коллекцию.
- Удаление собственной записи.
- Проверка входных данных и владельца записи.
- SQL-миграции схемы базы данных.

## REST API

Базовый адрес production API:

`https://movies-explorer-api.rustik-yuldashev.workers.dev`

| Метод | Маршрут | Назначение |
| --- | --- | --- |
| `POST` | `/signup` | Создать пользователя |
| `POST` | `/signin` | Войти и получить JWT |
| `GET` | `/users/me` | Получить текущий профиль |
| `PATCH` | `/users/me` | Изменить имя и email |
| `GET` | `/movies` | Получить сохранённые фильмы |
| `POST` | `/movies` | Добавить фильм в коллекцию |
| `DELETE` | `/movies/:_id` | Удалить запись из коллекции |

Для защищённых маршрутов передавайте `Authorization: Bearer <JWT>`.

Пример запроса к локальному Worker:

```sh
curl -H "Authorization: Bearer $TOKEN" http://localhost:8787/movies
```

## Архитектура и данные

- [`app.js`](app.js) — обработка запросов и маршрутизация.
- [`migrations/`](migrations/) — SQL-миграции таблиц пользователей и фильмов.
- [`wrangler.jsonc`](wrangler.jsonc) — конфигурация Worker и binding D1.
- [`.dev.vars.example`](.dev.vars.example) — пример локального секрета.

Поле `movieId` связывает запись с фильмом в клиентском каталоге, а `_id` идентифицирует сохранённую запись в базе. Фотографии и постеры не загружаются в API.

## Локальная разработка

Требуется Node.js и npm.

```sh
npm ci
```

Создайте локальный файл `.dev.vars` на основе [`.dev.vars.example`](.dev.vars.example) и задайте `JWT_SECRET` длиной не менее 32 символов. Затем примените миграции и запустите Wrangler:

```sh
npm run db:migrate:local
npm run dev
```

Для production-окружения секрет задаётся через Cloudflare/Wrangler secret management. Не коммитьте `.dev.vars`, JWT или ключи.

## Миграции и публикация

Локальные миграции:

```sh
npm run db:migrate:local
```

Миграции production-базы:

```sh
npm run db:migrate:remote
```

Публикация Worker:

```sh
npm run deploy
```

Перед применением удалённых миграций убедитесь, что выбран правильный Cloudflare account и production database.

## Ограничения

В проекте нет отдельного скрипта `npm test`. Проверка API выполняется локальными запросами к Worker и отдельными сценариями клиента. Секреты и реальные пользовательские данные не должны попадать в Git.
