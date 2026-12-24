# EXPORT — схемы

> **Что здесь:** определения типов read-ответов (GET/HEAD) сервиса EXPORT. Ручки, ссылающиеся на них — `endpoints/EXPORT.md`.
> **Линза read-only:** здесь только GET/HEAD. Write-ручки (POST/PUT/PATCH/DELETE) и их типы в API **существуют**, но в эту линзу не входят — не делай из их отсутствия здесь вывода, что их нет в API.

```
type ExportRequestStatus enum(Pending, Started, Finished, Error, Retry, Cancelled)
type ExportRequestStatusResult { createdUtc?: datetime /* UTC-время создания запроса. */, errorMessage?: str /* Текст ошибки, если экспорт завершился ошибкой или был отменён. */, exportTypeCode?: str /* Тип экспорта. */, fileExpiresUtc?: datetime /* UTC-время истечения срока жизни файла. */, publicUrl?: str /* Публичная ссылка на скачивание через API (`GET .../Export/archives/{token}`). */, requestID?: int /* Внешний идентификатор запроса. */, status?: ExportRequestStatus }
type FieldResult { code?: str /* Код поля */, description?: str /* Описание поля */ }
```
