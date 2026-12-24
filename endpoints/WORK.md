# WORK — справочник ручек

> **Что здесь:** все ручки сервиса WORK (API for managing tasks and works in HubEx): сигнатуры, параметры, права. Типы — schemas/WORK.md.
> **Когда сюда идти:** найти ручку и её вход/выход. Типы — `schemas/WORK.md`; грабли — `notes/WORK.md` (если есть).

Base: `{BASE_URL}/WORK`
> Примеры ответов вынесены в [../examples/WORK.md](../examples/WORK.md).

**Оглавление**

- CheckListItems — строки 43–47
- CheckLists — строки 49–67
- CompletedWorkAttachments — строки 69–77
- CompletedWorks — строки 79–85
- RequestMethods — строки 87–89
- TaskActualities — строки 91–103
- TaskAssignmentHistory — строки 105–107
- TaskAttachments — строки 109–117
- TaskAttributes — строки 119–123
- TaskContacts — строки 125–129
- TaskConversationDeliveries — строки 131–135
- TaskConversations — строки 137–146
- TaskFilter — строки 148–152
- TaskListQueries — строки 154–170
- TaskMaterials — строки 172–182
- TaskOrderBy — строки 184–186
- TaskRatings — строки 188–190
- TaskSkills — строки 192–196
- TaskStagingHistory — строки 198–204
- TaskStatuses — строки 206–218
- TaskTags — строки 220–224
- TaskTemplateExcludedAssets — строки 226–230
- TaskTemplates — строки 232–274
- TaskTypeDistrict — строки 276–278
- TaskTypeRoutes — строки 280–288
- TaskTypes — строки 290–312
- TaskWatchLists — строки 314–318
- Tasks — строки 320–531
- TemplateQuickResponse — строки 533–545
- UserTaskFavourites — строки 547–551
- WorkTypes — строки 553–593

## CheckListItems
- `POST /CheckListItems` — Изменяет элементы чек-листов · права: CheckListItemMerge · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKCLIMergeData[] → ICheckListItemMergeEntity
- `DELETE /CheckListItems` — Помечает результат чек-листа по заявке как удаленный · права: CheckListItemDelete · коды: 202
  ← body: WORKCLIDeleteData[]

## CheckLists
- `GET /CheckLists` — Возвращает список активных чек-листов · права: CheckListsList · paginated · коды: 200, 206
  ← query: searchText?:str, assetID?:int, workTypeID?:int, isAssignedToAsset?:enum(true, false), isAssignedToWorkType?:enum(true, false), searchText?:str → map<RCLListResult>
- `POST /CheckLists` — Создает чек-листы · права: CheckListAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKCLAddData[] → int[]
- `PUT /CheckLists` — Изменяет чек-листы · права: CheckListUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKCLUpdateData[]
- `DELETE /CheckLists` — Помечает чек-листы, как удаленные · права: CheckListDelete · коды: 202
  ← body: int[]
- `POST /CheckLists/{checkListID}/assign` — Проставляпет идентификаторы чек-листов в таблицах объектов и видов работ · права: CheckListAssign · paginated · коды: 200, 202, 206, 400, 409
  ← path: checkListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: CheckListAssignmentData
- `DELETE /CheckLists/{checkListID}/assign` — Удаляет идентификаторы чек-листов из таблиц объектов и видов работ · права: CheckListUnassign · paginated · коды: 202, 206
  ← path: checkListID:int; body: CheckListAssignmentData
- `GET /CheckLists/{checkListID}/items` — Возвращает элементы чек-листа · права: CheckListItemsList · paginated · коды: 200, 206
  ← path: checkListID:int → map<CheckListItemResult>
- `GET /CheckLists/{id}` — Возвращает чек-лист · права: CheckListGet · коды: 200
  ← path: id:int → map<RCLGetResult>
- `DELETE /CheckLists/{id}` — Помечает чек-лист, как удаленный · права: CheckListDelete · коды: 202, 409
  ← path: id:int

## CompletedWorkAttachments
- `POST /CompletedWorkAttachments` — Добавляет загруженный ранее вложенный файл к выполненной работе · права: CompletedWorkAttachmentAdd · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfWORKCWAAddData[] → RCWAAddResult[]
- `DELETE /CompletedWorkAttachments` — Помечает прикрепленный к выполненной работе файл как удаленный · права: CompletedWorkAttachmentDelete · коды: 202, 500
  ← body: TaskActionDataOfWORKCWADeleteData[]
- `POST /CompletedWorkAttachments/upload/fromBody` — Загружает файл на файловый сервер и привязывает его к выполненной работе. Данные будут получены из тела запроса. · права: CompletedWorkAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: CompletedWorkBodyUploadData → RCWAUploadResult
- `POST /CompletedWorkAttachments/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к выполненной работе. Данные будут получены из формы. · права: CompletedWorkAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← query: TaskID?:int, CompletedWorkID?:int, Description?:str, IsPublic?:bool, IsIgnorePossibleDuplication?:bool, Roles?:int[], Coordinate?:str, FileName?:str, ContentType?:str, Uid?:uuid, ContentStream.CanRead?:bool, ContentStream.CanSeek?:bool, ContentStream.CanWrite?:bool, ContentStream.Capacity?:int, ContentStream.Length?:int, ContentStream.Position?:int, ContentStream.CanTimeout?:bool, ContentStream.ReadTimeout?:int, ContentStream.WriteTimeout?:int, Md5Hash?:str, ContentLength?:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { File: file } → RCWAUploadResult

## CompletedWorks
- `POST /CompletedWorks` — Создаёт выполненные работы по одной или нескольким заявкам · права: CompletedWorkAdd · коды: 200, 201, 400, 409 · примеры
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfWORKCWAddData[] → RCWAddResult[]
- `PUT /CompletedWorks` — Изменяет выполненные работы по заявкам · права: CompletedWorkUpdate · коды: 200, 202, 400, 409 · примеры
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfWORKCWUpdateData[]
- `DELETE /CompletedWorks` — Помечает выполненные работы по заявкам как удалённые · права: CompletedWorkDelete · коды: 202 · примеры
  ← body: TaskActionDataOfShort[]

## RequestMethods
- `GET /RequestMethods` — Возвращает список методов подачи заявок. · права: RequestMethodsList · paginated · коды: 200, 206
  → map<RRMListResult>

## TaskActualities
- `GET /TaskActualities` — Возвращает список актуальностей заявок · права: TaskActualitiesList · paginated · коды: 200, 206
  → map<RTAListResult>
- `POST /TaskActualities` — Создает актуальности заявки · права: TaskActualityAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTAAddData[] → int[]
- `PUT /TaskActualities` — Изменяет актуальности заявок · права: TaskActualityUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTAUpdateData[]
- `DELETE /TaskActualities` — Помечает актуальности заявок, как удаленные · права: TaskActualityDelete · коды: 202
  ← body: int[]
- `GET /TaskActualities/{id}` — Возвращает актуальность заявки · права: TaskActualityGet · коды: 200
  ← path: id:int → RTAListResult
- `DELETE /TaskActualities/{id}` — Помечает актуальность заявки как удаленную · права: TaskActualityDelete · коды: 202, 409
  ← path: id:int

## TaskAssignmentHistory
- `POST /TaskAssignmentHistory` — Назначает новые заявки на пользователя. · права: TaskAssignmentHistoryAdd · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: DTAHPostData[] → RTAHAddResult[]

## TaskAttachments
- `POST /TaskAttachments` — Свзяывает заявку и вложение · права: TaskAttachmentAdd · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfInt[] → RTAPostResult[]
- `DELETE /TaskAttachments` — Помечает связку заявки и вложения как удаленную · права: TaskAttachmentDelete · коды: 202, 500
  ← body: TaskActionDataOfInt[]
- `POST /TaskAttachments/upload/fromBody` — Загружает файл на файловый сервер и привязывает его к заявке. Данные будут получены из тела запроса. · права: TaskAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskBodyUploadData → RTAUploadResult
- `POST /TaskAttachments/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к заявке. Данные будут получены из формы. · права: TaskAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← query: TaskID?:int, Description?:str, IsPublic?:bool, IsIgnorePossibleDuplication?:bool, Roles?:int[], Coordinate?:str, FileName?:str, ContentType?:str, Uid?:uuid, ContentStream.CanRead?:bool, ContentStream.CanSeek?:bool, ContentStream.CanWrite?:bool, ContentStream.Capacity?:int, ContentStream.Length?:int, ContentStream.Position?:int, ContentStream.CanTimeout?:bool, ContentStream.ReadTimeout?:int, ContentStream.WriteTimeout?:int, Md5Hash?:str, ContentLength?:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { File: file } → RTAUploadResult

## TaskAttributes
- `GET /TaskAttributes` — Возвращает значения атрибутов по заявкам · права: TaskAttributeGet · paginated · коды: 200, 206
  ← query: taskID?:int, attributeID?:int → TaskAttributesResult[]
- `POST /TaskAttributes` — Изменяет значения атрибутов по заявкам · права: TaskAttributeMerge · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTAActionData[]

## TaskContacts
- `POST /TaskContacts` — Добавляет контактные лица к заявке · права: TaskContactAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfInt[] → RTCPostResult
- `DELETE /TaskContacts` — Удаляет контактные лица у заявки · права: TaskContactDelete · коды: 202, 409
  ← body: TaskActionDataOfInt[]

## TaskConversationDeliveries
- `PUT /TaskConversationDeliveries/read` — Устанавливает отметки о прочтении сообщений по заявкам · права: TaskConversationDeliveryUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfSetReadData[]
- `PUT /TaskConversationDeliveries/read/All` — Устанавливает отметки о прочтении всех сообщений по заявкам · права: TaskConversationDeliveryUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str

## TaskConversations
- `GET /TaskConversations` — Возвращает список сообщений по заявкам, доступным пользователю.
<param name="searchText">Текст для поиска в сообщениях по заявкам</param><param name="thumbnailSize">Размер эскиза (будет возвращен ближайший больший эскиз из доступных)</param> · права: TaskConversationsList · paginated · коды: 200, 206
  ← query: searchText?:str, thumbnailSize?:int, isRead?:enum(true, false) → TaskMessageLast[]
- `DELETE /TaskConversations` — Помечает сообщения по заявкам как удаленные. · права: TaskConversationDelete · коды: 202, 500
  ← body: WORKTCDeleteData[]
- `HEAD /TaskConversations` — Возвращает заголовок списка сообщений по заявке (для получения количества сообщений, удовлетворяющих условиям фильтрации)
<param name="searchText">Текст для поиска в сообщениях по заявкам</param> · права: TaskConversationsList · коды: 200
- `DELETE /TaskConversations/remove` — Помечает сообщения по заявкам как удаленные. · права: TaskConversationRemove · коды: 202, 500
  ← body: WORKTCDeleteData[]

## TaskFilter
- `GET /TaskFilter` — Возвращает список доступных фильтров для пользователя запросившего данные. · права: TasksList · коды: 200
  ← query: selectedOnly?:bool, selectedOnly?:enum(true, false) → FilterListItemProjection[]
- `PUT /TaskFilter` — Обновляет список доступных, для выполняющего операцию пользователя, фильтров и порядок их сортировки · права: TasksList · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: COMMONUIFFilterData[]

## TaskListQueries
- `GET /TaskListQueries` — Возвращает список сохраненных запросов, доступных в тенанте · права: TaskListQueryListAll · paginated · коды: 200, 206
  → map<TaskListQueryResult>
- `POST /TaskListQueries` — Создает сохраненный запрос и привязывает его к текущему пользователю · права: TaskListQueryAdd · paginated · коды: 200, 201, 206, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTLQAddData[] → int[]
- `PUT /TaskListQueries` — Изменяет сохраненный запрос · права: TaskListQueryUpdate · paginated · коды: 200, 202, 206, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTLQUpdateData[]
- `DELETE /TaskListQueries` — Помечает сохраненные запрос как даленный · права: TaskListQueryDelete · paginated · коды: 202, 206
  ← body: int[]
- `DELETE /TaskListQueries/remove` — Помечает сохраненные запрос как даленный · права: TaskListQueryRemove · paginated · коды: 202, 206
  ← body: int[]
- `GET /TaskListQueries/{id}` — Возвращает сохраненный запрос · права: TaskListQueryGet · коды: 200
  ← path: id:int → map<TaskListQueryResult>
- `DELETE /TaskListQueries/{id}` — Помечает сохраненный запрос как даленный · права: TaskListQueryDelete · paginated · коды: 202, 206
  ← path: id:int
- `DELETE /TaskListQueries/{id}/remove` — Помечает сохраненный запрос как даленный · права: TaskListQueryRemove · paginated · коды: 202, 206
  ← path: id:int

## TaskMaterials
- `POST /TaskMaterials` — Добавляет, изменяет необходимые материалы к заявкам · права: TaskMaterialAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfWORKTMMergeData[] → RTMPostResult
- `PUT /TaskMaterials` — Изменяет необходимые материалы в заявках · права: TaskMaterialUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfWORKTMUpdateData[]
- `DELETE /TaskMaterials` — Удаляет необходимые материалы из заявок · права: TaskMaterialDelete · коды: 202, 409
  ← body: TaskActionDataOfShort[]
- `PUT /TaskMaterials/takeOff` — Убирает признак взятия необходимых материалов из заявок · права: TaskMaterialTakeOff · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfShort[]
- `PUT /TaskMaterials/takeOn` — Проставляет признак взятия необходимых материалов из заявок · права: TaskMaterialTakeOn · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfTakeOnData[]

## TaskOrderBy
- `GET /TaskOrderBy` — Возвращает список методов сортировки заявок · права: TaskOrderByList · paginated · коды: 200, 206
  → map<RTOBListResult>

## TaskRatings
- `POST /TaskRatings` — Создает оценки по заявкам · права: TaskTechnicianRatingMerge · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTTRMergeData[]

## TaskSkills
- `POST /TaskSkills` — Добавляет навыки к заявкам · права: TaskSkillAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfInt[] → RTSPostResult
- `DELETE /TaskSkills` — Удаялет навыки из заявок · права: TaskSkillDelete · коды: 202, 409
  ← body: TaskActionDataOfInt[]

## TaskStagingHistory
- `POST /TaskStagingHistory` — Добавляет актуальную запись в историю прохождения заявки по стадиям. · права: TaskStagingHistoryAdd · коды: 200, 201, 400, 404, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: DTSHPostData
- `POST /TaskStagingHistory/batch` — Массовый перевод заявок по стадиям. · права: TaskStagingHistoryAdd · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: BatchRequestPostData → BatchRequestResult
- `POST /TaskStagingHistory/multiple` — Массовый перевод заявок по стадиям. · права: TaskStagingHistoryAdd · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: DTSHPostData[] → BatchRequestResult

## TaskStatuses
- `GET /TaskStatuses` — Возвращает список статусов заявок · права: TaskStatusesList · paginated · коды: 200, 206, 500
  → map<RTSListResult>
- `POST /TaskStatuses` — Создает статус заявки · права: TaskStatusAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTSAddData[] → int[]
- `PUT /TaskStatuses` — Изменяет статусы заявок · права: TaskStatusUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTSUpdateData[]
- `DELETE /TaskStatuses` — Помечает статусы заявок, как удаленные · права: TaskStatusDelete · коды: 202
  ← body: int[]
- `GET /TaskStatuses/{id}` — Возвращает статус заявки · права: TaskStatusGet · коды: 200
  ← path: id:int → RTSListResult
- `DELETE /TaskStatuses/{id}` — Помечает статус заявки как удаленный · права: TaskStatusDelete · коды: 202, 409
  ← path: id:int

## TaskTags
- `POST /TaskTags` — Привязывает тэг к заявке. Если указанный тэг отсутствует в справочнике, создает его. · права: TaskTagAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTaskTagAddData[]
- `DELETE /TaskTags` — Исключает тэг из заявки. В справочнике тэг остается. · права: TaskTagRemove · коды: 202, 409
  ← body: WORKTTDeleteData[]

## TaskTemplateExcludedAssets
- `POST /TaskTemplateExcludedAssets` — Добавляет или изменяет исключенные объекты к плановой заявке · права: TaskTemplateExcludedAssetMerge · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskTemplateActionDataOfInt[] → TaskTemplateExcludedAssetMergeResult
- `DELETE /TaskTemplateExcludedAssets` — Удаляет исключенные объекты у плановой заявки · права: TaskTemplateExcludedAssetDelete · коды: 202, 409
  ← body: TaskTemplateActionDataOfInt[]

## TaskTemplates
- `GET /TaskTemplates` — Возвращает список шаблонов заявок. · права: TaskTemlatesList · paginated · коды: 200, 206
  ← query: searchText?:str, isPublic?:bool, isPublished?:enum(true, false), assetID?:int, assetTypeID?:int, taskTypeID?:int, workTypeID?:int, companyID?:int, contractID?:int, criticalityID?:int, frequencyTypeID?:int, isAllowForMailboxSender?:enum(true, false), isScheduled?:enum(true, false), isScheduleActive?:enum(true, false), taskTemplateID?:str → map<RTaskTemplatesListResult>
- `POST /TaskTemplates` — Создает шаблоны заявок. · права: TaskTemplateAdd · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTaskTemplateAddData[] → str[]
- `PUT /TaskTemplates` — Обновляет шаблоны заявок. · права: TaskTemplateUpdate · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTaskTemplateUpdateData[]
- `DELETE /TaskTemplates` — Помечает шаблоны заявок, как удаленные. · права: TaskTemplateDelete · коды: 202, 500
  ← body: str[]
- `HEAD /TaskTemplates` — Возвращает заголовок списка шаблонов заявок. · права: TaskTemlatesList · коды: 200
  ← query: searchText?:str, isPublic?:bool, isPublished?:enum(true, false), assetID?:int, taskTypeID?:int, workTypeID?:int, companyID?:int, contractID?:int, criticalityID?:int, frequencyTypeID?:int, isAllowForMailboxSender?:enum(true, false), isScheduled?:enum(true, false), isScheduleActive?:enum(true, false), startWithAssetID?:int
- `GET /TaskTemplates/download` — Возвращает архив qr-кодов в формате svg в соответствии с заданными фильтрами · права: TaskTemlatesList · paginated · коды: 200, 206
  ← query: searchText?:str, isPublic?:bool, isPublished?:enum(true, false), assetID?:int, taskTypeID?:int, workTypeID?:int, companyID?:int, contractID?:int, criticalityID?:int, frequencyTypeID?:int, isScheduled?:enum(true, false), isScheduleActive?:enum(true, false)
- `GET /TaskTemplates/{id}` — Возвращает шаблон заявки · права: TaskTemplateGet · коды: 200
  ← path: id:str → RTaskTemplatesGetResult
- `GET /TaskTemplates/{id}/assignment` — Возвращает список исполнителей, связанных с шаблоном · коды: 200, 500
  ← path: id:str → TaskTemplateAssignmentDetailsProjection
  Выполнение данного метода разрешено от **анонимного пользователя**.
- `POST /TaskTemplates/{id}/assignment` — Связывает исполнителей с шаблоном. · права: TaskTemplateUpdate · коды: 200, 201, 400, 409, 500
  ← path: id:str; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[] → TaskTemplateAssignmentMergeProjection[]
- `GET /TaskTemplates/{id}/download` — Возвращает шаблон заявки · права: TaskTemplateGet · коды: 200
  ← path: id:str
- `GET /TaskTemplates/{id}/public` — Возвращает публичный шаблон заявки по идентификатору, который вычисляется как sha256(QrCode) · коды: 200, 500
  ← path: id:str → GetPublicResult
  Выполнение данного метода разрешено от **анонимного пользователя**.
- `PUT /TaskTemplates/{id}/publish` — Публикует шаблон заявок. · права: TaskTemplatePublish · коды: 200, 202, 400, 409
  ← path: id:str; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str → str
- `GET /TaskTemplates/{id}/schedules` — Получить список сгенерированных событий шаблоной зявки · права: TaskTemplateScheduleList · paginated · коды: 200, 206
  ← path: id:str → GetSchedulesResult[]
- `POST /TaskTemplates/{id}/schedules` — Добавить / удалить шаблонные заявки для расписания · права: TaskTemplateScheduleMerge · коды: 200, 202, 400, 409
  ← path: id:str; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `PUT /TaskTemplates/{id}/unpublish` — Отменяет публикацию шаблона заявок · права: TaskTemplateUnpublish · коды: 200, 202, 400, 409
  ← path: id:str; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `DELETE /TaskTemplates/{taskTemplateID}/excludedAssets/{assetID}` — Удаляет исключенный объект у плановой заявки · права: TaskTemplateExcludedAssetDelete · коды: 202, 409
  ← path: taskTemplateID:str, assetID:int
- `PUT /TaskTemplates/{taskTemplateId}/schedules/{scheduleId}/activate` — Активация раписания · права: TaskTemplateScheduleChangeState · коды: 200, 202, 400, 409
  ← path: taskTemplateID:str, scheduleID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `POST /TaskTemplates/{taskTemplateId}/schedules/{scheduleId}/appointments` — Регенерация событий для раписания · права: ScheduleAppointmentMerge · коды: 200, 202, 400, 409
  ← path: taskTemplateID:str, scheduleID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `PUT /TaskTemplates/{taskTemplateId}/schedules/{scheduleId}/deactivate` — Деактивация раписания · права: TaskTemplateScheduleChangeState · коды: 200, 202, 400, 409
  ← path: taskTemplateID:str, scheduleID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `GET /TaskTemplates/{tasktTemplateID}/excludedAssets` — Возвращает список исключенных объектов для плановой заявки · права: TaskTemplateExcludedAssetList · paginated · коды: 200, 206
  ← path: tasktTemplateID:str → map<TaskTemplateExcludedAssetResult>

## TaskTypeDistrict
- `PUT /TaskTypeDistrict` — Изменение привязки типов заявки к участкам · права: TaskTypeDistrictMerge · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTTDMergeData[]

## TaskTypeRoutes
- `POST /TaskTypeRoutes` — Создает маршруты типов заявок · права: TaskTypeRouteAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TSTGTSRAddData[] → int[]
- `PUT /TaskTypeRoutes` — Изменяет маршрут типов заявок · права: TaskTypeRouteUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TSTGTSRUpdateData[]
- `DELETE /TaskTypeRoutes` — Удаляет маршруты типов заявок · права: TaskTypeRouteDelete · коды: 202
  ← body: int[]
- `DELETE /TaskTypeRoutes/{id}` — Удаляет маршрут типа заявки · права: TaskTypeRouteDelete · коды: 202, 409
  ← path: id:int

## TaskTypes
- `GET /TaskTypes` — Возвращает список типов заявок, доступных пользователю. Доступность определяется привязкой пользователя к участкам. · права: TaskTypesList · paginated · коды: 200, 206, 500
  ← query: companyID?:int, districtID?:int, assetID?:int, workTypeID?:int → map<RTaskTypesListResult>
- `POST /TaskTypes` — Создает тип заявки · права: TaskTypeAdd · коды: 200, 201, 400, 409
  ← query: relatedToAnyWorkType?:bool, relatedToAnyWorkType?:enum(true, false); header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTaskTypeAddData[] → int[]
- `PUT /TaskTypes` — Изменяет типы заявок · права: TaskTypeUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTaskTypeUpdateData[]
- `DELETE /TaskTypes` — Помечает типы заявок, как удаленные · права: TaskTypeDelete · коды: 202
  ← body: int[]
- `GET /TaskTypes/{id}` — Возвращает тип заявки · права: TaskTypeGet · коды: 200
  ← path: id:int → RTaskTypesListResult
- `DELETE /TaskTypes/{id}` — Помечает тип заявки как удаленный · права: TaskTypeDelete · коды: 202, 409
  ← path: id:int
- `GET /TaskTypes/{id}/districts` — Метод получения участков для вида работ · права: TaskTypeDistrictList · paginated · коды: 202, 206
  ← path: id:int → map<TaskTypeDistrictList>
- `GET /TaskTypes/{id}/workTypes` — Возвращает список относящихся к типу задачи видов работ · права: TaskTypesList · paginated · коды: 202, 206
  ← path: id:int → IdNameEntityOfShort[]
- `POST /TaskTypes/{id}/workTypes` — Привязать список видов работ к типу задачи · права: TaskTypeUpdate · коды: 200, 400, 409
  ← path: id:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `DELETE /TaskTypes/{id}/workTypes` — Удалить привязку видов работ к типу задачи · права: TaskTypeUpdate · коды: 200
  ← path: id:int; body: int[]
- `GET /TaskTypes/{taskTypeID}/route` — Возвращает маршрут типа заявки · права: TaskTypeRouteGet · коды: 200
  ← path: taskTypeID:int → RouteResult

## TaskWatchLists
- `POST /TaskWatchLists` — добавляет пользователей в watchlist по заявкам · права: TaskWatchListAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfInt[] → RTWLAddResult[]
- `DELETE /TaskWatchLists` — Исключает пользователей из watchlist'а по заявкам · права: TaskWatchListDelete · коды: 202
  ← body: TaskActionDataOfInt[]

## Tasks
- `GET /Tasks` — Возвращает список заявок, доступных пользователю. · права: TasksList · paginated · коды: 200, 206
  ← query: searchText?:str, isRated?:enum(true, false), requestedBy?:int, assignedTo?:int, approvalWith?:int, escalatedTo?:int, assetID?:int, startWithAssetID?:int, taskID?:int, taskNumber?:str, taskTypeID?:int, workTypeID?:int, taskStageID?:int, taskStatusID?:int, creationFrom?:datetime, creationTill?:datetime, assignationFrom?:datetime, assignationTill?:datetime, completionFrom?:datetime, completionTill?:datetime, closingFrom?:datetime, closingTill?:datetime, deadlineFrom?:datetime, deadlineTill?:datetime, isClosed?:enum(true, false), isFavourite?:enum(true, false), isCompleted?:enum(true, false), isAssigned?:enum(true, false), isDeleted?:enum(true, false), isOutdated?:enum(true, false), companyID?:int, contractID?:int, criticalityID?:int, orderBy?:int, sortDirection?:int, pointNorthEast?:coordinate, pointSouthWest?:coordinate, pointCenter?:coordinate, radius?:float, geoHash?:str, ratingCriteriaId?:int, taskTemplateID?:str, requestMethodID?:int, hasAssigneeCheckedIn?:enum(true, false), isScheduled?:enum(true, false), topLevelTasksForHierarchy?:enum(true, false), assetTypeID?:int, assetClassID?:int, districtID?:int, assetResponsibleUserID?:int, branchID?:int, erpID?:str, parentID?:int, assetSchemaID?:int, attributeValues?:str, lastModifiedFrom?:datetime, lastModifiedTill?:datetime, contactID?:int, payeeCompanyID?:int → map<RTListResult>
- `POST /Tasks` — Создаёт заявку · права: TaskAdd · коды: 200, 201, 400, 409 · примеры
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTAddData → RAIdResultOfInt
- `DELETE /Tasks` — Помечает заявку как удаленную · права: TaskDelete · коды: 202
  ← body: int[] → TaskDeleteResult[]
- `HEAD /Tasks` — Возвращает заголовок списка заявок для получения количества заявок, удовлетворяющих фильтру. · права: TasksList · коды: 200
  ← query: searchText?:str, isRated?:enum(true, false), requestedBy?:int, assignedTo?:int, approvalWith?:int, escalatedTo?:int, assetID?:int, startWithAssetID?:int, taskID?:int, taskNumber?:str, taskTypeID?:int, workTypeID?:int, taskStageID?:int, taskStatusID?:int, creationFrom?:datetime, creationTill?:datetime, assignationFrom?:datetime, assignationTill?:datetime, completionFrom?:datetime, completionTill?:datetime, closingFrom?:datetime, closingTill?:datetime, deadlineFrom?:datetime, deadlineTill?:datetime, isClosed?:enum(true, false), isFavourite?:enum(true, false), isCompleted?:enum(true, false), isAssigned?:enum(true, false), isDeleted?:enum(true, false), isOutdated?:enum(true, false), companyID?:int, contractID?:int, criticalityID?:int, orderBy?:int, sortDirection?:int, pointNorthEast?:coordinate, pointSouthWest?:coordinate, pointCenter?:coordinate, radius?:float, geoHash?:str, ratingCriteriaId?:int, taskTemplateID?:str, requestMethodID?:int, hasAssigneeCheckedIn?:enum(true, false), isScheduled?:enum(true, false), assetTypeID?:int, assetClassID?:int, erpID?:str, parentID?:int, branchID?:int, assetSchemaID?:int, contactID?:int
- `GET /Tasks/changeTypes` — Возвращает список поддерживаемых в логировании разделов (Tab) и секций этих разделов (Sections) · права: TaskGet · коды: 200, 500
  → ChangeTypeResult[]
- `PUT /Tasks/completedWorks/attributes` — Устанавливает результаты для доп.полей по выполненной работе по заявкам · права: CompletedWorkAttributeMerge · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKCWAActionDataOfWORKCWAAttributeData[] → WORKCWAActionDataOfWORKCWAAttributeData[]
- `DELETE /Tasks/completedWorks/attributes` — Помечает атрибуты выполенной работы заявки удаленные · права: CompletedWorkAttributeDelete · коды: 202
  ← body: WORKCWAActionDataOfShort[]
- `POST /Tasks/completedWorks/materials` — Добавляет израсходованные материалы к выполненной работе для заявки · права: CompletedWorkMaterialAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfCompletedWorkMaterialDataOfMaterial[] → CompletedWorkMaterialPost[]
- `PUT /Tasks/completedWorks/materials` — Изменяет израсходованные материалы у выполненной работы для заявки · права: CompletedWorkMaterialUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfCompletedWorkMaterialDataOfMaterial[]
- `DELETE /Tasks/completedWorks/materials` — Удаляет материалы у выполненных работ по заявке · права: CompletedWorkMaterialDelete · коды: 202, 409
  ← body: TaskActionDataOfCompletedWorkMaterialDataOfMaterialDelete[]
- `POST /Tasks/completedWorks/report/attachment/upload/fromBody` — Загружает файл на файловый сервер и привязывает его к выполненной работе. Данные будут получены из тела запроса. · права: CompletedWorkReportAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: CompletedWorkReportBodyUploadData → RCWRAUploadResult
- `POST /Tasks/completedWorks/report/attachment/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к выполненной работе. Данные будут получены из формы. · права: CompletedWorkReportAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← query: TaskID?:int, JobTitle?:str, Signatory?:str, Description?:str, IsPublic?:bool, IsIgnorePossibleDuplication?:bool, Roles?:int[], Coordinate?:str, FileName?:str, ContentType?:str, Uid?:uuid, ContentStream.CanRead?:bool, ContentStream.CanSeek?:bool, ContentStream.CanWrite?:bool, ContentStream.Capacity?:int, ContentStream.Length?:int, ContentStream.Position?:int, ContentStream.CanTimeout?:bool, ContentStream.ReadTimeout?:int, ContentStream.WriteTimeout?:int, Md5Hash?:str, ContentLength?:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { File: file } → RCWRAUploadResult
- `POST /Tasks/completedWorks/technicians` — Добавляет исполнителей к выполненным работам по заявке · права: CompletedWorkTechnicianAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfCompletedWorkTechnicianDataOfTechnician[] → CompletedWorkTechnicianPost[]
- `PUT /Tasks/completedWorks/technicians` — Изменяет исполнителей у выполненных работы по заявке · права: CompletedWorkTechnicianUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskActionDataOfCompletedWorkTechnicianDataOfTechnician[]
- `DELETE /Tasks/completedWorks/technicians` — Удаляет исполнителей у выполненных работ по заявке · права: CompletedWorkMaterialDelete · коды: 202, 409
  ← body: TaskActionDataOfCompletedWorkTechnicianDataOfInt[]
- `GET /Tasks/count` — Возвращает количество заявок по дням · права: TasksList · коды: 200
  ← query: dateFrom?:datetime, dateTill?:datetime, searchText?:str, isRated?:enum(true, false), requestedBy?:int, assignedTo?:int, approvalWith?:int, escalatedTo?:int, assetID?:int, startWithAssetID?:int, taskID?:int, taskNumber?:str, taskTypeID?:int, workTypeID?:int, taskStageID?:int, taskStatusID?:int, creationFrom?:datetime, creationTill?:datetime, assignationFrom?:datetime, assignationTill?:datetime, completionFrom?:datetime, completionTill?:datetime, closingFrom?:datetime, closingTill?:datetime, deadlineFrom?:datetime, deadlineTill?:datetime, isClosed?:enum(true, false), isFavourite?:enum(true, false), isCompleted?:enum(true, false), isAssigned?:enum(true, false), isDeleted?:enum(true, false), isOutdated?:enum(true, false), companyID?:int, contractID?:int, criticalityID?:int, orderBy?:int, sortDirection?:int, pointNorthEast?:coordinate, pointSouthWest?:coordinate, pointCenter?:coordinate, radius?:float, geoHash?:str, ratingCriteriaId?:int, taskTemplateID?:str, requestMethodID?:int, hasAssigneeCheckedIn?:enum(true, false), isScheduled?:enum(true, false), assetTypeID?:int, assetClassID?:int, districtID?:int, assetResponsibleUserID?:int, branchID?:int, erpID?:str, parentID?:int → map<ListCountResult>
- `GET /Tasks/groupBy/geoHash` — Возвращает краткий список заявок, сгрупированных по хэш-коду геоообласти (кластеризация) · права: TasksList · коды: 200
  ← query: searchText?:str, zoomLevel?:float, disableClustering?:bool, clusteringMode?:ClusteringMode, requestedBy?:int, assignedTo?:int, approvalWith?:int, escalatedTo?:int, assetID?:int, startWithAssetID?:int, taskID?:int, taskNumber?:str, taskTypeID?:int, workTypeID?:int, taskStageID?:int, taskStatusID?:int, creationFrom?:datetime, creationTill?:datetime, assignationFrom?:datetime, assignationTill?:datetime, completionFrom?:datetime, completionTill?:datetime, closingFrom?:datetime, closingTill?:datetime, deadlineFrom?:datetime, deadlineTill?:datetime, isClosed?:enum(true, false), isFavourite?:enum(true, false), isCompleted?:enum(true, false), isAssigned?:enum(true, false), isDeleted?:enum(true, false), isOutdated?:enum(true, false), companyID?:int, contractID?:int, criticalityID?:int, orderBy?:int, sortDirection?:int, pointNorthEast?:coordinate, pointSouthWest?:coordinate, pointCenter?:coordinate, radius?:float, geoHash?:str, taskTemplateID?:str, requestMethodID?:int, disableClustering?:enum(true, false), clusteringMode?:any → TaskGroupByResultOfClusterResult[]
- `GET /Tasks/new/meta` — Возвращает метаданные для формы заявки. · права: TaskMetadataGet · коды: 200, 500
  ← query: taskTypeID?:int[] → map<TaskTypeFormMetadataResult>
- `PUT /Tasks/restore` — Воскрешает удаленные заявки · права: TaskRestore · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `GET /Tasks/short` — Возвращает краткий список заявок, доступных пользователю. · права: TasksList · paginated · коды: 200, 206
  ← query: searchText?:str, isRated?:enum(true, false), requestedBy?:int, assignedTo?:int, approvalWith?:int, escalatedTo?:int, assetID?:int, startWithAssetID?:int, taskID?:int, taskNumber?:str, taskTypeID?:int, workTypeID?:int, taskStageID?:int, taskStatusID?:int, creationFrom?:datetime, creationTill?:datetime, assignationFrom?:datetime, assignationTill?:datetime, completionFrom?:datetime, completionTill?:datetime, closingFrom?:datetime, closingTill?:datetime, deadlineFrom?:datetime, deadlineTill?:datetime, isClosed?:enum(true, false), isFavourite?:enum(true, false), isCompleted?:enum(true, false), isAssigned?:enum(true, false), isDeleted?:enum(true, false), isOutdated?:enum(true, false), companyID?:int, contractID?:int, criticalityID?:int, orderBy?:int, sortDirection?:int, pointNorthEast?:coordinate, pointSouthWest?:coordinate, pointCenter?:coordinate, radius?:float, geoHash?:str, ratingCriteriaId?:int, taskTemplateID?:str, requestMethodID?:int, hasAssigneeCheckedIn?:enum(true, false), isScheduled?:enum(true, false), branchID?:int, assetTypeID?:int, assetClassID?:int, erpID?:str, parentID?:int, assetSchemaID?:int, contactID?:int → map<ListShortResult>
- `GET /Tasks/stages/next` — Возвращает список доступных стадий, на котрые могут быть переведены заявки из списка. · права: TaskStagesList · коды: 200, 500
  ← query: id?:int[] → map<ListStagesResult>
- `GET /Tasks/{taskID}` — Возвращает детальные сведения по заявке · права: TaskGet · коды: 200
  ← path: taskID:int; query: taskSnapshotID?:int, includeSchedule?:bool → DetailedInfoResult
- `PUT /Tasks/{taskID}` — Изменяет заявку · права: TaskUpdate · коды: 200, 202, 400, 409, 422
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTUpdateData
- `PATCH /Tasks/{taskID}` — Обновляет отдельные поля в заявке · права: TaskUpdate · коды: 202
  ← path: taskID:int; body: PatchData[]
- `DELETE /Tasks/{taskID}` — Помечает заявку как удаленную · права: TaskDelete · коды: 202
  ← path: taskID:int → TaskDeleteResult[]
- `GET /Tasks/{taskID}/assignments` — Возвращает историю назначения заявки · права: TaskAssignmentHistoryList · paginated · коды: 200, 206, 500
  ← path: taskID:int → ListAssignmentHistoryResult
- `GET /Tasks/{taskID}/attachment/{attachmentID}` — Прикрепленный файл к заявке
<param name="taskID">Идентификатор заявки</param><param name="attachmentID">Идентификатор прикрепленного файла к заявке</param><param name="thumbnailSize">Размер эскиза (будет возвращен ближайший больший эскиз из доступных)</param> · права: TaskAttachmentGet · коды: 200, 500
  ← path: taskID:int, attachmentID:int; query: thumbnailSize?:int → GetAttachmentResult
- `GET /Tasks/{taskID}/attachments` — Список прикрепленных файлов к заявке
<param name="taskID">Идентификатор заявки</param><param name="thumbnailSize">Размер эскиза (будет возвращен ближайший больший эскиз и доступных)</param> · права: TaskAttachmentsList · paginated · коды: 200, 206, 500
  ← path: taskID:int; query: thumbnailSize?:int → map<RCListAttachmentResult>
- `GET /Tasks/{taskID}/attachments/{attachmentID}` — Возвращает TemporaryRedirect на временную ссылку для скачки файла · права: TaskAttachmentDownload · paginated · коды: 206, 303
  ← path: taskID:int, attachmentID:int; query: thumbnailSize?:int, noRedirect?:bool
- `GET /Tasks/{taskID}/attributes` — Возвращает доп.поля по заявке · права: TaskAttributesList · paginated · коды: 200, 206
  ← path: taskID:int; query: isForActualTaskStageOnly?:bool → AttributeResult[]
- `POST /Tasks/{taskID}/autoStaginging` — Активирует запланированный автоматический переход по стадиям заявки · права: TaskStageMoverTerminate · paginated · коды: 200, 202, 206, 400, 404, 409
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `DELETE /Tasks/{taskID}/autoStaginging` — Прекращает запланированный автоматический переход по стадиям заявки · права: TaskStageMoverTerminate · paginated · коды: 200, 206, 404
  ← path: taskID:int
- `GET /Tasks/{taskID}/changes` — Возвращает историю изменения заявки · права: TaskGet · paginated · коды: 200, 206, 500
  ← path: taskID:int; query: dateRangeFrom?:datetime, dateRangeTill?:datetime, userID?:int, tab?:str, section?:str → HistoryResult[]
- `GET /Tasks/{taskID}/checkCompanyCodeUsed` — Возвращает информацию используется ли код компании при генерации номера заявки · права: IfUsedInTaskNumberGet · коды: 200
  ← path: taskID:int → bool
- `GET /Tasks/{taskID}/checkLists` — Возвращает список чек-листов в заявке · права: TaskCheckListsList · paginated · коды: 200, 206
  ← path: taskID:int → map<TaskCheckListResult>
- `POST /Tasks/{taskID}/checkLists` — Добавляет чек-листы к заявке · права: TaskCheckListAdd · коды: 200, 201, 400, 409
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTCLAddData[] → RTCLPostResult[]
- `DELETE /Tasks/{taskID}/checkLists` — Помечает чек-листы заявки как удаленные · права: TaskCheckListDelete · коды: 202
  ← path: taskID:int; body: int[]
- `POST /Tasks/{taskID}/checkLists/{taskCheckListID}` — Добавляет чек-лист к заявке · права: TaskCheckListAdd · коды: 200, 201, 400, 409
  ← path: taskID:int, taskCheckListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str → RTCLPostResult[]
- `DELETE /Tasks/{taskID}/checkLists/{taskCheckListID}` — Помечает чек-лист заявки как удаленный · права: TaskCheckListDelete · коды: 202
  ← path: taskID:int, taskCheckListID:int
- `GET /Tasks/{taskID}/checkLists/{taskCheckListID}/results` — Возвращает результаты чек-листа для заявки · права: TaskCheckListResultsList · paginated · коды: 200, 206
  ← path: taskID:int, taskCheckListID:int → map<TaskCheckListResultResult>
- `PUT /Tasks/{taskID}/checkLists/{taskCheckListID}/results` — Устанавливает результаты для элементов чек-листа заявки · права: TaskCheckListResultSet · коды: 200, 202, 400, 409
  ← path: taskID:int, taskCheckListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTCLRUpdateData[] → RTCLRPostResult[]
- `DELETE /Tasks/{taskID}/checkLists/{taskCheckListID}/results` — Помечает результы чек-листа заявки как удаленные · права: TaskCheckListResultDelete · коды: 202
  ← path: taskID:int, taskCheckListID:int; body: int[]
- `GET /Tasks/{taskID}/checkLists/{taskCheckListID}/results/attachments` — Возвращает список файлов прикрепленных к пункту чек-листа по заявке · права: TaskCheckListResultAttachmentList · paginated · коды: 200, 206, 400
  ← path: taskID:int, taskCheckListID:int, taskCheckListResultID:int; query: thumbnailSize?:int → map<RCListAttachmentResult>
- `GET /Tasks/{taskID}/checkLists/{taskCheckListID}/results/v2` — Возвращает результаты чек-листа для заявки · права: TaskCheckListResultsList · paginated · коды: 200, 206
  ← path: taskID:int, taskCheckListID:int → map<TaskCheckListResultV2Result>
- `PUT /Tasks/{taskID}/checkLists/{taskCheckListID}/results/v2` — Устанавливает результаты для элементов чек-листа заявки · права: TaskCheckListResultSet · коды: 200, 202, 400, 409
  ← path: taskID:int, taskCheckListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: UpdateDataV2[] → RTCLRPostResult[]
- `GET /Tasks/{taskID}/checkLists/{taskCheckListID}/results/{taskCheckListResultID}/attachments` — Возвращает список файлов прикрепленных к пункту чек-листа по заявке · права: TaskCheckListResultAttachmentList · paginated · коды: 200, 206, 400
  ← path: taskID:int, taskCheckListID:int, taskCheckListResultID:int; query: thumbnailSize?:int → map<RCListAttachmentResult>
- `GET /Tasks/{taskID}/checkLists/{taskCheckListID}/results/{taskCheckListResultID}/attachments/{attachmentID}` — Получает информацию о прикрепленном к чек-листу по завке файле · права: TaskCheckListResultAttachmentGet · коды: 200, 204, 500
  ← path: taskID:int, taskCheckListID:int, taskChecklistResultID:int, attachmentID:int
- `POST /Tasks/{taskID}/checkLists/{taskCheckListID}/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к чек-листу по заявке. Данные будут получены из формы. · права: TaskCheckListResultAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← path: taskID:int, taskCheckListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { Attachments?: TaskCheckListResultAttachment[] /* Вложения в чек- листе по заявке */, TaskCheckListID?: int /* Идентификатор чек- листа по заявке */, TaskCheckListResultID?: int /* Идентификатор результата чек- листа по заявке */ } → RTCLRAUploadResult
- `PUT /Tasks/{taskID}/complete` — Помечает заявку, как выполненную · права: TaskComplete · коды: 200, 202, 400, 404, 409
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTCAddData
- `GET /Tasks/{taskID}/completedWorks` — Возвращает список выполненных работ по заявке · права: CompletedWorkList · paginated · коды: 200, 206, 500
  ← path: taskID:int → CompletedWorkResult[]
- `GET /Tasks/{taskID}/completedWorks/attachments` — Возвращает список вложенных файлов во все выполненные работы в заявке · права: CompletedWorkAttachmentList · paginated · коды: 200, 206, 500
  ← path: taskID:int; query: thumbnailSize?:int → ListAttachmentForCompletedWorkResult[]
- `GET /Tasks/{taskID}/completedWorks/attributes` — Возвращает доп.поля для выполненных работ по заявке · права: CompletedWorkAttributeList · paginated · коды: 200, 206
  ← path: taskID:int; query: completedWorkID?:int → CompletedWorkAttributeResult[]
- `GET /Tasks/{taskID}/completedWorks/materials` — Список израсходованных материалов для выполненных работ по заявке · права: CompletedWorkMaterialsList · paginated · коды: 200, 204, 206, 500
  ← path: taskID:int → map<CompletedWorkMaterialResult>
- `GET /Tasks/{taskID}/completedWorks/materialsWithCodes` — Список израсходованных материалов для выполненных работ по заявке (включая коды маркировки). · права: CompletedWorkMaterialsList · paginated · коды: 200, 204, 206, 500
  ← path: taskID:int → map<CompletedWorkMaterialResult>
- `GET /Tasks/{taskID}/completedWorks/report/attachment` — Получает подпись к акту выполненной работы · права: CompletedWorkReportAttachmentGet · коды: 200, 204, 500
  ← path: taskID:int
- `POST /Tasks/{taskID}/completedWorks/report/attachment/v2/{attachmentID}` — Добавляет загруженный ранее вложенный файл к акту выполненной работы · права: CompletedWorkReportAttachmentAdd · коды: 200, 201, 400, 409, 500
  ← path: taskID:int, attachmentID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: AddSignedData
- `POST /Tasks/{taskID}/completedWorks/report/attachment/{attachmentID}` — Добавляет загруженный ранее вложенный файл к акту выполненной работы · права: CompletedWorkReportAttachmentAdd · коды: 200, 201, 400, 409, 500
  ← path: taskID:int, attachmentID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `DELETE /Tasks/{taskID}/completedWorks/report/attachment/{attachmentID}` — Помечает прикрепленный файл к акту выполненной работы как удаленный · права: CompletedWorkReportAttachmentDelete · коды: 202, 500
  ← path: taskID:int, attachmentID:int
- `GET /Tasks/{taskID}/completedWorks/technicians` — Список исполнителей для выполненных работ по заявке · права: CompletedWorkTechnicianList · коды: 200, 204
  ← path: taskID:int → CompletedWorkTechnicianResult
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/attachments` — Возвращает список вложенных файлов по выполненной работе в заявке · права: CompletedWorkAttachmentList · paginated · коды: 200, 206, 500
  ← path: taskID:int, completedWorkID:int; query: thumbnailSize?:int → ListAttachmentForCompletedWorkResult[]
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/attachments/{attachmentID}` — Возвращает TemporaryRedirect на временную ссылку для скачки файла · права: CompletedWorkAttachmentDownload · paginated · коды: 206, 303, 500
  ← path: taskID:int, attachmentID:int, completedWorkID:int; query: thumbnailSize?:int, noRedirect?:bool
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes` — Возвращает доп.поля для выполненной работы по заявке · права: CompletedWorkAttributeList · paginated · коды: 200, 206
  ← path: taskID:int, completedWorkID:int → CompletedWorkAttributeResult[]
- `PUT /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes` — Устанавливает результаты для доп.полей по выполненной работе по заявке · права: CompletedWorkAttributeMerge · коды: 200, 202, 400, 409
  ← path: taskID:int, completedWorkID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKCWAAttributeData[] → CompletedWorkAttributeMergeResult[]
- `DELETE /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes` — Помечает атрибуты выполенной работы заявки удаленный · права: CompletedWorkAttributeDelete · коды: 202
  ← path: taskID:int, completedWorkID:int; body: int[]
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes/attachments` — Возвращает список файлов прикрепленных к атрибутам выполенной работы по заявке · права: CompletedWorkAttributeAttachmentList · paginated · коды: 200, 206, 400
  ← path: taskID:int, completedWorkID:int; query: thumbnailSize?:int, attributeID?:int → map<RCWAAListAttachmentResult[]>
- `DELETE /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes/{attributeID}` — Помечает атрибут выполенной работы заявки удаленный · права: CompletedWorkAttributeDelete · коды: 202
  ← path: taskID:int, completedWorkID:int, attributeID:int
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/attributes/{attributeID}/attachments` — Возвращает список файлов прикрепленных к атрибуту выполненной работы по заявке · права: CompletedWorkAttributeAttachmentList · paginated · коды: 200, 206, 400
  ← path: taskID:int, completedWorkID:int, attributeID:int; query: thumbnailSize?:int → map<RCWAAListAttachmentResult[]>
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/materials` — Список израсходованных материалов для выполненной работы по заявке · права: CompletedWorkMaterialsList · коды: 200, 204
  ← path: taskID:int, completedWorkID:int → CompletedWorkMaterialResult
- `DELETE /Tasks/{taskID}/completedWorks/{completedWorkID}/materials` — Удаляет материалы у выполненной работы по заявке · права: CompletedWorkMaterialDelete · коды: 202, 409
  ← path: taskID:int, completedWorkID:int; body: MaterialDelete
- `GET /Tasks/{taskID}/completedWorks/{completedWorkID}/technicians` — Список исполнителей для выполненной работы по заявке · права: CompletedWorkTechnicianList · коды: 200, 204
  ← path: taskID:int, completedWorkID:int → CompletedWorkTechnicianResult
- `DELETE /Tasks/{taskID}/completedWorks/{completedWorkID}/technicians` — Удаляет исполнителей у выполненной работы по заявке · права: CompletedWorkMaterialDelete · коды: 202, 409
  ← path: taskID:int, completedWorkID:int; body: int[]
- `POST /Tasks/{taskID}/completedWorks/{completedWorkID}/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к чек-листу по заявке. Данные будут получены из формы. · права: CompletedWorkAttributeAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← path: taskID:int, completedWorkID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { Attachments?: CompletedWorkAttributeAttachment[] /* Вложения в атрибуте выполненной работы по заявке */, AttributeID?: int /* Идентификатор атрибута выполненной работы по заявке */, CompletedWorkID?: int /* Идентификатор выполненной работы по заявке */ } → RCWAUploadResult
- `GET /Tasks/{taskID}/completedWorks/{id}` — Получает информацию о выполненной работе по заявкам · права: CompletedWorkGet · коды: 200, 500
  ← path: taskID:int, id:int → CompletedWorkResult[]
- `GET /Tasks/{taskID}/contacts` — Возвращает список контактов заявки · права: TaskContactsList · paginated · коды: 200, 206, 400
  ← path: taskID:int → map<RTCListResult>
- `GET /Tasks/{taskID}/contacts/{contactID}` — Возвращает контакт заявки · права: TaskContactGet · коды: 200
  ← path: taskID:int, contactID:int → RTCGetResult
- `DELETE /Tasks/{taskID}/contacts/{contactID}` — Удаляет контактное лицо у заявки · права: TaskContactDelete · коды: 202, 409
  ← path: taskID:int, contactID:int
- `POST /Tasks/{taskID}/conversation` — Добавляет сообщения по заявкам. · права: TaskConversationAdd · коды: 200, 201, 400, 409, 500
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: TaskConversationData → RTCAddResult[]
- `POST /Tasks/{taskID}/conversation/upload/fromForm` — Загружает файл на файловый сервер и привязывает его к сообщению по заявке. Данные будут получены из формы. · права: TaskConversationAttachmentUpload · коды: 200, 201, 400, 409, 500
  ← path: taskID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: { Attachments?: TaskConversationAttachment[] /* Вложения в сообщение по заявке */, IsExternal?: bool /* Чат с командой или Заказчиком */, Message?: str /* Сообщение по заявке */ } → RTCUploadResult
- `GET /Tasks/{taskID}/conversations` — Возвращает сообщения по заявке
<param name="taskID">Идентификатор заявки</param><param name="thumbnailSize">Размер эскиза (будет возвращен ближайший больший эскиз и доступных)</param><param name="searchText">Текст для поиска в сообщениях по заявке</param> · права: TaskConversationsList · paginated · коды: 200, 206
  ← path: taskID:int; query: thumbnailSize?:int, searchText?:str, isRead?:enum(true, false) → TaskMessage[]
- `HEAD /Tasks/{taskID}/conversations` — Возвращает заголовок списка сообщений по заявке
(для получения количества сообщений, удовлетворяющих условиям фильтрации)
<param name="taskID">Идентификатор заявки</param><param name="searchText">Текст для поиска в сообщениях по заявке</param> · права: TaskConversationsList · коды: 200
  ← path: taskID:int; query: searchText?:str, isRead?:enum(true, false), isExternal?:enum(true, false)
- `GET /Tasks/{taskID}/conversations/{taskConversationID}` — Возвращает сообщение по заявке
<param name="taskID">Идентификатор заявки</param><param name="taskConversationID">Размер эскиза (будет возвращен ближайший больший эскиз и доступных)</param><param name="thumbnailSize">Размер эскиза (будет возвращен ближайший больший эскиз и доступных)</param> · права: TaskConversationGet · paginated · коды: 200, 206
  ← path: taskID:int, taskConversationID:int; query: thumbnailSize?:int → TaskMessage
- `GET /Tasks/{taskID}/conversations/{taskConversationID}/attachments/{attachmentID}` — Возвращает TemporaryRedirect на временную ссылку для скачки файла · права: TaskConversationAttachmentDownload · paginated · коды: 206, 303, 500
  ← path: taskID:int, attachmentID:int, taskConversationID:int; query: thumbnailSize?:int, noRedirect?:bool
- `GET /Tasks/{taskID}/conversations/{taskConversationID}/delivery` — Возвращает информацию по доставке и прочтению сообщения по заявке.
<param name="taskID">Идентификатор заявки</param><param name="taskConversationID">Идентификатор сообщения</param> · права: TaskConversationDeliveryList · paginated · коды: 200, 206, 500
  ← path: taskID:int, taskConversationID:int → ListConversationDeliveryResult[]
- `GET /Tasks/{taskID}/materials` — Возвращает список необходимых материалов для заявки · права: TaskMaterialsList · paginated · коды: 200, 206
  ← path: taskID:int → map<RTMListResult>
- `GET /Tasks/{taskID}/meta` — Возвращает метаданные для формы заявки. · права: TaskMetadataGet · коды: 200, 500
  ← path: taskID:int → TaskTypeFormMetadataResult
- `GET /Tasks/{taskID}/ratings` — Возвращает отзывы/рейтинги инжененров по заявке. · права: TaskTechnicianRatingList · paginated · коды: 200, 206, 500
  ← path: taskID:int → RatingResult[]
- `GET /Tasks/{taskID}/ratings/avg` — Возвращает отзывы/рейтинги инжененров по заявке. · права: TaskTechnicianRatingList · paginated · коды: 200, 206, 500
  ← path: taskID:int → RatingResult[]
- `GET /Tasks/{taskID}/skills` — Возвращает список навыков заявки · права: TaskSkillList · paginated · коды: 200, 206, 500
  ← path: taskID:int → map<TaskSkillResult>
- `GET /Tasks/{taskID}/stages` — Возвращает историю перемещения заявки по стадиям. · права: TaskStagingHistoryList · paginated · коды: 200, 206, 500
  ← path: taskID:int; query: includeChangeset?:bool, actionLocationState?:ActionLocationState → ListStagingHistoryResult
- `GET /Tasks/{taskID}/stages/next` — Возвращает список доступных стадий, на котрые может быть переведена заявка. · права: TaskStagesList · paginated · коды: 200, 206, 500
  ← path: taskID:int → map<ListStagesResult>
- `GET /Tasks/{taskID}/tags` — Возвращает тэги по заявке. · права: TaskTagsList · paginated · коды: 200, 206, 500
  ← path: taskID:int → str[]
- `GET /Tasks/{taskID}/watchLists` — WatchList по заявке · права: TaskWatchListList · paginated · коды: 200, 206, 500
  ← path: taskID:int; query: searchText?:str → RTWLListResult[]
- `DELETE /Tasks/{taskId}/completedWorks/marking-codes` — Удаляет все коды маркировки по заявке (во всех выполненных работах). · права: CompletedWorkMaterialDelete · коды: 200, 204 · примеры
  ← path: taskId:int → TaskCompletedWorksMarkingCodesDeleteResult
- `GET /Tasks/{taskId}/completedWorks/{completedWorkID}/marking-codes` — Возвращает коды маркировки для выполненной работы (все материалы). · права: CompletedWorkMaterialsList · коды: 200, 204 · примеры
  ← path: taskId:int, completedWorkId:int → MarkingCodesListResult
- `POST /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/marking-codes` — Пакетная привязка кодов маркировки к материалам выбранной выполненной работы. · права: CompletedWorkMaterialUpdate · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: CompletedWorkMaterialsMarkingCodesUpsertRequest → CompletedWorkMaterialsMarkingCodesUpsertResult
- `PUT /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/marking-codes` — Пакетная перепривязка (перенос) существующих активных кодов маркировки у материалов выбранной выполненной работы. · права: CompletedWorkMaterialUpdate · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: CompletedWorkMaterialsMarkingCodesUpdateRequest → CompletedWorkMaterialsMarkingCodesUpdateResult
- `DELETE /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/marking-codes` — Пакетное удаление привязанных кодов маркировки у материалов выбранной выполненной работы. · права: CompletedWorkMaterialDelete · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int; body: CompletedWorkMaterialsMarkingCodesDeleteRequest → CompletedWorkMaterialsMarkingCodesDeleteResult
- `GET /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/{materialID}/marking-codes` — Возвращает коды маркировки для конкретного материала в выполненной работе. · права: CompletedWorkMaterialsList · коды: 200, 204 · примеры
  ← path: taskId:int, completedWorkId:int, materialId:int; query: warehouseID?:int → MarkingCodesListResult
- `POST /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/{materialID}/marking-codes` — Пакетная привязка кодов маркировки к материалу. · права: CompletedWorkMaterialUpdate · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int, materialId:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: MarkingCodesUpsertForMaterialRequest → MarkingCodesUpsertResult
- `PUT /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/{materialID}/marking-codes` — Пакетная перепривязка (перенос) существующих активных кодов маркировки на указанный материал. · права: CompletedWorkMaterialUpdate · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int, materialId:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: MarkingCodesUpdateForMaterialRequest → MarkingCodesUpdateResult
- `DELETE /Tasks/{taskId}/completedWorks/{completedWorkID}/materials/{materialID}/marking-codes` — Удаление привязанных кодов маркировки у материала. · права: CompletedWorkMaterialDelete · коды: 200, 400, 404, 409 · примеры
  ← path: taskId:int, completedWorkId:int, materialId:int; body: MarkingCodesDeleteForMaterialRequest → MarkingCodesDeleteResult
- `GET /Tasks/{taskId}/marking-codes` — Возвращает коды маркировки для заявки (все выполненные работы). · права: TaskGet · коды: 200, 204 · примеры
  ← path: taskId:int → MarkingCodesListResult

## TemplateQuickResponse
- `GET /TemplateQuickResponse` — Возвращает список быстрых ответов · права: QuickResponseList · paginated · коды: 200, 206
  ← query: searchText?:str, isDeleted?:enum(true, false), taskTypeID?:int → map<RTQRListResult>
- `POST /TemplateQuickResponse` — Создаёт новый быстрый ответ · права: QuickResponseAdd · коды: 200, 201, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTQRAddData[] → int[]
- `PUT /TemplateQuickResponse` — Обновляет быстрый ответ. · права: QuickResponseUpdate · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTQRUpdateData[]
- `DELETE /TemplateQuickResponse` — Помечает быстрые ответы, как удалённые · права: QuickResponseDelete · коды: 202, 409
  ← body: int[]
- `PUT /TemplateQuickResponse/taskTypes` — Создает или изменяет привязку быстрых ответов к типам заявок. · права: TaskTypeQuickResponseMerge · коды: 200, 202, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKTQRMergeData[]
- `GET /TemplateQuickResponse/{id}` — Возвращает быстрый ответ · права: QuickResponseGet · коды: 200
  ← path: id:int → RTQRGetResult

## UserTaskFavourites
- `POST /UserTaskFavourites` — Добавляет заявки в список избранных для текущего пользователя. · права: UserTaskFavouriteAdd · paginated · коды: 200, 201, 206, 400, 409, 500
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `DELETE /UserTaskFavourites` — Добавляет заявки в список избранных для текущего пользователя. · права: UserTaskFavouriteDelete · paginated · коды: 202, 206, 500
  ← body: int[]

## WorkTypes
- `GET /WorkTypes` — Возвращает список видов работ. · права: WorkTypeList · paginated · коды: 200, 206
  ← query: searchText?:str, assetID?:int, taskTypeID?:int, workTypeID?:int, contractID?:int, criticalityID?:int, checkListID?:int, isPublished?:enum(true, false), erpID?:str → map<RWTListResult>
- `POST /WorkTypes` — Создает вид работ · права: WorkTypeAdd · коды: 200, 201, 400, 409
  ← query: relatedToAnyTaskType?:bool, relatedToAnyAsset?:bool, relatedToAnyTaskType?:enum(true, false); header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKWTAddData[] → int[]
- `PUT /WorkTypes` — Изменяет виды работ · права: WorkTypeUpdate · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: WORKWTUpdateData[]
- `DELETE /WorkTypes` — Помечает виды работ, как удаленные · права: WorkTypeDelete · коды: 202
  ← body: int[]
- `PUT /WorkTypes/publish` — Публикует выполненные работы · права: WorkTypePublish · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `PUT /WorkTypes/unpublish` — Отменяет публикацию выполненных работы · права: WorkTypeUnpublish · коды: 200, 202, 400, 409
  ← header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `GET /WorkTypes/{id}` — Возвращает данные для вида работы. · права: WorkTypeGet · paginated · коды: 200, 206, 500
  ← path: id:int → RWTGetResult
- `DELETE /WorkTypes/{id}` — Помечает вид работ как удаленный · права: WorkTypeDelete · коды: 202, 409
  ← path: id:int
- `PUT /WorkTypes/{id}/publish` — Помечает вид работ как опубликованный · права: WorkTypePublish · коды: 200, 202, 400, 409
  ← path: id:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `GET /WorkTypes/{id}/taskTypes` — Возвращает список относящихся к виду работ типов задач · права: TaskTypesList · paginated · коды: 202, 206
  ← path: id:int → IdNameEntityOfByte[]
- `POST /WorkTypes/{id}/taskTypes` — Привязать список типов задач к виду работ · права: TaskTypeUpdate · коды: 200, 400, 409
  ← path: id:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `DELETE /WorkTypes/{id}/taskTypes` — Удалить привязку типу задач к виду работ · права: TaskTypeUpdate · коды: 200
  ← path: id:int; body: int[]
- `PUT /WorkTypes/{id}/unpublish` — Помечает вид работ как опубликованный · права: WorkTypeUnpublish · коды: 200, 202, 400, 409
  ← path: id:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `GET /WorkTypes/{parentWorkTypeID}/workTypes` — Возвращает список дочерних видов работ (вниз по графу). · права: WorkTypeList · paginated · коды: 200, 206, 500
  ← path: parentWorkTypeID:int; query: searchText?:str, assetID?:int, workTypeID?:int, contractID?:int, criticalityID?:int, checkListID?:int, isPublished?:enum(true, false) → map<RWTListResult>
- `GET /WorkTypes/{parentWorkTypeID}/workTypes/all` — Возвращает список всех дочерних видов работ (вниз по графу). · права: WorkTypeList · paginated · коды: 200, 206, 500
  ← path: parentWorkTypeID:int; query: searchText?:str, assetID?:int, workTypeID?:int, contractID?:int, criticalityID?:int, checkListID?:int, isPublished?:enum(true, false) → map<RWTListResult>
- `GET /WorkTypes/{workTypeID}/checkLists` — Возвращает список чек-листов вида работ · права: WorkTypeCheckListList · paginated · коды: 200, 206
  ← path: workTypeID:int → map<RCLGetResult[]>
- `POST /WorkTypes/{workTypeID}/checkLists` — Добавляет чек-листы к типу работ · права: WorkTypeCheckListAdd · коды: 200, 202, 400, 409
  ← path: workTypeID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str; body: int[]
- `DELETE /WorkTypes/{workTypeID}/checkLists` — Помечает чек-листы у типа работ как удаленные · права: WorkTypeCheckListDelete · коды: 202
  ← path: workTypeID:int; body: int[]
- `POST /WorkTypes/{workTypeID}/checkLists/{checkListID}` — Добавляет чек-лист к типу работ · права: WorkTypeCheckListAdd · коды: 200, 202, 400, 409
  ← path: workTypeID:int, checkListID:int; header: X-Concurrency-Stamp?:str, X-Suppress-Conflict?:str
- `DELETE /WorkTypes/{workTypeID}/checkLists/{checkListID}` — Помечает чек-лист у типа работ как удаленный · права: WorkTypeCheckListDelete · коды: 202
  ← path: workTypeID:int, checkListID:int
