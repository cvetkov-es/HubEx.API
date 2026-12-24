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
