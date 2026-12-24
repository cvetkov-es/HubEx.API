# ONBRD — схемы

> **Что здесь:** определения типов запросов/ответов сервиса ONBRD. Ручки, ссылающиеся на них — `endpoints/ONBRD.md`.

```
type ErrorModel { arguments?: map<str>, code?: str, message?: str, traceIdentifier?: str }
type JToken JToken[]
type OnboardingConfigDto { isEnabled?: bool, isSystemOnboardingEnabled?: bool, isTenantOnboardingEnabled?: bool, isUserOnboardingEnabled?: bool, onboardingTypeID?: int, userID?: int }
type OnboardingStateCode enum(NotStarted, InProgress, Completed, Skipped)
type UserOnboardingConfigDto { isEnabled?: bool, isSystemOnboardingEnabled?: bool, isTenantOnboardingEnabled?: bool, isUserOnboardingEnabled?: bool, onboardingState?: OnboardingStateCode, onboardingTypeID?: int, progressJson?: str, userID?: int }
type UserOnboardingProgressDto { onboardingState?: OnboardingStateCode, onboardingTypeID?: int, progress?: JToken, progressJson?: str }
type UserOnboardingResetResultDto { onboardingState?: OnboardingStateCode, onboardingTypeID?: int, userID?: int }
type UserOnboardingStateResultDto { onboardingState?: OnboardingStateCode, onboardingTypeID?: int }
```
