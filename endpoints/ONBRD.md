# ONBRD — справочник ручек

> **Что здесь:** только read-ручки (GET/HEAD) сервиса ONBRD (HubEx ONBRD API): сигнатуры, параметры, права. Типы — schemas/ONBRD.md.
> **Когда сюда идти:** найти ручку и её вход/выход. Типы — `schemas/ONBRD.md`; грабли — `notes/ONBRD.md` (если есть).
> **Линза read-only:** здесь только GET/HEAD. Write-ручки (POST/PUT/PATCH/DELETE) и их типы в API **существуют**, но в эту линзу не входят — не делай из их отсутствия здесь вывода, что их нет в API.

Base: `{BASE_URL}/ONBRD`
> Примеры ответов вынесены в [../examples/ONBRD.md](../examples/ONBRD.md).

**Оглавление**

- onboarding — строки 14–18

## onboarding
- `GET /onboarding/flags` — Получить флаги включения онбординга · коды: 200, 409 · примеры
  ← query: onboardingTypeId?:int → OnboardingConfigDto
- `GET /onboarding/status` — Получить статус онбординга текущего пользователя · коды: 200, 409 · примеры
  ← query: onboardingTypeId?:int → UserOnboardingConfigDto[]
