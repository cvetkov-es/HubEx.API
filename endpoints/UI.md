# UI — справочник ручек

> **Что здесь:** все ручки сервиса UI (API for UI information): сигнатуры, параметры, права. Типы — schemas/UI.md.
> **Когда сюда идти:** найти ручку и её вход/выход. Типы — `schemas/UI.md`; грабли — `notes/UI.md` (если есть).

Base: `{BASE_URL}/UI`
> Примеры ответов вынесены в [../examples/UI.md](../examples/UI.md).

**Оглавление**

- Components — строки 20–22
- Filters — строки 24–28
- LayoutTemplates — строки 30–66
- Resources — строки 68–78
- SubsystemView — строки 80–84
- TaskViewTemplate — строки 86–88
- UserViews — строки 90–102
- Views — строки 104–108

## Components
- `GET /Components` — Возвращает полный список компонентов · paginated · коды: 200, 204, 206 · примеры
  → map<ComponentResult>

## Filters
- `GET /Filters` — Получение списка избранных фильтров пользователя · paginated · коды: 200, 204, 206 · примеры
  ← query: applicationID?:int, resource?:str, applicationID?:int, resource?:str → UserFilterFavouriteEntity[]
- `POST /Filters/{resource}` — Сохранение избранных фильтров пользователя · коды: 202 · примеры
  ← path: resource:str; body: DUIMergeData[]

## LayoutTemplates
- `GET /LayoutTemplates` — Получить список представлений · коды: 200, 204 · примеры
  ← query: taskTypeID?:int[], isDefault?:bool, taskTypeID?:int, isDefault?:bool → LayoutTemplateDto[]
  Список возвращается с полным набором атрибутов представления.
- `POST /LayoutTemplates` — Создать представление · коды: 201, 400, 409 · примеры
  ← body: LayoutTemplateDto → LayoutTemplateDto
  Создаёт представление со всеми связанными свойствами.
- `GET /LayoutTemplates/bytype/{id}` — Получить представление по типу заявки · коды: 200, 404 · примеры
  ← path: id:int → LayoutTemplateDto
  Возвращает первое подходящее представление для типа заявки или дефолтное.
- `GET /LayoutTemplates/default` — Возвращает шаблон по умолчанию · коды: 200, 409 · примеры
  → LayoutTemplateDto
- `POST /LayoutTemplates/default` — Создаёт шаблон по умолчанию · коды: 200, 409 · примеры
  → LayoutTemplateDto
  Если шаблон с флагом `IsDefault = true` уже существует, возвращается ошибка `409 Conflict`.
- `GET /LayoutTemplates/{id}` — Получить конкретное представление · коды: 200, 404 · примеры
  ← path: id:int → LayoutTemplateDto
- `PUT /LayoutTemplates/{id}` — Обновить представление и все связанные сущности · коды: 200, 400, 404 · примеры
  ← path: id:int; body: LayoutTemplateDto → LayoutTemplateDto
  Пересоздаёт представление полностью.
- `DELETE /LayoutTemplates/{id}` — Удалить представление и все связные сущности · коды: 202, 400, 404 · примеры
  ← path: id:int
- `GET /LayoutTemplates/{id}/Attributes` — Полный список доступных атрибутов системы с указанием использования в шаблоне · коды: 200, 204, 404 · примеры
  ← path: id:int → AttributeDto[]
  Возвращает полный список доступных дополнительных полей с указанием того, были ли они перемещены пользователем в данном шаблоне.
- `GET /LayoutTemplates/{id}/Components` — Полный список доступных компонентов системы с указанием использования в шаблоне · коды: 200, 204, 404 · примеры
  ← path: id:int → ComponentDto[]
  Возвращает полный список доступных полей системы с указанием того, были ли они перемещены пользователем в данном шаблоне.
- `PUT /LayoutTemplates/{id}/reset` — Сбрасывает настройки шаблона к состоянию шаблона по умолчанию · коды: 200, 404, 409 · примеры
  ← path: id:int → LayoutTemplateDto
  NB: при этом шаблон не становится дефолтным для тенанта.
- `GET /LayoutTemplates/{id}/taskTypes` — Получить список типов задач представления · коды: 200, 204, 404 · примеры
  ← path: id:int → LayoutTaskTypeDto[]
- `PUT /LayoutTemplates/{id}/taskTypes` — Сопоставить список типов задач представления · коды: 202, 400, 404 · примеры
  ← path: id:int; body: int[]
- `DELETE /LayoutTemplates/{id}/taskTypes` — Отвязать типы задач от шаблона · коды: 202, 400, 404 · примеры
  ← path: id:int; body: int[]

## Resources
- `GET /Resources` — Возвращает список ресурсов · paginated · коды: 200, 204, 206 · примеры
  ← query: isDeleted?:bool → map<IdCodeNameResultOfInt>
- `POST /Resources` — Создаёт ресурсы словаря · коды: 201, 400, 409 · примеры
  ← body: ResourceDto[] → map<IdCodeNameResultOfInt>
- `DELETE /Resources` — Помечает ресурсы удалёнными · коды: 202, 400, 404 · примеры
  ← body: int[]
- `PUT /Resources/{id}` — Переименовывает ресурс · коды: 202, 400, 404 · примеры
  ← path: id:int; body: ResourceUpdateDto
- `DELETE /Resources/{id}` — Помечает ресурс удалённым · коды: 202, 404 · примеры
  ← path: id:int

## SubsystemView
- `GET /SubsystemView` — Получение списка форм всех подсистем · коды: 200, 204, 500 · примеры
  → SubsystemViewProjection[]
- `GET /SubsystemView/{subsystemID}` — Получение списка форм подсистемы по идентификатору · коды: 200, 204, 404, 500 · примеры
  ← path: subsystemID:int → SubsystemViewProjection[]

## TaskViewTemplate
- `GET /TaskViewTemplate` — Получение списка шаблонов формы заявки · paginated · коды: 200, 204, 206 · примеры
  → map<TaskViewTemplateResult>

## UserViews
- `GET /UserViews/Users/{id}` — Получение списка шаблонов пользователя · коды: 200, 204, 404, 500 · примеры
  ← path: id:int → TaskViewProjection[]
- `GET /UserViews/Users/{userID}/Applications/{applicationID}/{code}` — Получение шаблона пользователя · коды: 200, 204, 404, 500 · примеры
  ← path: userID:int, applicationID:int, code:str → TaskViewProjection
- `POST /UserViews/Users/{userID}/Applications/{applicationID}/{code}` — Добавление индивидуального шаблона пользователя · коды: 201, 404, 500 · примеры
  ← path: userID:int, applicationID:int, code:str; body: map<JToken>
  Тело запроса передается как JSON-объект (`JObject`) с произвольной структурой шаблона представления.
- `PUT /UserViews/Users/{userID}/Applications/{applicationID}/{code}` — Изменение индивидуального шаблона пользователя · коды: 202, 404, 500 · примеры
  ← path: userID:int, applicationID:int, code:str; body: map<JToken>
  Тело запроса передается как JSON-объект (`JObject`) с произвольной структурой шаблона представления.
- `PUT /UserViews/Users/{userID}/Applications/{applicationID}/{code}/reset` — Сброс индивидуального шаблона пользователя · коды: 202, 404, 500 · примеры
  ← path: userID:int, applicationID:int, code:str

## Views
- `PUT /Views/Applications/{applicationID}/{code}` — Изменение дефолтного шаблона · коды: 202, 404, 500 · примеры
  ← path: applicationID:int, code:str; body: map<JToken>
- `PUT /Views/Applications/{applicationID}/{code}/reset` — Сброс дефолтного шаблона · коды: 202, 404, 500 · примеры
  ← path: applicationID:int, code:str
