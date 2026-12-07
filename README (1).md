# 🏔️ Nomad Trails Kyrgyzstan: API Docs (OpenAPI / Swagger)

Документация API для сайта **Nomad Trails**: индивидуальные путешествия по Кыргызстану (Issyk-Kul, Ala-Archa, Sary-Chelek, Song-Kul).

Репозиторий содержит:

| Файл | Описание |
|------|----------|
| `nomad-trails-openapi.yaml` | Спецификация OpenAPI 3.0.3 |
| `nomad-trails-swagger.html` | Автономная страница с интерактивной документацией и встроенным mock-сервером |

> ⚠️ Спецификация составлена по функциональности лендинга (каталог мест, подбор путешествия, форма заявки, админ-панель). Если у проекта есть реальный бэкенд, сверьте пути и поля с ним.

---

## Быстрый старт

### Вариант 1. Открыть HTML-файл

Скачайте `nomad-trails-swagger.html` и откройте в браузере. Установка не нужна.

Кнопка **Execute** работает с mock-сервером внутри страницы. Данные хранятся в памяти и сбрасываются при обновлении.

### Вариант 2. Swagger Editor (онлайн)

1. Откройте [editor.swagger.io](https://editor.swagger.io)
2. **File → Import file** → `nomad-trails-openapi.yaml`

### Вариант 3. Docker

```bash
docker run -p 8080:8080 \
  -e SWAGGER_JSON=/spec/nomad-trails-openapi.yaml \
  -v "$(pwd)":/spec \
  swaggerapi/swagger-ui
```

Откройте http://localhost:8080

### Вариант 4. Node.js

```bash
npx swagger-ui-watcher nomad-trails-openapi.yaml
```

### Вариант 5. Встроить в Express

```bash
npm install swagger-ui-express yamljs
```

```js
const express = require('express');
const swaggerUi = require('swagger-ui-express');
const YAML = require('yamljs');

const app = express();
app.use('/docs', swaggerUi.serve, swaggerUi.setup(YAML.load('./nomad-trails-openapi.yaml')));
app.listen(3000);
```

Документация будет доступна на http://localhost:3000/docs

---

## Эндпоинты

### Public

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/destinations` | Список направлений (фильтр `category`: `lakes`, `trails`, `culture`) |
| GET | `/destinations/{id}` | Направление по ID |
| POST | `/planner/suggestions` | Подбор путешествия по длительности (`3`, `5`, `7+`) и интересу |
| POST | `/enquiries` | Отправка заявки |
| GET | `/photo-credits` | Авторы фотографий и лицензии |
| GET | `/pages/privacy` | Политика конфиденциальности |

Во всех публичных методах доступен параметр `lang`: `en`, `ky`, `ru`.

### Admin 🔒 (Bearer JWT)

| Метод | Путь | Описание |
|-------|------|----------|
| POST | `/admin/login` | Получение токена |
| GET | `/admin/enquiries` | Список заявок (`status`, `page`, `limit`) |
| GET / PATCH / DELETE | `/admin/enquiries/{id}` | Просмотр, смена статуса, удаление заявки |
| POST | `/admin/destinations` | Создать направление |
| PUT / DELETE | `/admin/destinations/{id}` | Обновить или удалить направление |

Статусы заявки: `new`, `in_progress`, `confirmed`, `closed`.

### Пример запроса

```bash
curl -X POST https://<your-host>/api/enquiries \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Anna",
    "contactMethod": "telegram",
    "contact": "@anna_travel",
    "preferredDate": "2027-07-15",
    "travellers": 2,
    "message": "Хотим увидеть Song-Kul и пожить в юрте.",
    "consent": true
  }'
```

---

## Как это работает

1. **Спецификация.** YAML-файл описывает все пути, параметры и схемы.
2. **Просмотрщик.** В `nomad-trails-swagger.html` спецификация встроена как JSON. JavaScript строит карточки эндпоинтов, раскрывает `$ref`, генерирует примеры тел запросов и выводит раздел Schemas.
3. **Mock-сервер.** Функция `mock()` в HTML-файле подменяет настоящий бэкенд. Она возвращает коды ответа и данные, проверяет поля (например, `consent: true`) и требует токен для `/admin/*`.

### Тестовые данные mock-сервера

- Админ-логин: `POST /admin/login` с `"password": "admin"`
- Токен подставится в поле **Authorize** автоматически.

### Подключение к реальному API

В `nomad-trails-swagger.html` замените вызов `mock(...)` на `fetch(baseUrl + path + query, { method, headers, body })`. На сервере должен быть настроен CORS.

---

## Обновление спецификации

Измените `nomad-trails-openapi.yaml`. Чтобы обновить автономную страницу, пересоберите HTML: конвертируйте YAML в JSON и подставьте его в константу `spec`.

---

## Лицензии на фотографии

Фотографии на сайте распространяются по лицензиям Creative Commons (Wikimedia Commons). Авторы и условия перечислены в разделе **Photo credits** на сайте и доступны через `GET /photo-credits`.

---

## Ссылки

- Сайт: https://nomad-trails-kyrgyzstan.omurbek-chetymbaev.chatgpt.site/
- [OpenAPI Specification](https://spec.openapis.org/oas/v3.0.3)
- [Swagger UI](https://swagger.io/tools/swagger-ui/)
