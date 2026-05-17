<div align="center">

# 🌊 MailWave

**Современная B2B/B2C-платформа для email-маркетинга — кампании, сегментация, A/B-тесты, автоматизация и аналитика в одном окне.**

[![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.15-A30000?style=for-the-badge&logo=django&logoColor=white)](https://www.django-rest-framework.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind](https://img.shields.io/badge/Tailwind-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Celery](https://img.shields.io/badge/Celery-5-37814A?style=for-the-badge&logo=celery&logoColor=white)](https://docs.celeryq.dev/)
[![SendGrid](https://img.shields.io/badge/SendGrid-SMTP-1A82E2?style=for-the-badge&logo=minutemailer&logoColor=white)](https://sendgrid.com/)
[![AWS S3](https://img.shields.io/badge/AWS-S3-FF9900?style=for-the-badge&logo=amazons3&logoColor=white)](https://aws.amazon.com/s3/)

[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Nginx](https://img.shields.io/badge/Nginx-Reverse_Proxy-009639?style=for-the-badge&logo=nginx&logoColor=white)](https://nginx.org/)
[![Sentry](https://img.shields.io/badge/Sentry-Monitoring-362D59?style=for-the-badge&logo=sentry&logoColor=white)](https://sentry.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

</div>

---

## Содержание

1. [О проекте](#1-о-проекте)
2. [Ключевые возможности](#2-ключевые-возможности)
3. [Технологический стек](#3-технологический-стек)
4. [Структура репозитория](#4-структура-репозитория)
5. [Архитектура и как это работает](#5-архитектура-и-как-это-работает)
6. [Доменная модель (крупными блоками)](#6-доменная-модель-крупными-блоками)
7. [Сервисы в Docker Compose](#7-сервисы-в-docker-compose)
8. [Быстрый старт (локально, Docker)](#8-быстрый-старт-локально-docker)
9. [Основные команды Makefile](#9-основные-команды-makefile)
10. [Ручной запуск frontend и backend](#10-ручной-запуск-frontend-и-backend)
11. [Конфигурация и переменные окружения](#11-конфигурация-и-переменные-окружения)
12. [API, очереди и интеграции](#12-api-очереди-и-интеграции)
13. [Мониторинг и эксплуатация](#13-мониторинг-и-эксплуатация)
14. [CI/CD](#14-cicd)
15. [Безопасность и доставляемость писем](#15-безопасность-и-доставляемость-писем)
16. [Роли компонентов в продакшене](#16-роли-компонентов-в-продакшене)
17. [Лицензия](#17-лицензия)
18. [Поддержка](#18-поддержка)

---

## 1. О проекте

**MailWave** — это **продуктовая SaaS-платформа email-маркетинга** для бизнеса: подписные базы, сегментация, конструктор кампаний, A/B-тестирование, автоматизированные сценарии (drip-цепочки), сквозная аналитика открытий/кликов/отписок и центр предпочтений подписчиков — всё в одном окне. Система рассчитана на маркетологов (веб-интерфейс), команды роста (workspace + roles) и интеграторов (REST API + webhooks), с возможностью эксплуатации в Docker — от локальной разработки до production.

### Что это за тип системы

По архитектуре MailWave — **многосервисная распределённая платформа** (не монолит «в одном процессе»):

| Аспект | Описание |
|---|---|
| **Продукт** | B2B/B2C сервис email-маркетинга с кампаниями, сегментацией, автоматизацией и аналитикой |
| **Архитектура** | Многосервисная: Django REST API, React SPA, Celery workers/beat, Nginx edge |
| **Хранилище** | PostgreSQL (метаданные, события) + Redis (кэш, брокер, rate-limit) + S3/MinIO (медиа, вложения) |
| **Доставка** | SMTP-провайдер (SendGrid/Mailgun/Amazon SES) + асинхронная очередь рассылок |
| **Трекинг** | Pixel-трекинг открытий, проксирование кликов, обработка bounce/unsubscribe |
| **Деплой** | Docker Compose (dev/staging), готовность к Kubernetes (production) |

### Для кого

- 📈 **Маркетологи и growth-команды** — собрать список, сегментировать, запустить кампанию, измерить
- 🤝 **B2B-команды** — multi-tenant workspace, роли, лимиты, аудит
- 🔌 **Разработчики и интеграторы** — REST API, JWT, webhooks, импорт CSV
- 🏢 **Self-hosted-энтузиасты** — личная замена Mailchimp/SendinBlue под вашим контролем

---

## 2. Ключевые возможности

### 📨 Кампании
- Визуальный конструктор email-кампаний с drag-and-drop
- Планировщик отправки (immediate / scheduled / timezone-aware)
- A/B-тестирование тем, контента, времени отправки
- Поддержка HTML + plain-text, автоматическая инлайнизация CSS (`premailer`)

### 👥 Контакты и сегменты
- Импорт CSV/XLSX (`django-import-export`)
- Списки рассылки, теги, кастомные поля
- **Динамическая сегментация** по правилам (поведение, гео, активность)
- Управление подписками / двойной opt-in / preference center

### 🤖 Автоматизация
- Drip-цепочки и триггерные сценарии (welcome, re-engagement, abandoned cart)
- Условные ветвления, задержки, действия
- Активация по событию, дате, сегменту

### 📊 Аналитика
- Метрики в реальном времени: opens, clicks, CTR, bounces, unsubscribes
- Дашборд engagement с графиками (`Recharts`)
- Per-campaign отчёты с heatmap кликов
- Экспорт сырых событий

### 🎨 Шаблоны
- Галерея готовых шаблонов
- Кастомные пользовательские шаблоны
- Переменные подстановки (`{{ first_name }}`, merge-tags)

### 🛡️ Доставляемость и безопасность
- Pixel-трекинг открытий и redirect-трекинг кликов
- Обработка bounce / complaint / unsubscribe
- Rate-limiting на уровне приложения (per-second / per-day)
- JWT-аутентификация + защита полей (`FIELD_ENCRYPTION_KEY`)

---

## 3. Технологический стек

### Backend
| Технология | Версия | Назначение |
|---|---|---|
| Python | 3.12+ | Основной язык |
| Django | 5.1 | Web-фреймворк |
| Django REST Framework | 3.15 | REST API |
| SimpleJWT | 5.4 | JWT-аутентификация |
| Celery | 5.4 | Асинхронные задачи и расписания |
| django-celery-beat | 2.7 | Хранение расписаний в БД |
| django-redis | 5.4 | Redis-кэш |
| django-storages + boto3 | 1.14 / 1.36 | Хранение медиа в S3 |
| Pillow | 11.0 | Обработка изображений |
| premailer / html2text | 3.10 / 2024 | Инлайн CSS, HTML→text |
| gunicorn | 23.0 | WSGI-сервер |
| sentry-sdk | 2.19 | Мониторинг ошибок |
| whitenoise | 6.8 | Статика в проде |

### Frontend
| Технология | Версия | Назначение |
|---|---|---|
| React | 19 | UI-фреймворк |
| TypeScript | 5.7 | Типизация |
| Vite | 6 | Сборщик / dev-сервер |
| Redux Toolkit | 2.5 | Глобальное состояние |
| React Router | 7 | Маршрутизация |
| TailwindCSS | 3.4 | Стили |
| Recharts | 2.15 | Графики аналитики |
| react-beautiful-dnd | 13 | Drag-and-drop конструктор |
| axios | 1.7 | HTTP-клиент |
| react-hot-toast | 2.5 | Уведомления |

### Инфраструктура
| Технология | Версия | Назначение |
|---|---|---|
| PostgreSQL | 16-alpine | Метаданные, события трекинга |
| Redis | 7-alpine | Кэш, Celery broker, rate-limit |
| Nginx | 1.25-alpine | Reverse proxy, статика, SSL |
| Docker | 24+ | Контейнеризация |
| Docker Compose | 3.9 | Оркестрация локально |

---

## 4. Структура репозитория

```
MailWave/
├── backend/                       # Django REST API
│   ├── apps/                      # Доменные приложения
│   │   ├── accounts/              # Пользователи, организации, JWT
│   │   ├── contacts/              # Контакты, списки, сегменты
│   │   ├── campaigns/             # Кампании, A/B-тесты, расписания
│   │   ├── email_templates/       # Email-шаблоны, merge-tags
│   │   ├── automation/            # Drip-цепочки, триггеры
│   │   └── analytics/             # Трекинг, метрики, дашборды
│   ├── config/                    # Settings, URLs, Celery
│   │   ├── settings/              # base / dev / production
│   │   ├── celery.py              # Конфигурация Celery
│   │   ├── urls.py                # Корневой роутер
│   │   └── wsgi.py                # WSGI-приложение
│   ├── middleware/                # Кастомные middleware
│   ├── utils/                     # Общие утилиты
│   ├── tests/                     # Тесты
│   ├── requirements.txt
│   ├── Dockerfile
│   └── manage.py
│
├── frontend/                      # React + TypeScript SPA
│   ├── public/
│   ├── src/
│   │   ├── api/                   # Axios-клиенты для REST API
│   │   ├── components/            # Переиспользуемые UI-компоненты
│   │   ├── pages/                 # Страницы (Dashboard, Campaigns, ...)
│   │   ├── store/                 # Redux Toolkit slices
│   │   ├── hooks/                 # Кастомные React-хуки
│   │   ├── types/                 # TypeScript-типы
│   │   ├── utils/                 # Хелперы
│   │   ├── styles/                # Global styles
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   ├── package.json
│   └── Dockerfile
│
├── nginx/                         # Конфигурация edge-прокси
│   └── nginx.conf
│
├── docker-compose.yml             # Описание всех сервисов
├── .env.example                   # Шаблон переменных окружения
└── README.md
```

---

## 5. Архитектура и как это работает

MailWave построен по принципу **«edge → app → workers → storage»** с асинхронной обработкой тяжёлых операций (рассылка, трекинг) через очередь.

```
                     ┌──────────────────────────────────────────────┐
                     │                Пользователь                  │
                     │       (браузер / получатель письма)          │
                     └───────────────┬──────────────────────────────┘
                                     │  HTTPS / pixel-tracking
                                     ▼
                     ┌──────────────────────────────────────────────┐
                     │            🟩 Nginx (edge proxy)             │
                     │   SSL · static · /api → backend · /ws        │
                     └────────┬─────────────────────┬───────────────┘
                              │                     │
                  React SPA   │                     │   REST API
                  (статика)   ▼                     ▼
                   ┌─────────────────┐   ┌────────────────────────┐
                   │  ⚛️ Frontend     │   │  🐍 Django + DRF        │
                   │  React 19 + TS  │◄──┤  JWT · DRF · Channels  │
                   │  Vite build     │   └────────┬───────────────┘
                   └─────────────────┘            │
                                                  │ enqueue
                                                  ▼
                                       ┌────────────────────────┐
                                       │ 🟥 Redis (broker+cache) │
                                       └────────┬───────────────┘
                                                │ tasks
                                                ▼
                                       ┌────────────────────────┐
                                       │  🌿 Celery Worker(s)    │
                                       │  + Celery Beat         │
                                       │  send / track / digest │
                                       └────┬─────────────┬─────┘
                                            │             │
                                            ▼             ▼
                                  ┌──────────────┐ ┌────────────────┐
                                  │ 🐘 PostgreSQL│ │ ☁️ S3 / MinIO  │
                                  │  метаданные  │ │ медиа, экспорты│
                                  └──────────────┘ └────────────────┘
                                            │
                                            ▼
                                  ┌────────────────────────┐
                                  │ 📮 SMTP / SendGrid API │
                                  │     доставка писем     │
                                  └────────────────────────┘
```

### Поток жизни кампании

1. **Создание** — маркетолог собирает шаблон в визуальном конструкторе, выбирает сегмент.
2. **Планирование** — кампания сохраняется в PostgreSQL со статусом `scheduled`.
3. **Запуск** — Celery Beat (или ручная команда) ставит задачу `send_campaign` в Redis.
4. **Рассылка** — Celery worker генерирует персонализированные письма (`{{ merge-tags }}`), инлайнит CSS, разбивает на батчи, соблюдает rate-limit, отправляет через SMTP.
5. **Доставка** — провайдер шлёт письмо получателю, в HTML вшит трекинг-пиксель и проксированные ссылки.
6. **Трекинг** — открытие/клик/отписка → endpoint `/api/analytics/track/...` → событие в PostgreSQL.
7. **Аналитика** — дашборд агрегирует события и показывает CTR, opens, bounces в real-time.

---

## 6. Доменная модель (крупными блоками)

| Блок | Сущности | Ответственность |
|---|---|---|
| **accounts** | `User`, `Organization`, `Membership`, `Role` | Multi-tenant, JWT-аутентификация, ролевая модель |
| **contacts** | `Contact`, `ContactList`, `Segment`, `Subscription`, `CustomField` | Базы подписчиков, сегментация, opt-in/opt-out |
| **email_templates** | `Template`, `TemplateVersion`, `MergeTag` | Шаблоны писем, версионирование, переменные |
| **campaigns** | `Campaign`, `CampaignVariant`, `Schedule`, `DeliveryBatch` | Кампании, A/B-варианты, расписания, батчи доставки |
| **automation** | `Sequence`, `Step`, `Trigger`, `Condition`, `Enrollment` | Drip-сценарии, триггеры, условные ветвления |
| **analytics** | `OpenEvent`, `ClickEvent`, `BounceEvent`, `UnsubscribeEvent`, `Aggregate` | Сырые события + предагрегированные метрики |

> Каждый блок — отдельное Django-приложение в `backend/apps/`, со своей моделью, сериализаторами, viewset'ами и задачами Celery.

---

## 7. Сервисы в Docker Compose

| Сервис | Образ | Порт | Назначение |
|---|---|---|---|
| **db** | `postgres:16-alpine` | `5432` | Основная БД, метаданные и события |
| **redis** | `redis:7-alpine` | `6379` | Кэш + Celery broker + rate-limit |
| **backend** | `./backend` (Django) | `8000` | REST API (gunicorn, 4 worker × 2 threads) |
| **celery_worker** | `./backend` (Celery) | — | Воркер очередей (concurrency=4) |
| **celery_beat** | `./backend` (Beat) | — | Планировщик периодических задач (`DatabaseScheduler`) |
| **frontend** | `./frontend` (Vite build) | — | Сборка SPA в `frontend_build` volume |
| **nginx** | `nginx:1.25-alpine` | `80`, `443` | Edge: статика, SSL, проксирование `/api`, `/admin`, `/ws` |

### Volumes

| Volume | Назначение |
|---|---|
| `postgres_data` | Данные PostgreSQL |
| `redis_data` | AOF/RDB Redis |
| `static_volume` | Django collectstatic |
| `media_volume` | Загружаемая медиа |
| `frontend_build` | Артефакты сборки React |

### Healthchecks

`db` и `redis` имеют `healthcheck`; `backend`, `celery_worker`, `celery_beat` стартуют только после `service_healthy`.

---

## 8. Быстрый старт (локально, Docker)

### Требования

- **Docker** 24+ и **Docker Compose** v2
- **Git**
- 4 ГБ свободной RAM, 2 ГБ диска

### Шаги

```bash
# 1. Клонировать репозиторий
git clone https://github.com/NodirOdilov/MailWave.git
cd MailWave

# 2. Создать .env из примера
cp .env.example .env

# 3. Открыть .env и заполнить минимум:
#    - DJANGO_SECRET_KEY      (любая длинная случайная строка)
#    - DB_PASSWORD             (пароль PostgreSQL)
#    - EMAIL_HOST_PASSWORD     (API-ключ SendGrid/Mailgun)
#    - FIELD_ENCRYPTION_KEY    (32 байта для шифрования полей)

# 4. Поднять весь стек
docker compose up --build -d

# 5. Применить миграции
docker compose exec backend python manage.py migrate

# 6. Создать суперпользователя
docker compose exec backend python manage.py createsuperuser

# 7. (опционально) Загрузить демо-данные
docker compose exec backend python manage.py loaddata demo
```

### Доступ к сервисам

| Сервис | URL |
|---|---|
| 🌐 Веб-интерфейс | http://localhost |
| 🔌 REST API | http://localhost/api/ |
| 📚 API Docs (Swagger) | http://localhost/api/docs/ |
| 🛠️ Django Admin | http://localhost/admin/ |
| 🐘 PostgreSQL | `localhost:5432` |
| 🟥 Redis | `localhost:6379` |

---

## 9. Основные команды Makefile

> Подсказка: если `Makefile` ещё не добавлен в репозиторий — используйте эквивалентные `docker compose ...` команды из шага «Быстрый старт».

| Команда | Действие |
|---|---|
| `make up` | Поднять весь стек в фоне |
| `make down` | Остановить и удалить контейнеры |
| `make build` | Пересобрать образы |
| `make logs` | Хвост логов всех сервисов |
| `make migrate` | Применить миграции Django |
| `make makemigrations` | Сгенерировать новые миграции |
| `make superuser` | Создать суперпользователя |
| `make shell` | Открыть Django shell |
| `make psql` | Подключиться к PostgreSQL |
| `make redis-cli` | Подключиться к Redis |
| `make worker` | Запустить Celery worker локально |
| `make beat` | Запустить Celery beat локально |
| `make test` | Прогнать тесты backend |
| `make lint` | Линтеры backend + frontend |
| `make front` | `npm run dev` для frontend |
| `make clean` | Удалить volumes и кэш |

---

## 10. Ручной запуск frontend и backend

Полезно для разработки без Docker — горячая перезагрузка, дебаггер, профилирование.

### Backend (Django + DRF)

```bash
cd backend

# Виртуальное окружение
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Зависимости
pip install -r requirements.txt

# Локальный PostgreSQL и Redis должны быть запущены
# (или поднимите только их через docker compose)
docker compose up -d db redis

# Миграции и сервер
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 0.0.0.0:8000
```

### Celery (асинхронные задачи)

В отдельных терминалах:

```bash
# Worker
celery -A config worker -l info --concurrency=4

# Beat (планировщик)
celery -A config beat -l info --scheduler django_celery_beat.schedulers:DatabaseScheduler
```

### Frontend (React + Vite)

```bash
cd frontend

# Установить зависимости
npm install

# Dev-сервер с HMR
npm run dev          # http://localhost:5173

# Production-сборка
npm run build
npm run preview
```

---

## 11. Конфигурация и переменные окружения

Все переменные — в `.env` (см. `.env.example`).

### Django
| Переменная | Описание |
|---|---|
| `DJANGO_SECRET_KEY` | Секретный ключ Django (≥ 50 символов) |
| `DJANGO_DEBUG` | `True` для dev, `False` для prod |
| `DJANGO_ALLOWED_HOSTS` | Список разрешённых хостов через запятую |
| `DJANGO_SETTINGS_MODULE` | `config.settings.production` |

### База данных
| Переменная | Описание |
|---|---|
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` | Креды PostgreSQL |
| `DB_HOST` / `DB_PORT` | По умолчанию `db:5432` в Docker |

### Redis / Celery
| Переменная | Описание |
|---|---|
| `REDIS_URL` | Кэш (`redis://redis:6379/0`) |
| `CELERY_BROKER_URL` | Брокер задач (`/1`) |
| `CELERY_RESULT_BACKEND` | Хранение результатов (`/2`) |

### Email-доставка
| Переменная | Описание |
|---|---|
| `EMAIL_BACKEND` | Бэкенд (SMTP по умолчанию) |
| `EMAIL_HOST` / `EMAIL_PORT` | SMTP-провайдер (SendGrid: `smtp.sendgrid.net:587`) |
| `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD` | Креды SMTP |
| `DEFAULT_FROM_EMAIL` / `DEFAULT_FROM_NAME` | Отправитель по умолчанию |
| `SENDGRID_API_KEY` | API-ключ для расширенных функций |

### S3-хранилище (опционально)
| Переменная | Описание |
|---|---|
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | Креды AWS |
| `AWS_STORAGE_BUCKET_NAME` | Имя бакета |
| `AWS_S3_REGION_NAME` | Регион (например, `us-east-1`) |

### Безопасность
| Переменная | Описание |
|---|---|
| `JWT_ACCESS_TOKEN_LIFETIME_MINUTES` | TTL access-токена (по умолч. 60) |
| `JWT_REFRESH_TOKEN_LIFETIME_DAYS` | TTL refresh-токена (по умолч. 7) |
| `FIELD_ENCRYPTION_KEY` | 32-байтный ключ шифрования чувствительных полей |
| `CORS_ALLOWED_ORIGINS` | Список разрешённых origin'ов |

### Frontend
| Переменная | Описание |
|---|---|
| `REACT_APP_API_URL` | URL backend API |
| `REACT_APP_WS_URL` | URL WebSocket |

### Трекинг и rate-limit
| Переменная | Описание |
|---|---|
| `TRACKING_DOMAIN` | Кастомный домен для трекинга |
| `TRACKING_PIXEL_URL` | URL pixel-трекинга открытий |
| `CLICK_TRACKING_URL` | URL для проксирования кликов |
| `EMAIL_RATE_LIMIT_PER_SECOND` | Лимит писем в секунду (100) |
| `EMAIL_RATE_LIMIT_PER_DAY` | Дневной лимит (100 000) |

---

## 12. API, очереди и интеграции

### Аутентификация (JWT)

| Метод | Endpoint | Описание |
|---|---|---|
| `POST` | `/api/auth/register/` | Регистрация |
| `POST` | `/api/auth/login/` | Получить access + refresh токены |
| `POST` | `/api/auth/refresh/` | Обновить access-токен |
| `GET` | `/api/auth/me/` | Профиль текущего пользователя |

### Контакты и сегменты

| Метод | Endpoint | Описание |
|---|---|---|
| `GET/POST` | `/api/contacts/` | Список / создание контактов |
| `GET/POST` | `/api/contacts/lists/` | Списки рассылки |
| `GET/POST` | `/api/contacts/segments/` | Сегменты (rule-based) |
| `POST` | `/api/contacts/import/` | Импорт CSV/XLSX |

### Кампании

| Метод | Endpoint | Описание |
|---|---|---|
| `GET/POST` | `/api/campaigns/` | Список / создание |
| `POST` | `/api/campaigns/{id}/send/` | Немедленная отправка |
| `POST` | `/api/campaigns/{id}/schedule/` | Запланировать |
| `GET` | `/api/campaigns/{id}/stats/` | Статистика по кампании |

### Шаблоны и автоматизация

| Метод | Endpoint | Описание |
|---|---|---|
| `GET/POST` | `/api/templates/` | Шаблоны писем |
| `GET/POST` | `/api/automation/sequences/` | Drip-цепочки |
| `POST` | `/api/automation/sequences/{id}/activate/` | Активировать сценарий |

### Аналитика и трекинг

| Метод | Endpoint | Описание |
|---|---|---|
| `GET` | `/api/analytics/dashboard/` | Общий дашборд |
| `GET` | `/api/analytics/campaigns/{id}/` | Метрики кампании |
| `GET` | `/api/analytics/engagement/` | Engagement-отчёт |
| `GET` | `/api/analytics/track/open/...` | Pixel открытий (1×1 gif) |
| `GET` | `/api/analytics/track/click/...` | Проксирование клика |

### Очереди Celery

| Задача | Тип | Описание |
|---|---|---|
| `send_campaign` | on-demand | Разворачивает кампанию в батчи и шлёт |
| `send_email_batch` | child | Отправка батча через SMTP |
| `process_bounce_webhook` | webhook | Обработка bounce от провайдера |
| `aggregate_daily_stats` | periodic | Ночная агрегация метрик |
| `run_automation_step` | scheduled | Шаги drip-цепочек |
| `cleanup_old_events` | periodic | Чистка сырых событий старше 90 дней |

### Внешние интеграции

- **SendGrid / Mailgun / Amazon SES** — SMTP-доставка + webhooks
- **AWS S3 / MinIO** — медиа-файлы и экспорт отчётов
- **Sentry** — мониторинг ошибок
- **Webhooks** — исходящие события для CRM-интеграций

---

## 13. Мониторинг и эксплуатация

### Логи

```bash
# Все сервисы
docker compose logs -f

# Конкретный
docker compose logs -f backend
docker compose logs -f celery_worker
```

### Метрики

- **Sentry** — ошибки backend + frontend (через `sentry-sdk`)
- **Django Admin** → Celery Results — статус последних задач
- **Django Admin** → Celery Beat — управление расписаниями
- **`/api/health/`** — liveness/readiness-эндпоинт для k8s

### Резервное копирование

```bash
# Дамп PostgreSQL
docker compose exec db pg_dump -U mailwave mailwave > backup_$(date +%F).sql

# Восстановление
cat backup.sql | docker compose exec -T db psql -U mailwave mailwave
```

### Масштабирование

- **Celery workers** — увеличиваем `--concurrency` или поднимаем дополнительные сервисы
- **Backend** — gunicorn `--workers` × `--threads`, далее — горизонтально за Nginx
- **PostgreSQL** — read-replica для аналитики
- **Redis** — Sentinel/Cluster при росте нагрузки

---

## 14. CI/CD

Рекомендуемый pipeline (GitHub Actions / GitLab CI):

```
┌──────────┐   ┌───────────┐   ┌────────────┐   ┌─────────┐   ┌──────────┐
│  Lint    │ → │   Test    │ → │   Build    │ → │  Push   │ → │  Deploy  │
│ ruff/eslint │ │ pytest/jest │ │ docker img │ │ registry │ │  k8s/swarm│
└──────────┘   └───────────┘   └────────────┘   └─────────┘   └──────────┘
```

- **Lint**: `ruff`, `black`, `mypy` (backend); `eslint`, `tsc` (frontend)
- **Test**: `pytest` + coverage; `vitest`
- **Build**: multi-stage Docker для backend и frontend
- **Push**: GitHub Container Registry / Docker Hub / ECR
- **Deploy**: `kubectl set image` / `docker stack deploy` / Argo CD

---

## 15. Безопасность и доставляемость писем

### Безопасность приложения

- **JWT** с коротким TTL access-токена и refresh-rotation
- **Шифрование полей** через `FIELD_ENCRYPTION_KEY` (API-ключи, секреты подписчиков)
- **CORS** — белый список origin'ов через `CORS_ALLOWED_ORIGINS`
- **Rate-limit** на уровне DRF (anti-bruteforce auth)
- **HTTPS-only** в production (Nginx + Let's Encrypt / ACM)
- **HSTS, CSP, X-Frame-Options** — настроены в `nginx.conf`
- **Sentry** для отлова ошибок и регрессий

### Доставляемость email (deliverability)

| Практика | Что делает MailWave |
|---|---|
| **SPF / DKIM / DMARC** | Документация по настройке записей у регистратора |
| **Custom tracking domain** | Через `TRACKING_DOMAIN` — улучшает SPF-выравнивание |
| **List-Unsubscribe header** | Автоматически добавляется в исходящие письма |
| **Rate-limiting** | Постепенный «прогрев» IP, защита от спам-фильтров |
| **Bounce-handling** | Hard-bounce → автоматическая отписка |
| **Double opt-in** | Опционально для новых подписчиков |
| **CSS inlining** | Через `premailer` — корректное отображение в Outlook/Gmail |
| **Plain-text fallback** | Через `html2text` — повышает доставляемость |

---

## 16. Роли компонентов в продакшене

| Компонент | Роль |
|---|---|
| **Nginx** | TLS-терминация, статика, проксирование `/api` → backend, `/ws` → channels, gzip, rate-limit |
| **Frontend (React SPA)** | Только статика, обслуживается Nginx из `frontend_build` volume |
| **Backend (Django + gunicorn)** | Синхронный REST API, аутентификация, бизнес-логика, постановка задач в Celery |
| **Celery worker** | Тяжёлая асинхронная работа: рассылка, генерация писем, обработка webhook'ов |
| **Celery beat** | Периодические задачи: drip-шаги, агрегация статистики, чистка событий |
| **PostgreSQL** | Single source of truth для метаданных + событий трекинга |
| **Redis** | Кэш Django, брокер Celery, хранение rate-limit-счётчиков |
| **S3 / MinIO** | Медиа-файлы (картинки в шаблонах), экспорты CSV |
| **SMTP-провайдер** | Финальная доставка писем получателю |
| **Sentry** | Централизованный мониторинг ошибок и performance |

---

## 17. Лицензия

Проект распространяется по лицензии **MIT** — свободно используйте, изменяйте и распространяйте, в том числе в коммерческих целях. Подробнее см. файл [LICENSE](LICENSE).

---

## 18. Поддержка

- 🐛 **Баги и предложения** — [GitHub Issues](https://github.com/NodirOdilov/MailWave/issues)
- 💬 **Обсуждения** — [GitHub Discussions](https://github.com/NodirOdilov/MailWave/discussions)
- 📧 **Контакт автора** — через профиль [@NodirOdilov](https://github.com/NodirOdilov)
- ⭐ **Поставьте звезду**, если проект оказался полезен — это лучшая мотивация развивать его дальше

---

<div align="center">

**MailWave** — email-маркетинг под вашим контролем.
Сделано с ❤️ и ☕.

</div>
