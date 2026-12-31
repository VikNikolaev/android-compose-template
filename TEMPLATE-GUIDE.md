# Как применять шаблон: workflow и чек-лист изменений

Этот гайд — практическое руководство по использованию `android-compose-template`
для нового приложения. Он дополняет `README.md` и содержит все шаги, которые
нужно выполнить при старте проекта, включая известные «грабли».

---

## Часть 1. Workflow — как начать новый проект

### Шаг 1. Создать репозиторий из шаблона

1. Открыть `https://github.com/VikNikolaev/android-compose-template`
2. Нажать зелёную кнопку **Use this template → Create a new repository**
3. Ввести имя нового репозитория (можно с дефисами: `my-new-app`)
4. Выбрать public/private → **Create repository**

> ⚠️ Не используйте **Fork** — форк оставляет связь с шаблоном и предназначен
> для контрибуции в чужой проект. **Use this template** создаёт независимый
> репозиторий — то, что нужно для нового приложения.

### Шаг 2. Клонировать и открыть

```bash
git clone https://github.com/<вы>/<новый-репозиторий>.git
```

Открыть папку в Android Studio (**File → Open**).

### Шаг 3. Дождаться первичного Sync

Gradle скачает зависимости. Если появится ошибка про отсутствующий
`gradle-wrapper.jar` — выполнить в терминале:

```bash
./gradlew wrapper
```

(на Windows: `gradlew.bat wrapper`)

### Шаг 4. Переименовать пакет и проект

Это **главный шаг** — см. Часть 2 ниже. Наивное «переименовать всё через
Refactor → Rename» часто оставляет рассинхрон между `namespace`, `package`
и манифестом. Проще пройти по чек-листу.

### Шаг 5. Sync → Clean → Rebuild

```
File → Sync Project with Gradle Files
Build → Clean Project
Build → Rebuild Project
```

### Шаг 6. Запустить на эмуляторе/устройстве

Если приложение запускается и показывает `GreetingScreen` — шаблон
применён корректно. Можно приступать к разработке.

---

## Часть 2. Что и где менять

### 2.1. Базовый чек-лист переименования

Шаблон поставляется с условными именами:

| Понятие | Значение в шаблоне |
|---|---|
| Пакет | `com.example.template` |
| Имя проекта (Gradle) | `AndroidComposeTemplate` |
| Имя приложения (видимое) | `My Application` |
| Имя темы | `Theme.Template` |
| Функция темы Compose | `TemplateTheme` |

Замените их на свои. Полный список мест:

| # | Файл | Что менять | Пример |
|---|---|---|---|
| 1 | `settings.gradle.kts` | `rootProject.name` | `"QuickLifeChecker"` |
| 2 | `app/build.gradle.kts` | `namespace` | `"com.example.quicklifechecker"` |
| 3 | `app/build.gradle.kts` | `applicationId` | `"com.example.quicklifechecker"` |
| 4 | `app/build.gradle.kts` | `versionCode`, `versionName` | `1`, `"1.0"` |
| 5 | `app/src/main/AndroidManifest.xml` | `android:name` у `<activity>` | `.MainActivity` или полный путь |
| 6 | `app/src/main/AndroidManifest.xml` | `android:theme` | `@style/Theme.QuickLifeChecker` |
| 7 | `app/src/main/java/<path>/MainActivity.kt` | `package` | `com.example.quicklifechecker` |
| 8 | `app/src/main/java/<path>/ui/theme/Theme.kt` | `package` | `com.example.quicklifechecker.ui.theme` |
| 9 | `app/src/main/java/<path>/ui/theme/Color.kt` | `package` | то же |
| 10 | `app/src/main/java/<path>/ui/theme/Type.kt` | `package` | то же |
| 11 | **Путь файлов** | `app/src/main/java/com/example/template/` → `app/src/main/java/com/example/quicklifechecker/` | — |
| 12 | `app/src/main/res/values/strings.xml` | `app_name` | `"Quick LifeChecker"` |
| 13 | `app/src/main/res/values/themes.xml` | имя стиля | `Theme.QuickLifeChecker` |
| 14 | `MainActivity.kt` | `TemplateTheme { ... }` | `QuickLifeCheckerTheme { ... }` |
| 15 | `ui/theme/Theme.kt` | функция `TemplateTheme` | `QuickLifeCheckerTheme` |
| 16 | `README.md` | описание проекта | ваше |
| 17 | `app/src/main/res/mipmap-anydpi-v26/` | иконки (по желанию) | ваши |

> 💡 **Порядок важен.** Сначала переименуйте пакет в коде и Gradle,
> затем **переместите** файлы в новую папку (`Refactor → Move`), и только
> потом трогайте манифест и тему. Иначе IDE может временно показывать
> «Unresolved class», пока индексы не пересоберутся.

### 2.2. Тема и строки

`res/values/themes.xml`:

```xml
<style name="Theme.QuickLifeChecker" parent="android:Theme.Material.Light.NoActionBar" />
```

`res/values/strings.xml`:

```xml
<string name="app_name">Quick LifeChecker</string>
```

`AndroidManifest.xml` (атрибут `android:theme` у `<application>` и `<activity>`):

```xml
android:theme="@style/Theme.QuickLifeChecker"
```

> ⚠️ Имя стиля темы должно **совпадать** в `themes.xml` и в манифесте.
> Если стиль называется `Theme.QuickLifeChecker`, то в манифесте именно
> `@style/Theme.QuickLifeChecker`, а не `@style/Theme.Template`.

### 2.3. Иконки приложения

Шаблон использует **только** `mipmap-anydpi-v26/ic_launcher.xml` и
`ic_launcher_round.xml` (адаптивные иконки, `<adaptive-icon>`), плюс
векторные `drawable/ic_launcher_background.xml` и
`drawable/ic_launcher_foreground.xml`.

**Если `minSdk = 26`** (как в шаблоне) — больше ничего не нужно.

**Если опускаете `minSdk` ниже 26** — понадобятся растровые иконки
`ic_launcher.png` и `ic_launcher_round.png` в `mipmap-hdpi/`, `mipmap-mdpi/`,
`mipmap-xhdpi/`, `mipmap-xxhdpi/`, `mipmap-xxxhdpi/`.

**`<monochrome>`** (для тематических иконок Android 13+) — только в
`mipmap-anydpi-v33/`, не в `-v26`. Если добавите в `-v26`, получите
warning/error на некоторых версиях AAPT.

**Свои иконки**: проще всего через Android Studio —
правый клик на `res` → `New → Image Asset` → указать `minSdk = 26`.

### 2.4. `minSdk`, `targetSdk`, `compileSdk`

В `app/build.gradle.kts`:

```kotlin
android {
    compileSdk = 35
    defaultConfig {
        minSdk = 26        // шаблон; можно поднять
        targetSdk = 35
    }
}
```

При изменении `minSdk` помните про иконки (см. 2.3) и про доступность API
в коде. Если используете что-то из API 33+ — либо `Build.VERSION.SDK_INT`
проверки, либо `@RequiresApi`.

### 2.5. Разрешения

Все разрешения в `AndroidManifest.xml` **закомментированы**. Раскомментируйте
нужные по мере необходимости:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<!-- и т.д. -->
```

> ⚠️ `MANAGE_EXTERNAL_STORAGE` — очень чувствительное разрешение.
> Google Play заворачивает приложения, которые его запрашивают, кроме
> файловых менеджеров и бэкап-приложений. Включайте осознанно.

Разрешения, требующие рантайм-запроса (Android 6+): `CAMERA`,
`ACCESS_FINE_LOCATION`, `POST_NOTIFICATIONS` (13+), `READ_MEDIA_*` (13+).
Их недостаточно объявить в манифесте — нужно запрашивать через
`ActivityResultContracts.RequestPermission`.

### 2.6. Что уже есть и что добавить

**В шаблоне уже настроено:**
- Compose + Material3 + тема
- Room (KSP) — готовая зависимость, но без Entity/DAO
- Navigation Compose
- DataStore Preferences
- Gson
- FileProvider (`${applicationId}.fileprovider`)
- `file_paths.xml` со scoped-путями
- Правила backup / data-extraction

**Чего намеренно нет** (добавляйте по мере надобности):

| Что | Как добавить |
|---|---|
| ViewModel / Repository / UseCase | Создать пакеты и классы — обычный Kotlin |
| Entity / DAO | `@Entity`, `@Dao`, `@Database` в `data/` — Room подключён |
| DI (Hilt) | Добавить `com.google.dagger:hilt-android` + `hilt-compiler` в `libs.versions.toml` |
| DI (Koin) | `io.insert-koin:koin-android` + `koin-androidx-compose` |
| Сеть (Retrofit) | `com.squareup.retrofit2:retrofit` + `converter-gson` + OkHttp |
| Работа в фоне | `androidx.work:work-runtime-ktx` |
| UI-тесты | Уже настроены (`ui-test-junit4`, `ui-test-manifest`) |

---

## Часть 3. Известные грабли и как их обойти

Мы наступали на них при создании шаблона. Собрали здесь, чтобы вы не
повторяли.

### 3.1. `Unresolved class 'MainActivity'` после переименования

**Симптом:** манифест ссылается на `.MainActivity`, но IDE подчёркивает
`android:name` красным и пишет `Class referenced in the manifest,
<что-то>.MainActivity, was not found`.

**Причина:** `namespace` в `app/build.gradle.kts` не совпадает с реальным
`package` в `MainActivity.kt`. Когда в манифесте стоит `.MainActivity`,
Android подставляет `namespace` → ищет `{namespace}.MainActivity`.
Если `namespace` «обрезан» (например `quicklifechecker` вместо
`com.example.quicklifechecker`), класс не находится.

**Решение (любое из двух):**

**А. Привести всё к одному значению** (правильный путь):

```kotlin
// app/build.gradle.kts
android {
    namespace = "com.example.quicklifechecker"
    defaultConfig {
        applicationId = "com.example.quicklifechecker"
    }
}
```

```kotlin
// MainActivity.kt
package com.example.quicklifechecker
```

После этого `.MainActivity` в манифесте снова работает.

**Б. Указать полный путь в манифесте** (быстрый workaround):

```xml
<activity
    android:name="com.example.quicklifechecker.MainActivity"
    ...>
```

Это работает даже при рассинхроне `namespace`/`package`, но маскирует
проблему — лучше всё-таки исправить `namespace` (вариант А).

### 3.2. Путь файла не совпадает с `package`

`MainActivity.kt` должен лежать в папке, повторяющей `package`:

```
package com.example.quicklifechecker
  ↓
app/src/main/java/com/example/quicklifechecker/MainActivity.kt
```

Если файл остался в старой папке `com/example/template/` — IDE может не
индексировать класс. Лечится `Refactor → Move` (переместить в правильную
папку) или пересозданием структуры.

### 3.3. Иконки: `minSdk` и `<adaptive-icon>`

`<adaptive-icon>` появился в API 26. Если `minSdk < 26`, файлы в
`mipmap-anydpi-v26/` не видны старым устройствам, а `<adaptive-icon>` в
`mipmap-anydpi/` (без `-v26`) даёт **ошибку AAPT**:

```
error: <adaptive-icon> elements require a sdk version of at least 26
```

**Решение:** либо `minSdk = 26` и только `mipmap-anydpi-v26/`, либо
добавить PNG-иконки для `mipmap-hdpi/` и т.д.

### 3.4. `git push` отклонён (`non-fast-forward`)

Если вы клонировали шаблон **напрямую** (а не через Use this template) и
пушим в репозиторий, где уже есть коммиты (например, README от GitHub):

```
! [rejected] main -> main (non-fast-forward)
```

**Решение:**

```bash
git pull origin main --no-rebase --allow-unrelated-histories
# если есть конфликты — разрешить, затем:
git add -A
git commit -m "Merge remote changes"
git push origin main
```

Флаг `--no-rebase` обязателен при «разошедшихся» историях, иначе Git
попросит выбрать стратегию и упадёт с `Need to specify how to reconcile
divergent branches`.

### 3.5. Дублирование версий Compose

В шаблоне **один** источник версий Compose — `gradle/libs.versions.toml`
(`composeBom = "2024.12.01"`). Не добавляйте в `app/build.gradle.kts`
inline-зависимости вроде `implementation("androidx.compose.ui:ui:1.7.5")` —
это создаст конфликт версий с BOM. Все Compose-зависимости берите из
`libs.*`.

---

## Часть 4. Мини-чек-лист на старте

- [ ] Репозиторий создан через **Use this template** (не Fork)
- [ ] Клонирован, открыт в Android Studio, Gradle Sync прошёл
- [ ] `settings.gradle.kts` → `rootProject.name` обновлён
- [ ] `app/build.gradle.kts` → `namespace`, `applicationId`, `versionCode/Name`
- [ ] Файлы перемещены в новую папку пакета, `package` в `.kt` совпадает
- [ ] `AndroidManifest.xml` → `android:name` у `<activity>` (`.MainActivity` или полный путь)
- [ ] `strings.xml` → `app_name`
- [ ] `themes.xml` → имя стиля, манифест → `android:theme`
- [ ] `Theme.kt` → функция темы переименована, `MainActivity.kt` → её вызов
- [ ] Иконки (если `minSdk < 26` — добавлены PNG)
- [ ] `README.md` обновлён под проект
- [ ] Build → Clean → Rebuild прошли
- [ ] Приложение запускается на эмуляторе/устройстве
- [ ] Первый коммит: `git commit -m "Initial commit"`