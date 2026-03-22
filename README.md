Подробная структура папок по разработчикам (в рамках client/features)

client/src/features/
├── auth/                  # разработчик A
│   ├── components/
│   │   ├── LoginPage.tsx
│   │   ├── LoginButtons.tsx
│   │   ├── Profile.tsx
│   │   └── AdminPanel.tsx
│   ├── hooks/
│   │   └── useAuth.ts
│   ├── services/
│   │   └── authApi.ts      # вызовы API для логина, профиля, админки
│   ├── store/
│   │   └── authSlice.ts
│   ├── types/
│   │   └── index.ts
│   └── index.ts
├── sites/                  # разработчик B
│   ├── components/
│   │   ├── SiteCard.tsx
│   │   ├── SiteList.tsx
│   │   ├── CreateSiteModal.tsx
│   │   ├── GenerateSiteForm.tsx
│   │   └── SubscriptionPlans.tsx
│   ├── hooks/
│   │   ├── useSites.ts
│   │   └── useSubscription.ts
│   ├── services/
│   │   ├── sitesApi.ts
│   │   └── subscriptionApi.ts
│   ├── store/
│   │   ├── sitesSlice.ts
│   │   └── subscriptionSlice.ts
│   ├── types/
│   │   └── index.ts
│   └── index.ts
└── editor/                # разработчик C
    ├── components/
    │   ├── EditorPage.tsx
    │   ├── IframePreview.tsx
    │   ├── Sidebar.tsx
    │   ├── PropertyEditor.tsx
    │   ├── DomainManager.tsx
    │   └── PublishButton.tsx
    ├── hooks/
    │   ├── useEditor.ts
    │   └── useDomains.ts
    ├── services/
    │   ├── editorApi.ts
    │   └── domainsApi.ts
    ├── store/
    │   ├── editorSlice.ts
    │   └── domainsSlice.ts
    ├── types/
    │   └── index.ts
    └── index.ts

Маршруты клиент-сервер
Клиентские маршруты (React Router)
Путь	Компонент	Описание
/	Перенаправление на /dashboard или /login	
/login	LoginPage	Страница входа через SSO
/dashboard	DashboardPage (комбинирует профиль и список сайтов)	Главная после входа
/sites/:siteId	EditorPage	Редактор сайта (режим редактирования)
/preview/:siteId	PreviewPage (iframe)	Предварительный просмотр (без редактора)
/admin	AdminPanel	Панель администратора
/subscription	SubscriptionPlans	Страница тарифов и оплаты
API маршруты (сервер)
Базовый URL: /api/v1
Аутентификация (разработчик A)
Метод	Путь	Описание
GET	/auth/google	Редирект на Google OAuth
GET	/auth/google/callback	Callback после Google
GET	/auth/github	Редирект на GitHub OAuth
GET	/auth/github/callback	Callback после GitHub
GET	/auth/me	Получить текущего пользователя (JWT)
POST	/auth/logout	Выход (удаление токена)
GET	/admin/users	Получить всех пользователей (только админ)
Управление сайтами (разработчик B)
Метод	Путь	Описание
GET	/sites	Получить список сайтов текущего пользователя
POST	/sites	Создать пустой сайт (только название)
GET	/sites/:id	Получить детали сайта
DELETE	/sites/:id	Удалить сайт
POST	/sites/generate	Генерация сайта по описанию
GET	/sites/:id/pages	Получить страницы и компоненты (для рендерера/редактора)
Подписки (разработчик B)
Метод	Путь	Описание
POST	/subscriptions/create-checkout	Создать сессию Stripe Checkout
POST	/subscriptions/webhook	Webhook Stripe
GET	/subscriptions/status	Получить статус подписки пользователя
Редактор (разработчик C)
Метод	Путь	Описание
GET	/editor-data/:siteId	Получить структуру компонентов для редактора
PATCH	/components/:componentId	Обновить компонент (content, styles)
POST	/sites/:siteId/publish	Опубликовать сайт (изменить статус)
Домены (разработчик C)
Метод	Путь	Описание
GET	/sites/:siteId/domains	Получить список доменов сайта
POST	/sites/:siteId/domains	Привязать домен (проверка CNAME)
DELETE	/sites/:siteId/domains/:domainId	Удалить домен
Рендерер (отдельный сервис, может быть на поддомене renderer.platform.com)
Метод	Путь	Описание
GET	/preview/:siteId	Отдать HTML страницы (режим просмотра)
GET	/edit/:siteId	Отдать HTML страницы с включённым редактором (iframe)
________________________________________
Пояснения к структуре
1.	Разделение по фичам в client/src/features позволяет каждому разработчику работать независимо над своей вертикалью, но при этом использовать общие компоненты из components/ и hooks/.
2.	API клиенты (например, authApi.ts) используют единый инстанс axios, который автоматически добавляет JWT токен.
3.	Серверные контроллеры и сервисы также логически разделены, но могут пересекаться (например, siteService используется и в генерации, и в редакторе). Разработчики согласовывают интерфейсы сервисов.
4.	Рендерер вынесен в отдельный сервис, чтобы можно было масштабировать его независимо. Он общается с основной БД (читает данные) и может иметь собственную кэширующую логику. В рамках MVP он может быть простым Express приложением с SSR на React (или просто динамическая генерация HTML через шаблонизатор).
5.	Модели БД создаются командой совместно, но каждый разработчик может добавлять поля в рамках своих задач (например, разработчик B добавляет freeGenerationsUsed в User, разработчик C добавляет поля для компонентов).
6.	Маршруты сгруппированы по ресурсам, но файлы маршрутов могут импортировать контроллеры, которые в свою очередь используют сервисы. Контроллеры могут быть разделены по фичам, но для простоты перечислены все в одной папке.
7.	CI/CD и docker-compose.yml обеспечивают совместную разработку и деплой.
Такая структура позволяет каждому разработчику видеть полный цикл своих фич, работать параллельно, а интеграция происходит на уровне API контрактов и общих моделей.

