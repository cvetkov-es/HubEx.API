# UI — схемы

> **Что здесь:** определения типов read-ответов (GET/HEAD) сервиса UI. Ручки, ссылающиеся на них — `endpoints/UI.md`.
> **Линза read-only:** здесь только GET/HEAD. Write-ручки (POST/PUT/PATCH/DELETE) и их типы в API **существуют**, но в эту линзу не входят — не делай из их отсутствия здесь вывода, что их нет в API.

```
type AttributeDto { id?: int, isInUse?: bool, name?: str }
type ComponentDto { code?: str, description?: str, id?: int, isInUse?: bool, isRequired?: bool }
type ComponentResult { code?: str, description?: str }
type ErrorModel { arguments?: map<str>, code?: str, message?: str, traceIdentifier?: str }
type FieldTypeEnum enum(Component, Attribute)
type IdCodeNameResultOfInt { code?: str, id?: int, name?: str }
type LayoutBlockDto { fields: LayoutFieldDto[], id?: int, index?: int, name: str }
type LayoutColumnDto { blocks: LayoutBlockDto[], id?: int, index: int }
type LayoutFieldDto { code: str, color?: str, id?: int, img?: str, index?: int, label: str, type: FieldTypeEnum }
type LayoutTaskTypeDto { id?: int, name?: str }
type LayoutTemplateDto { columns: LayoutColumnDto[], id?: int, isDefault?: bool, name?: str, taskTypes?: int[] }
type SubsystemViewProjection { description?: str, subsystemID?: int, viewCode?: str }
type TaskViewProjection { applicationID?: int, dataJson?: str, isDefault?: bool, subsystemViewCode?: str }
type TaskViewTemplateResult { code?: str, isDefault?: bool, name?: str }
type UserFilterFavouriteEntity { applicationID?: int, filterCode?: str, resource?: str, sortOrder?: int, tenantID?: int, userID?: int }
```
