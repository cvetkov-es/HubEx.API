# ONBRD — схемы

> **Что здесь:** определения типов read-ответов (GET/HEAD) сервиса ONBRD. Ручки, ссылающиеся на них — `endpoints/ONBRD.md`.
> **Линза read-only:** здесь только GET/HEAD. Write-ручки (POST/PUT/PATCH/DELETE) и их типы в API **существуют**, но в эту линзу не входят — не делай из их отсутствия здесь вывода, что их нет в API.

```
type ErrorModel { arguments?: map<str>, code?: str, message?: str, traceIdentifier?: str }
type OnboardingConfigDto { isEnabled?: bool, isSystemOnboardingEnabled?: bool, isTenantOnboardingEnabled?: bool, isUserOnboardingEnabled?: bool, onboardingTypeID?: int, userID?: int }
type OnboardingStateCode enum(NotStarted, InProgress, Completed, Skipped)
type UserOnboardingConfigDto { isEnabled?: bool, isSystemOnboardingEnabled?: bool, isTenantOnboardingEnabled?: bool, isUserOnboardingEnabled?: bool, onboardingState?: OnboardingStateCode, onboardingTypeID?: int, progressJson?: str, userID?: int }
```
