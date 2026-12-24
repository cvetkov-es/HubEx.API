# UI — примеры

> **Что здесь:** блоки примеров запросов/ответов ручек сервиса UI, вынесенные из `endpoints/UI.md`. Сигнатуры и типы — там же и в `schemas/UI.md`.

## Components

### `GET /Components`

## Пример запроса:
`GET /Components`
            
## Пример успешного ответа (200):
```json
{
  "1": {
    "code": "TaskDescription",
    "description": "Описание заявки"
  }
}
```
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
## Негативные сценарии:
- 204 NoContent: компоненты не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `ComponentsList`.

## Filters

### `GET /Filters`

## Пример запроса:
`GET /Filters?applicationID=1&resource=Tasks`
            
## Пример успешного ответа (200):
```json
[
  {
    "applicationID": 1,
    "resource": "Tasks",
    "sortOrder": 1
  }
]
```
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
## Негативные сценарии:
- 204 NoContent: избранные фильтры не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserFilterFavouriteList`.

### `POST /Filters/{resource}`

## Пример запроса:
`POST /Filters/Tasks`
```json
[
  {
    "sortOrder": 1,
    "filterData": "{ \"statusID\": 1 }"
  }
]
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserFilterFavouriteMerge`.

## LayoutTemplates

### `GET /LayoutTemplates`

## Пример запроса:
`GET /LayoutTemplates?taskTypeID=1&taskTypeID=2&isDefault=false`
            
## Пример успешного ответа (200):
```json
[
  {
    "id": 1,
    "isDefault": false,
    "name": "Шаблон для ремонта",
    "columns": [],
    "taskTypes": [1, 2]
  }
]
```
## Негативные сценарии:
- 204 NoContent: шаблоны не найдены по указанным фильтрам.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `POST /LayoutTemplates`

## Пример запроса:
```json
{
  "isDefault": false,
  "name": "Новый шаблон",
  "columns": [
    {
      "index": 0,
      "blocks": [
        {
          "index": 0,
          "name": "Основная информация",
          "fields": [
            {
              "index": 0,
              "label": "Описание",
              "type": "Component",
              "code": "TaskDescription"
            }
          ]
        }
      ]
    }
  ],
  "taskTypes": [1, 2]
}
```
## Пример успешного ответа (201):
```json
{
  "id": 10,
  "isDefault": false,
  "name": "Новый шаблон",
  "columns": [],
  "taskTypes": [1, 2]
}
```
## Негативные сценарии:
- 400 BadRequest: некорректные данные шаблона.
- 409 Conflict: шаблон с такими параметрами уже существует.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateAdd`.

### `GET /LayoutTemplates/bytype/{id}`

## Пример запроса:
`GET /LayoutTemplates/bytype/1`
            
## Пример успешного ответа (200):
```json
{
  "id": 3,
  "isDefault": false,
  "name": "Шаблон для типа 1",
  "columns": [],
  "taskTypes": [1]
}
```
## Негативные сценарии:
- 404 NotFound: представление для указанного типа заявки не найдено.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `GET /LayoutTemplates/default`

## Пример запроса:
`GET /LayoutTemplates/default`
            
## Пример успешного ответа (200):
```json
{
  "id": 1,
  "isDefault": true,
  "name": "Шаблон по умолчанию",
  "columns": [],
  "taskTypes": []
}
```
## Негативные сценарии:
- 409 Conflict: шаблон по умолчанию не найден или возник конфликт при получении.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `POST /LayoutTemplates/default`

## Пример запроса:
`POST /LayoutTemplates/default`
            
## Пример успешного ответа (200):
```json
{
  "id": 1,
  "isDefault": true,
  "name": "Шаблон по умолчанию",
  "columns": [],
  "taskTypes": []
}
```
## Негативные сценарии:
- 409 Conflict: шаблон по умолчанию уже существует.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateAdd`.

### `GET /LayoutTemplates/{id}`

## Пример запроса:
`GET /LayoutTemplates/5`
            
## Пример успешного ответа (200):
```json
{
  "id": 5,
  "isDefault": false,
  "name": "Пользовательский шаблон",
  "columns": [
    {
      "index": 0,
      "blocks": [
        {
          "index": 0,
          "name": "Основная информация",
          "fields": [
            {
              "index": 0,
              "label": "Описание",
              "type": "Component",
              "code": "TaskDescription"
            }
          ]
        }
      ]
    }
  ],
  "taskTypes": [1]
}
```
## Негативные сценарии:
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `PUT /LayoutTemplates/{id}`

## Пример запроса:
`PUT /LayoutTemplates/5`
            
```json
{
  "isDefault": false,
  "name": "Обновленный шаблон",
  "columns": [
    {
      "index": 0,
      "blocks": []
    }
  ],
  "taskTypes": [1]
}
```
## Пример успешного ответа (200):
```json
{
  "id": 5,
  "isDefault": false,
  "name": "Обновленный шаблон",
  "columns": [],
  "taskTypes": [1]
}
```
## Негативные сценарии:
- 400 BadRequest: некорректные данные шаблона.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateUpdate`.

### `DELETE /LayoutTemplates/{id}`

## Пример запроса:
`DELETE /LayoutTemplates/5`
            
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 400 BadRequest: удаление невозможно из-за некорректных данных.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateDelete`.

### `GET /LayoutTemplates/{id}/Attributes`

## Пример запроса:
`GET /LayoutTemplates/5/Attributes`
            
## Пример успешного ответа (200):
```json
[
  {
    "id": 10,
    "name": "Приоритет",
    "isInUse": false
  }
]
```
## Негативные сценарии:
- 204 NoContent: атрибуты не найдены.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `GET /LayoutTemplates/{id}/Components`

## Пример запроса:
`GET /LayoutTemplates/5/Components`
            
## Пример успешного ответа (200):
```json
[
  {
    "id": 1,
    "code": "TaskDescription",
    "description": "Описание заявки",
    "isRequired": true,
    "isInUse": true
  }
]
```
## Негативные сценарии:
- 204 NoContent: компоненты не найдены.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `PUT /LayoutTemplates/{id}/reset`

## Пример запроса:
`PUT /LayoutTemplates/5/reset`
            
## Пример успешного ответа (200):
```json
{
  "id": 5,
  "isDefault": false,
  "name": "Пользовательский шаблон",
  "columns": [],
  "taskTypes": [1, 2]
}
```
## Негативные сценарии:
- 404 NotFound: шаблон с указанным `id` не найден.
- 409 Conflict: сброс невозможен из-за конфликта данных.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateUpdate`.

### `GET /LayoutTemplates/{id}/taskTypes`

## Пример запроса:
`GET /LayoutTemplates/5/taskTypes`
            
## Пример успешного ответа (200):
```json
[
  {
    "id": 1,
    "name": "Ремонт"
  },
  {
    "id": 2,
    "name": "Обслуживание"
  }
]
```
## Негативные сценарии:
- 204 NoContent: типы задач для шаблона не найдены.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateGet`.

### `PUT /LayoutTemplates/{id}/taskTypes`

## Пример запроса:
`PUT /LayoutTemplates/5/taskTypes`
            
```json
[1, 2, 3]
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 400 BadRequest: некорректный список типов задач.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateUpdate`.

### `DELETE /LayoutTemplates/{id}/taskTypes`

## Пример запроса:
`DELETE /LayoutTemplates/5/taskTypes`
            
```json
[2, 3]
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 400 BadRequest: некорректный список типов задач.
- 404 NotFound: шаблон с указанным `id` не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskTemplateUpdate`.

## Resources

### `GET /Resources`

## Пример запроса:
`GET /Resources`
            
## Пример успешного ответа (200):
```json
{
  "1": {
    "id": 1,
    "code": "Tasks",
    "name": "Заявки"
  }
}
```
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
## Негативные сценарии:
- 204 NoContent: ресурсы не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `ResourcesList`.

### `POST /Resources`

## Пример запроса:
`POST /Resources`
```json
[
  { "code": "NewPluginSlot", "name": "Новый слот" }
]
```
## Пример успешного ответа (201):
```json
{
  "34": {
    "id": 34,
    "code": "NewPluginSlot",
    "name": "Новый слот"
  }
}
```
## Негативные сценарии:
- 400 BadRequest: пустой массив или отсутствует name. Поле id в элементе игнорируется и не передаётся дальше.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: вызывающий не является кросс-тенантным администратором.
- 409 Conflict: активный код уже существует.

### `DELETE /Resources`

## Пример запроса:
`DELETE /Resources`
```json
[34]
```
## Пример успешного ответа (202):
Тело ответа отсутствует. Строка ресурса остаётся в словаре.
## Негативные сценарии:
- 400 BadRequest: пустой массив идентификаторов.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: вызывающий не является кросс-тенантным администратором.
- 404 NotFound: хотя бы один идентификатор отсутствует.

### `PUT /Resources/{id}`

## Пример запроса:
`PUT /Resources/34`
```json
{ "name": "Слот меню" }
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 400 BadRequest: отрицательный идентификатор, пустое тело, отсутствует имя или пустая строка name. Имя из пробелов уходит в процедуру. Поле code в теле не входит в ResourceUpdateDto.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: вызывающий не является кросс-тенантным администратором.
- 404 NotFound: ресурс отсутствует или уже удалён.

### `DELETE /Resources/{id}`

## Пример запроса:
`DELETE /Resources/256`
## Пример успешного ответа (202):
Тело ответа отсутствует. Строка ресурса остаётся в словаре.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: вызывающий не является кросс-тенантным администратором.
- 404 NotFound: идентификатор отсутствует.

## SubsystemView

### `GET /SubsystemView`

## Пример запроса:
`GET /SubsystemView`
            
## Пример успешного ответа (200):
```json
[
  {
    "subsystemID": 5,
    "viewCode": "TaskList",
    "description": "Список заявок"
  }
]
```
## Негативные сценарии:
- 204 NoContent: формы подсистемы не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав для просмотра форм подсистемы.
- 500 InternalServerError: внутренняя ошибка сервера.

### `GET /SubsystemView/{subsystemID}`

## Пример запроса:
`GET /SubsystemView/5`
            
## Пример успешного ответа (200):
```json
[
  {
    "subsystemID": 5,
    "viewCode": "TaskList",
    "description": "Список заявок"
  }
]
```
## Негативные сценарии:
- 204 NoContent: формы подсистемы не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав для просмотра форм подсистемы.
- 404 NotFound: подсистема не найдена.
- 500 InternalServerError: внутренняя ошибка сервера.

## TaskViewTemplate

### `GET /TaskViewTemplate`

## Пример запроса:
`GET /TaskViewTemplate`
            
## Пример успешного ответа (200):
```json
{
  "1": {
    "name": "Стандартная форма",
    "code": "DefaultTaskView",
    "isDefault": true
  }
}
```
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
## Негативные сценарии:
- 204 NoContent: шаблоны не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TaskViewTemplateList`.

## UserViews

### `GET /UserViews/Users/{id}`

## Пример запроса:
`GET /UserViews/Users/100`
            
## Пример успешного ответа (200):
```json
[
  {
    "userID": 100,
    "applicationID": 1,
    "code": "taskList",
    "data": "{ \"columns\": [] }"
  }
]
```
## Негативные сценарии:
- 204 NoContent: шаблоны пользователя не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserViewRead`.
- 404 NotFound: пользователь не найден.
- 500 InternalServerError: внутренняя ошибка сервера.

### `GET /UserViews/Users/{userID}/Applications/{applicationID}/{code}`

## Пример запроса:
`GET /UserViews/Users/100/Applications/1/taskList`
            
## Пример успешного ответа (200):
```json
{
  "userID": 100,
  "applicationID": 1,
  "code": "taskList",
  "data": "{ \"columns\": [ { \"field\": \"number\", \"width\": 120 } ] }"
}
```
## Негативные сценарии:
- 204 NoContent: шаблон не найден.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserViewRead`.
- 404 NotFound: пользователь, приложение или форма не найдены.
- 500 InternalServerError: внутренняя ошибка сервера.

### `POST /UserViews/Users/{userID}/Applications/{applicationID}/{code}`

## Пример запроса:
`POST /UserViews/Users/100/Applications/1/taskList`
            
```json
{
  "columns": [
    { "field": "number", "width": 120, "visible": true },
    { "field": "status", "width": 100, "visible": true }
  ],
  "sort": { "field": "number", "direction": "desc" }
}
```
## Пример успешного ответа (201):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserViewWrite`.
- 404 NotFound: пользователь, приложение или форма не найдены.
- 500 InternalServerError: внутренняя ошибка сервера.

### `PUT /UserViews/Users/{userID}/Applications/{applicationID}/{code}`

## Пример запроса:
`PUT /UserViews/Users/100/Applications/1/taskList`
            
```json
{
  "columns": [
    { "field": "number", "width": 150, "visible": true },
    { "field": "status", "width": 100, "visible": true },
    { "field": "created", "width": 180, "visible": false }
  ],
  "sort": { "field": "created", "direction": "asc" }
}
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserViewWrite`.
- 404 NotFound: пользователь, приложение или форма не найдены.
- 500 InternalServerError: внутренняя ошибка сервера.

### `PUT /UserViews/Users/{userID}/Applications/{applicationID}/{code}/reset`

## Пример запроса:
`PUT /UserViews/Users/100/Applications/1/taskList/reset`
            
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UserViewWrite`.
- 404 NotFound: пользователь, приложение или форма не найдены.
- 500 InternalServerError: внутренняя ошибка сервера.

## Views

### `PUT /Views/Applications/{applicationID}/{code}`

## Пример запроса:
`PUT /Views/Applications/1/TaskList`
```json
{
  "columns": [
    { "field": "number", "width": 120 }
  ]
}
```
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `DefaultViewWrite`.
- 404 NotFound: шаблон не найден.
- 500 InternalServerError: внутренняя ошибка сервера.

### `PUT /Views/Applications/{applicationID}/{code}/reset`

## Пример запроса:
`PUT /Views/Applications/1/TaskList/reset`
            
## Пример успешного ответа (202):
Тело ответа отсутствует.
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `DefaultViewWrite`.
- 404 NotFound: шаблон не найден.
- 500 InternalServerError: внутренняя ошибка сервера.
