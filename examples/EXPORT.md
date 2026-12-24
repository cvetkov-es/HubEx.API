# EXPORT — примеры

> **Что здесь:** блоки примеров запросов/ответов ручек сервиса EXPORT, вынесенные из `endpoints/EXPORT.md`. Сигнатуры и типы — там же и в `schemas/EXPORT.md`.

## Assets

### `GET /Assets`

## Пример запроса:
`GET /Assets?searchText=Насос&noData=false`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Объекты и оборудование».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `AssetsExport`.

### `GET /Assets/extended`

## Пример запроса:
`GET /Assets/extended?include=Name&include=000001&searchText=Насос`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с выбранными столбцами объектов и атрибутов.
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 500 Internal Server Error: не указан ни один столбец для экспорта (`include`).
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `AssetsExport`.

### `GET /Assets/extended/includes`

## Пример запроса:
`GET /Assets/extended/includes?searchText=Название`
            
## Пример успешного ответа (200):
```json
[
  { "code": "Name", "description": "Название" },
  { "code": "000001", "description": "Атрибут объекта" }
]
```
            
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
В заголовке ответа присутствует `Content-Range`.
            
## Негативные сценарии:
- 204 NoContent: по заданным фильтрам поля не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `AssetsExport`.

## Companies

### `GET /Companies`

## Пример запроса:
`GET /Companies?searchText=HubEx&noData=false`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Компании».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `CompaniesExport`.

## Export

### `GET /Export/archives/{downloadToken}`

## Пример запроса:
`GET /Export/archives/{downloadToken}`
            
Токен выдаётся в `publicUrl` (например в email-уведомлении). Эндпоинт доступен без авторизации.
            
## Негативные сценарии:
- 404 Not Found: токен недействителен, запрос не найден, не завершён или срок хранения архива истёк.
- 502 Bad Gateway: storage недоступен при проксировании загрузки.

### `GET /Export/requests`

## Пример запроса:
`GET /Export/requests?status=0&status=1&offset=0&fetch=20`
            
Пагинация поддерживается через `[AllowRangeQuery]` (query `offset`/`fetch` или заголовок `Range`).
Без диапазона возвращаются все запросы текущего tenant member.
Формат элементов списка — см. HubEx.Service.EXPORT.Api.Results.ExportRequestStatusResult.
            
При диапазонном запросе возвращается `206 Partial Content`, общее количество — в заголовке `Content-Range`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `GET /Export/requests/{requestId}`

## Пример запроса:
`GET /Export/requests/305`
            
Формат ответа — см. HubEx.Service.EXPORT.Api.Results.ExportRequestStatusResult.
            
## Негативные сценарии:
- 204 No Content: запрос не найден или создан другим пользователем.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `DELETE /Export/requests/{requestId}`

## Пример запроса:
`DELETE /Export/requests/305`
            
Тело запроса не требуется.
            
Отмена доступна только для статусов `0` (Pending) и `4` (Retry).
Запрос в статусе `1` (Started) отменить нельзя — вернётся `409 Conflict`.
Формат ответа — см. HubEx.Service.EXPORT.Api.Results.ExportRequestStatusResult (пример отменённого запроса).
            
## Негативные сценарии:
- 204 No Content: запрос не найден или создан другим пользователем.
- 409 Conflict: запрос уже выполняется (`Started`) или завершён (`Finished`, `Error`, `Cancelled`).
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

## MaterialConsumption

### `GET /MaterialConsumption`

## Пример запроса:
`GET /MaterialConsumption?searchText=Болт&consumptionPeriodFrom=2026-01-01&consumptionPeriodTill=2026-01-31`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Расход материалов».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `MaterialConsumptionList`.

## Materials

### `GET /Materials`

## Пример запроса:
`GET /Materials?searchText=Болт&warehouseID=1&noData=false`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Материалы».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `MaterialList`.

### `GET /Materials/v2.0`

## Пример запроса:
`GET /Materials/v2.0?searchText=Болт&warehouseID=1&noData=false`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Материалы».
Данные загружаются постранично (до 2000 записей за запрос).
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `MaterialList`.

## Tasks

### `GET /Tasks`

## Пример запроса:
`GET /Tasks?searchText=Насос`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Заявки».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `POST /Tasks/attachments/v3.0`

## Пример запроса:
`POST /Tasks/attachments/v3.0`
            
В примере заполнены все поля контракта. Числа и строки показывают тип и смысл, это не обязательный набор.
Если `sort` не передан, сортировка — дата создания по убыванию (`orderBy` 1, `direction` 2).
Если `range` не передан, берётся первая страница из 1000 заявок.
```json
{
  "filter": {
    "tasks": [12345, 12346],
    "taskNumbers": ["A-1042"],
    "taskStatuses": [1, 2],
    "taskStages": [3],
    "taskTypes": [1],
    "taskTemplates": ["c8d18e2a0b1c4d5e6f708192a3b4c5d6"],
    "requestMethods": [1],
    "requestedBy": [15],
    "assignedTo": [42],
    "approvalWith": [7],
    "escalatedTo": [9],
    "assetResponsiblePersons": [21],
    "parents": [1001],
    "branches": [1],
    "companies": [4],
    "contracts": [12],
    "payeeCompanies": [4],
    "workTypes": [6],
    "criticalities": [2],
    "assets": [8801],
    "startWithAssets": [500],
    "assetTypes": [3],
    "assetClasses": [1],
    "assetSchemas": [11],
    "districts": [2],
    "contacts": [33],
    "erpIDs": ["ERP-7781"],
    "ratingCriterias": [1],
    "attributeValues": [
      { "id": 7, "from": "2026-09-01", "till": "2026-09-30", "value": "Насос" }
    ],
    "creationPeriod": { "from": "2026-09-01T00:00:00", "till": "2026-09-30T23:59:59" },
    "assignationPeriod": { "from": "2026-09-01T00:00:00", "till": "2026-09-30T23:59:59" },
    "completionPeriod": { "from": "2026-09-01T00:00:00", "till": "2026-09-30T23:59:59" },
    "closingPeriod": { "from": "2026-09-01T00:00:00", "till": "2026-09-30T23:59:59" },
    "deadlinePeriod": { "from": "2026-09-01T00:00:00", "till": "2026-10-15T23:59:59" },
    "lastModifiedPeriod": { "from": "2026-09-20T00:00:00", "till": "2026-10-02T23:59:59" },
    "flags": { "isDeleted": false },
    "exportFlags": { "noData": false },
    "taskFlags": {
      "isClosed": false,
      "isFavourite": true,
      "isCompleted": false,
      "isAssigned": true,
      "isOutdated": false,
      "isRated": false,
      "hasAssigneeCheckedIn": true,
      "isScheduled": false,
      "topLevelTasksForHierarchy": false
    },
    "geoViewPort": {
      "radius": 500,
      "pointCenter": { "latitude": 55.7558, "longitude": 37.6173 },
      "pointNorthEast": { "latitude": 55.76, "longitude": 37.65 },
      "pointSouthWest": { "latitude": 55.74, "longitude": 37.58 }
    }
  },
  "searchText": "насос",
  "sort": { "orderBy": 1, "direction": 2 },
  "flags": { "isDeleted": false },
  "range": { "offset": 0, "fetch": 100 }
}
```
            
Поле `filter` обязательно. Это короткий контракт полей, которые применяет `WORK.TaskFilterApply_V2`.
Перед постановкой задания он копируется в `TaskFilterData`, и worker ищет заявки через `ListShortAsync`.
Поля вне этого контракта игнорируются и на набор заявок не влияют.
Поле `range` — страница этого списка заявок (`offset`/`fetch`) с учётом `sort`, а не страница вложений.
В архив попадают вложения только этих заявок. Заявка без загруженных файлов папку не получает.
            
`flags.isDeleted` относится к вложениям: `false` — только неудалённые, `true` — только удалённые.
Если поле не передано, по удалению вложения не фильтруются.
`filter.flags.isDeleted` — отдельный признак: он отбирает удалённые заявки, не вложения.
`filter.exportFlags.noData: true` оставляет список заявок пустым.
`attributeValues.value` с `;;` задаёт несколько значений строкового атрибута.
            
Заголовок `X-Concurrency-Stamp` (опциональный Guid) — идемпотентность постановки, как при создании заявки.
            
## Пример успешного ответа (202):
```json
{
  "isSuccessed": true,
  "requestID": "305"
}
```
            
Поле `error` при успешном `202` не возвращается.
Ошибки выполнения экспорта (после постановки в очередь) — только через status API.
            
Ручка только ставит экспорт вложений в очередь и возвращает идентификатор batch-запроса.
Формирование архива выполняется фоновым механизмом.
            
## Негативные сценарии:
- 400 BadRequest: заголовок `X-Concurrency-Stamp` передан и не является Guid. Отсутствующий или пустой заголовок идемпотентность не включает.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.
- 409 Conflict: не передан `filter`, либо запрос с тем же `X-Concurrency-Stamp` уже был принят.
- 500 Internal Server Error: ошибка при постановке batch-запроса.

### `GET /Tasks/extended`

## Пример запроса:
`GET /Tasks/extended?include=TaskNumber&include=000001&searchText=Насос`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с выбранными столбцами заявок, атрибутов и дополнительных листов.
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 500 Internal Server Error: не указан ни один столбец для экспорта (`include`).
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `GET /Tasks/extended/V2`

## Пример запроса:
`GET /Tasks/extended/V2?include=TaskNumber&include=000001&searchText=Насос`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с выбранными столбцами заявок, атрибутов и дополнительных листов.
Данные загружаются постранично (до 2000 записей за запрос).
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 500 Internal Server Error: не указан ни один столбец для экспорта (`include`).
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `GET /Tasks/extended/includes`

## Пример запроса:
`GET /Tasks/extended/includes?searchText=Номер`
            
## Пример успешного ответа (200):
```json
[
  { "code": "TaskNumber", "description": "Номер заявки" },
  { "code": "CompletedWorks", "description": "Выполненные работы" },
  { "code": "000001", "description": "Атрибут заявки" }
]
```
            
## Пример успешного ответа (206):
Тело ответа имеет тот же формат, что и для `200`, но содержит частичный диапазон.
В заголовке ответа присутствует `Content-Range`.
            
## Негативные сценарии:
- 204 NoContent: по заданным фильтрам поля не найдены.
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `GET /Tasks/noData`

## Пример запроса:
`GET /Tasks/noData`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с пустым шаблоном для импорта заявок (лист «Заявки») и справочниками.
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

### `GET /Tasks/v2.0`

## Пример запроса:
`GET /Tasks/v2.0?searchText=Насос`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Заявки».
Данные загружаются постранично (до 2000 записей за запрос).
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `TasksExport`.

## Users

### `GET /Users`

## Пример запроса:
`GET /Users?searchText=Иванов&noData=false`
            
## Пример успешного ответа (200):
Content-Type: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
            
Тело ответа — Excel-файл (.xlsx) с листом «Пользователи».
В заголовке ответа присутствует `Content-Disposition: attachment`.
            
## Негативные сценарии:
- 401 Unauthorized: отсутствует или некорректен Bearer-токен.
- 403 Forbidden: недостаточно прав `UsersExport`.
