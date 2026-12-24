# ONBRD — примеры

> **Что здесь:** блоки примеров запросов/ответов ручек сервиса ONBRD, вынесенные из `endpoints/ONBRD.md`. Сигнатуры и типы — там же и в `schemas/ONBRD.md`.

## onboarding

### `GET /onboarding/flags`

## Пример запроса:
            
GET /onboarding/flags?onboardingTypeId=1
            
## Пример успешного ответа:
```json
{
  "onboardingTypeID": 1,
  "userID": 42,
  "isSystemOnboardingEnabled": false,
  "isTenantOnboardingEnabled": true,
  "isEnabled": true
}
```
            
Нет `isUserOnboardingEnabled` — личного флага нет, `isEnabled` считается по флагу тенанта.

### `PUT /onboarding/flags/system`

## Пример запроса:
            
PUT /onboarding/flags/system
            
```json
true
```
            
## Пример успешного ответа:
```json
true
```

### `PUT /onboarding/flags/tenant`

## Пример запроса:
            
PUT /onboarding/flags/tenant?onboardingTypeId=1
            
```json
true
```
            
## Пример успешного ответа:
```json
true
```

### `PUT /onboarding/flags/user/{userId}`

## Пример запроса:
            
PUT /onboarding/flags/user/42?onboardingTypeId=1
            
```json
false
```
            
Тело `null` снимает override. Ответ тогда 204 без тела, дальше действует флаг тенанта.
            
## Пример успешного ответа на `false`:
```json
false
```

### `PUT /onboarding/progress`

## Пример запроса:
            
PUT /onboarding/progress?onboardingTypeId=1
            
```json
{
  "onboardingState": "in_progress",
  "progress": {
    "currentStepId": "welcome",
    "completedStepIds": [],
    "schemaVersion": "1"
  }
}
```
            
## Пример успешного ответа:
```json
{
  "onboardingTypeID": 1,
  "onboardingState": "in_progress",
  "progressJson": "{\"currentStepId\":\"welcome\",\"completedStepIds\":[],\"schemaVersion\":\"1\"}"
}
```

### `POST /onboarding/reset`

## Пример запроса:
            
POST /onboarding/reset?userId=42&onboardingTypeId=1
            
## Пример успешного ответа:
```json
{
  "onboardingTypeID": 1,
  "userID": 42,
  "onboardingState": "not_started"
}
```

### `POST /onboarding/skip`

## Пример запроса:
            
POST /onboarding/skip?onboardingTypeId=1
            
## Пример успешного ответа:
```json
{
  "onboardingTypeID": 1,
  "onboardingState": "skipped"
}
```

### `GET /onboarding/status`

## Пример запроса без типа (все три типа):
            
GET /onboarding/status
            
## Пример успешного ответа:
```json
[
  {
    "onboardingTypeID": 1,
    "onboardingState": "not_started",
    "isEnabled": false,
    "isSystemOnboardingEnabled": false,
    "isTenantOnboardingEnabled": false
  },
  {
    "onboardingTypeID": 2,
    "onboardingState": "not_started",
    "isEnabled": false,
    "isSystemOnboardingEnabled": false,
    "isTenantOnboardingEnabled": false
  },
  {
    "onboardingTypeID": 3,
    "onboardingState": "not_started",
    "isEnabled": false,
    "isSystemOnboardingEnabled": false,
    "isTenantOnboardingEnabled": false
  }
]
```
            
С `onboardingTypeId=1` (или 2, или 3) ответ — массив из одного элемента этого типа.
Поля со значением null в ответ не попадают. Нет `progressJson` — прогресс пустой. Нет `isUserOnboardingEnabled` — личного флага нет, действует флаг тенанта.
