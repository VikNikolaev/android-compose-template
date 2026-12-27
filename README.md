<<<<<<< HEAD
# Android Compose Template

Минимальный шаблон: Kotlin + Jetpack Compose (Material 3) + Room + Navigation Compose + DataStore + Gson + FileProvider.

## Стек
- AGP 8.7.3 · Gradle 8.9 · Kotlin 2.0.21 · KSP 2.0.21-1.0.28
- Compose BOM 2024.12.01 · Material3 · Navigation Compose 2.8.5
- Room 2.6.1 · DataStore Preferences 1.1.1 · Gson 2.11.0
- minSdk 26 · targetSdk 35 · compileSdk 35

## Использование

### 1. GitHub "Use this template"
1. На странице репозитория → **Use this template** → **Create a new repository**
2. Клонируйте: `git clone https://github.com/<you>/<new-repo>.git`
3. Откройте в Android Studio
4. `Refactor → Rename` пакет `com.example.template` → ваш (например `ru.mycompany.myapp`)
5. В `app/build.gradle.kts` измените `namespace` и `applicationId`
6. В `settings.gradle.kts` измените `rootProject.name`
7. В `res/values/strings.xml` измените `app_name`
8. В `res/values/themes.xml` и `AndroidManifest.xml` измените `Theme.Template` → `Theme.<ВашеИмя>`
9. Запустите `./gradlew wrapper` (если нет `gradle-wrapper.jar`)
10. Sync → Run

### 2. Что скопировать вручную
Бинарные файлы я не могу включить в шаблон — скопируйте из любого свежего Android Studio-проекта:
- `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.jar`
- PNG-иконки: `app/src/main/res/mipmap-hdpi/`, `mdpi/`, `xhdpi/`, `xxhdpi/`, `xxxhdpi/` — файлы `ic_launcher.png`, `ic_launcher_round.png`

Либо: создайте новый Empty Compose Activity в AS, скопируйте оттуда эти файлы.

### 3. Что добавлено / не добавлено
✅ Инфраструктура: Room (KSP), DataStore, Navigation, Gson, FileProvider, Compose, Material3
❌ Не добавлено (намеренно): ViewModel, Repository, UseCase, Entity, сеть (Retrofit/OkHttp), DI (Hilt/Koin), разрешения (закомментированы в манифесте)
=======
# android-compose-template
>>>>>>> de0963eac491696344261c2ad1b072db8eea25bf
