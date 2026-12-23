# TSTG — заметки практики

> **Что здесь:** проверенные практикой правила и грабли сервиса TSTG (стадии жизненного цикла заявок и переходы). Сигнатуры ручек — [endpoints/TSTG.md](../endpoints/TSTG.md).
> **Когда сюда идти:** перед чтением стадий и переходов через API.

## Грабли

⚠ `GET /TaskStages` **не пагинируется `Range`**: при окне меньше коллекции `Content-Range` называет тоталом размер окна (`items=1-10` → `items=1-10/10` при 67 стадиях), а следующее окно не продолжает выдачу — приходит `last < first` (`items=11-20` → `items=11-10/10`, `items=65-128` → `items=65-3/3`), хвост теряется молча. Истинный тотал ручка называет только при окне не меньше коллекции (`items=1-500` → `items=1-67/67`). Читать одним окном заведомо больше числа стадий тенанта; если выдача заполнила окно целиком, полнота не доказана. Сверка «записей столько же, сколько в тотале» здесь ничего не доказывает — она верна и на усечённой выдаче (2026-09-10, тенант 1).

⚠ Автопереход по таймауту (`timeoutSeconds` у перехода в `GET /TaskStageLinks`) в истории заявки записан от пользователя 1, `applicationID: 3` — см. [notes/WORK.md](WORK.md).

⚠ Обязательность доп.полей и компонентов на стадии — не требование стадии (`GET /Requirements/requirements` знает только исполнителя, чек-листы, акт и QR), а уровень доступа: `GET /TaskStageComponents/availability?roleID=…&taskStageID=…` отдаёт `attributes[]` и `components[]` с `availability.capabilityID` по ролям и типам заявок. Справочник уровней — `GET /ADM/Capabilities`: 1 `RO`, 2 `RW`, 3 `RWM` «Чтение и обязательная запись», 4 `RWE`, 5 `RWME` «Чтение и обязательная эксклюзивная запись». Без `roleID` — `409 ParameterOutOfRange`. Смену стадии обязательность не останавливает — см. [notes/WORK.md](WORK.md) (2026-12-22, тенант 151).

⚠ `GET /TaskStages/{id}` — одиночный объект `{id, name, color, messageTriggerCount, taskViewTemplate{id, name}, isShowTechnicianOnMap, action?{id, name}}`; `action` есть только у стадии с действием (стадия закрытия — `{id: 6, name: "Закрыть заявку"}`), у прочих ключа нет (2026-11-23, тенант 206, ответы в исполнениях n8n).

⚠ `POST /TSTG/TaskStages`: обязательны `name`, `color`, `taskViewTemplateID` (`409 InvalidData "The Name/Color field is required."`; без шаблона — `409 ParameterOutOfRange [TaskViewTemplateID]`). Цвет не проверяется: `#1989DF` принят и хранится как `#1989D` (`char(6)`). Имя длиннее 64 символов молча обрезается (2026-12-21, тенант 1).

⚠ `POST /TSTG/TaskStages` и `POST /TSTG/TaskStages/copy` не понимают `X-Concurrency-Stamp`: повтор с тем же стампом — `201` и вторая стадия с новым id. `POST /TSTG/TaskStageLinks` на повтор — `201`, дублей нет (2026-12-21, тенант 1).

⚠ Простая стадия, созданная `POST /TSTG/TaskStages`, компонентов формы не имеет (`GET /TaskStageComponents/availability` — `204`); копия `POST /TSTG/TaskStages/copy {sourceID, name}` несёт компоненты источника (триггеры уведомлений не копируются); `POST /TaskStageComponents/templates` `[{taskStageID, taskTypeID, taskViewTemplateID}]` заполняет стадию из шаблона (`201`, набор меньше, чем у копии). Роль в `availability` — существующая и не удалённая, иначе `404 RoleNotFound` (2026-12-21, тенант 1).

⚠ `DELETE /TSTG/TaskStages/{id}` — `202`, даже если на стадии стоит живая заявка или из неё есть переходы; повтор — `409 AlreadyDone`; `GET /TSTG/TaskStages/{id}` удалённой — `204`. `DELETE /TSTG/TaskStageLinks` `[{taskTypeID, fromTaskStageID, toTaskStageID}]` — `202`; строки в таблице остаются, API их не отдаёт (2026-12-21, тенант 1).
