# ONBRD — справочник ручек

> **Что здесь:** все ручки сервиса ONBRD (HubEx ONBRD API): сигнатуры, параметры, права. Типы — schemas/ONBRD.md.
> **Когда сюда идти:** найти ручку и её вход/выход. Типы — `schemas/ONBRD.md`; грабли — `notes/ONBRD.md` (если есть).

Base: `{BASE_URL}/ONBRD`
> Примеры ответов вынесены в [../examples/ONBRD.md](../examples/ONBRD.md).

**Оглавление**

- onboarding — строки 13–30

## onboarding
- `GET /onboarding/flags` — Получить флаги включения онбординга · коды: 200, 409 · примеры
  ← query: onboardingTypeId?:int → OnboardingConfigDto
- `PUT /onboarding/flags/system` — Обновить глобальный флаг принудительного включения онбординга · коды: 200, 400 · примеры
  ← body: bool → bool
  При `isEnabled: true` онбординг включается для всех тенантов и пользователей (effective = true). При `isEnabled: false` глобальный принудительный вкл снимается; итоговый флаг считается по tenant и user override.
- `PUT /onboarding/flags/tenant` — Обновить флаг включения онбординга на уровне тенанта · коды: 200, 400, 409 · примеры
  ← query: onboardingTypeId?:int; body: bool → bool
- `PUT /onboarding/flags/user/{userId}` — Обновить override-флаг онбординга для пользователя · коды: 200, 204, 400, 409 · примеры
  ← path: userId:int; query: onboardingTypeId?:int; body: bool → bool
- `PUT /onboarding/progress` — Сохранить прогресс онбординга · коды: 200, 400, 409 · примеры
  ← query: onboardingTypeId?:int; body: UserOnboardingProgressDto → UserOnboardingProgressDto
- `POST /onboarding/reset` — Сбросить прогресс онбординга пользователя · коды: 200, 409 · примеры
  ← query: userId?:int, onboardingTypeId?:int → UserOnboardingResetResultDto
- `POST /onboarding/skip` — Пропустить онбординг · коды: 200, 409 · примеры
  ← query: onboardingTypeId?:int → UserOnboardingStateResultDto
- `GET /onboarding/status` — Получить статус онбординга текущего пользователя · коды: 200, 409 · примеры
  ← query: onboardingTypeId?:int → UserOnboardingConfigDto[]
