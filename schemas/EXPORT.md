# EXPORT — схемы

> **Что здесь:** определения типов запросов/ответов сервиса EXPORT. Ручки, ссылающиеся на них — `endpoints/EXPORT.md`.

```
type ANCDRangeData { fetch?: int, finishWith?: int, offset?: int, startWith?: int, unit?: str }
type BatchRequestResult { error?: str, isSuccessed?: bool /* Признак успешной постановки запроса в очередь. */, requestID?: str /* Идентификатор запроса (ExportRequest.ID). */ }
type Coordinate { latitude?: float, longitude?: float }
type DASortData { direction?: SortDirection, orderBy?: int }
type ExportFlagFilter { noData?: bool }
type ExportRequestStatus enum(Pending, Started, Finished, Error, Retry, Cancelled)
type ExportRequestStatusResult { createdUtc?: datetime /* UTC-время создания запроса. */, errorMessage?: str /* Текст ошибки, если экспорт завершился ошибкой или был отменён. */, exportTypeCode?: str /* Тип экспорта. */, fileExpiresUtc?: datetime /* UTC-время истечения срока жизни файла. */, publicUrl?: str /* Публичная ссылка на скачивание через API (`GET .../Export/archives/{token}`). */, requestID?: int /* Внешний идентификатор запроса. */, status?: ExportRequestStatus }
type FieldResult { code?: str /* Код поля */, description?: str /* Описание поля */ }
type LocationFilter { pointCenter?: Coordinate, pointNorthEast?: Coordinate, pointSouthWest?: Coordinate, radius?: float }
type PeriodResult { from?: datetime, till?: datetime }
type SortDirection enum(Ascending, Descending)
type TaskAttachmentsExportAttributeValue { from?: str /* Нижняя граница или начало периода. */, id?: int /* Идентификатор атрибута. */, till?: str /* Верхняя граница или конец периода. */, value?: str /* Точное значение. Несколько значений строки разделяются `;;`. */ }
type TaskAttachmentsExportFlagFilter { isDeleted?: bool }
type TaskAttachmentsExportJobPayload { filter?: TaskAttachmentsExportTaskFilter, flags?: TaskAttachmentsExportFlagFilter, range?: ANCDRangeData, searchText?: str /* Текст поиска заявок. */, sort?: DASortData }
type TaskAttachmentsExportTaskDeletedFlag { isDeleted?: bool /* true — только удалённые заявки, false — только неудалённые. */ }
type TaskAttachmentsExportTaskFilter { approvalWith?: int[] /* Согласующие. */, assetClasses?: int[] /* Классы объектов. */, assetResponsiblePersons?: int[] /* Ответственные за объект. */, assetSchemas?: int[] /* План-схемы. */, assetTypes?: int[] /* Типы объектов. */, assets?: int[] /* Объекты. */, assignationPeriod?: PeriodResult, assignedTo?: int[] /* Исполнители. */, attributeValues?: TaskAttachmentsExportAttributeValue[] /* Значения атрибутов. В SQL уходит как `ID`, `From`, `Till`, `Value`. */, branches?: int[] /* Ветки согласования. */, closingPeriod?: PeriodResult, companies?: int[] /* Компании заказчика. */, completionPeriod?: PeriodResult, contacts?: int[] /* Контакты. */, contracts?: int[] /* Договоры. */, creationPeriod?: PeriodResult, criticalities?: int[] /* Критичность. */, deadlinePeriod?: PeriodResult, districts?: int[] /* Участки. */, erpIDs?: str[] /* Идентификаторы во внешней системе. */, escalatedTo?: int[] /* Куда эскалирована заявка. */, exportFlags?: ExportFlagFilter, flags?: TaskAttachmentsExportTaskDeletedFlag, geoViewPort?: LocationFilter, lastModifiedPeriod?: PeriodResult, parents?: int[] /* Родительские заявки. */, payeeCompanies?: int[] /* Наши компании. */, ratingCriterias?: int[] /* Критерии оценки. */, requestMethods?: int[] /* Способы подачи. */, requestedBy?: int[] /* Кто подал заявку. */, startWithAssets?: int[] /* Объект и его дочерние объекты. */, taskFlags?: TaskFlagFilter, taskNumbers?: str[] /* Номера заявок. */, taskStages?: int[] /* Стадии заявок. */, taskStatuses?: int[] /* Статусы заявок. */, taskTemplates?: str[] /* Шаблоны заявок. */, taskTypes?: int[] /* Типы заявок. */, tasks?: int[] /* Идентификаторы заявок. */, workTypes?: int[] /* Виды работ. */ }
type TaskFlagFilter { hasAssigneeCheckedIn?: bool, isAssigned?: bool, isClosed?: bool, isCompleted?: bool, isFavourite?: bool, isOutdated?: bool, isRated?: bool, isScheduled?: bool, topLevelTasksForHierarchy?: bool }
```
