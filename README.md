# Android Compose Template

Минимальный шаблон Android-приложения на Kotlin + Jetpack Compose (Material 3)
с готовой инфраструктурой: Room, Navigation Compose, DataStore, Gson, FileProvider.

## Стек

- AGP 8.7.3 · Gradle 8.9 · Kotlin 2.0.21 · KSP 2.0.21-1.0.28
- Compose BOM 2024.12.01 · Material3 · Navigation Compose 2.8.5
- Room 2.6.1 · DataStore Preferences 1.1.1 · Gson 2.11.0
- minSdk 26 · targetSdk 35 · compileSdk 35

## Использование

1. На странице репозитория → **Use this template → Create a new repository**
2. Клонируйте и откройте в Android Studio
3. Пройдите чек-лист переименования → см. **[TEMPLATE-GUIDE.md](./TEMPLATE-GUIDE.md)**
4. Sync → Run

> ⚠️ **Не используйте Fork** — он оставляет связь с шаблоном. Для нового
> проекта нужен именно **Use this template**.

## Что внутри

✅ Compose + Material3 + тема · Room (KSP) · Navigation Compose · DataStore ·
Gson · FileProvider · adaptive-иконки (`mipmap-anydpi-v26/`)

❌ Намеренно нет: ViewModel, Repository, UseCase, Entity/DAO, сеть
(Retrofit/OkHttp), DI (Hilt/Koin), разрешения (закомментированы в манифесте)

## Документация

- **[TEMPLATE-GUIDE.md](./TEMPLATE-GUIDE.md)** — подробный workflow,
  чек-лист переименования, известные грабли