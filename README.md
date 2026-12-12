# Android Architecture Homework

Учебный Android-проект на Kotlin. В этой работе рассматриваются **Dependency Inversion** и **Clean Architecture**: зависимости ViewModel передаются извне, доступ к данным скрывается за контрактом репозитория и use case, а преобразование сетевых моделей в модели базы данных размещается в data-слое.

## Что было сделано

### 1. Внедрение зависимостей в `MainViewModel`

**Проблема.** До изменений `MainViewModel` самостоятельно создавала инфраструктурные объекты: Retrofit, Room `AppDatabase`, сетевые сервисы, репозитории, мапперы и `InternetChecker`. Из-за этого ViewModel знала слишком много о деталях реализации data-слоя. Её сложнее тестировать и переиспользовать: чтобы создать ViewModel, требовалось фактически собрать часть приложения.

**Решение.** Зависимости, которые непосредственно нужны для работы экрана, передаются через конструктор:

- `SubscribeOperationsUseCase` — получение операций;
- `SubscribeTotalUseCase` — получение общей суммы;
- `OperationToUiItemMapper` — преобразование domain-моделей в модели отображения.

Создание Retrofit, базы данных, сервисов и реализаций репозиториев должно находиться за пределами ViewModel — в графе внедрения зависимостей. В проекте используется **Hilt**, построенный на Dagger. Аннотации `@HiltViewModel` и `@Inject constructor` позволяют Hilt создать ViewModel и передать ей зависимости.

**Как устроена работа.** ViewModel получает готовые use case и UI-маппер, подписывается на результаты, преобразует данные для интерфейса и публикует состояние через `StateFlow`. Она больше не занимается созданием Retrofit, Room и конкретных реализаций репозиториев.

**Как проверить.** Открыть `MainViewModel.kt`: в конструкторе должны быть только `SubscribeOperationsUseCase`, `SubscribeTotalUseCase` и `OperationToUiItemMapper`. Внутри класса не должно быть `databaseBuilder`, `Retrofit.Builder()`, создания `AppDatabase`, сетевых сервисов и `*RepositoryImpl`. Затем выполнить сборку приложения командой `./gradlew :app:assembleDebug`.

### 2. Интерфейс репозитория для деталей

**Проблема.** `DetailViewModel` зависела напрямую от `SubscribeDetailRepositoryImpl`. Это связывало слой представления с конкретной реализацией получения данных: при замене источника данных или тестировании пришлось бы менять ViewModel.

**Решение.** Для репозитория добавлен интерфейс с методом:

```kotlin
suspend fun getDetail(id: Int): Detail
```

Класс `SubscribeDetailRepositoryImpl` реализует этот контракт и переопределяет `getDetail`. Реализация проверяет доступность интернета, при наличии соединения получает данные через `DetailService` и сохраняет их в Room, после чего возвращает domain-модель, преобразованную из данных базы.

**Как устроена работа.** ViewModel и другие потребители должны зависеть от абстракции репозитория, а не от класса `SubscribeDetailRepositoryImpl`. Реализация остаётся в data-слое и отвечает за сетевой и локальный источники данных.

**Как проверить.** Убедиться, что класс реализации объявлен как `: DetailRepository` (или `: SubscribeDetailRepository`, если используется имя из формулировки задания), а метод помечен `override`. Проверить, что в конструкторе `DetailViewModel` больше нет зависимости от `SubscribeDetailRepositoryImpl`. После этого выполнить Gradle-сборку.

### 3. `SubscribeDetailUseCase` и обновление `DetailViewModel`

**Проблема.** Изначально `DetailViewModel` напрямую вызывала `detailRepository.getDetail(0)`. ViewModel сама обращалась к репозиторию, поэтому знала, откуда и каким способом загружаются данные.

**Решение.** В `domain.main.usecases` добавлен `SubscribeDetailUseCase` и его реализация `SubscribeDetailUseCaseImpl`. Use case предоставляет метод `getDetail(id)` и делегирует получение данных репозиторию. `DetailViewModel` получает use case через конструктор и вызывает `subscribeDetailUseCase.getDetail(0)` вместо прямого вызова репозитория.

**Как устроена работа.** Поток вызовов выглядит так:

```text
DetailViewModel
    -> SubscribeDetailUseCase
        -> Repository interface
            -> SubscribeDetailRepositoryImpl
                -> DetailService / Room
```

ViewModel отвечает за состояние экрана, use case — за сценарий получения деталей, репозиторий — за работу с источниками данных.

**Как проверить.** Открыть `DetailViewModel.kt`: она должна принимать `SubscribeDetailUseCase`, а в `init {}` вызывать `subscribeDetailUseCase.getDetail(0)`. Внутри ViewModel не должно быть прямого вызова `detailRepository.getDetail(0)` и зависимости от `SubscribeDetailRepositoryImpl`. Убедиться, что реализация use case делегирует вызов методу репозитория. Выполнить сборку и проверить экран/запрос деталей на устройстве или эмуляторе.

### 4. Перенос `OperationApiToDbMapper` в data-слой

**Проблема.** `OperationApiToDbMapper` находился в пакете domain, хотя преобразовывал сетевую модель `OperationsApi` в модель базы данных `OperationDb`. Обе модели относятся к data-слою. Такое размещение нарушает направление зависимостей: domain не должен знать о формате сетевого ответа или устройстве локальной базы.

**Решение.** Маппер перенесён из:

```text
domain/main/mapper/operations/OperationApiToDbMapper.kt
```

в:

```text
data/network/mappers/operations/OperationApiToDbMapper.kt
```

Пакет в объявлении `package` и импорты в местах использования также должны быть обновлены.

**Как устроена работа.** Маппер принимает `OperationsApi` и возвращает список `OperationDb`. Это преобразование между сетевым и локальным форматами данных, поэтому оно принадлежит data-слою. Domain-слой получает уже подготовленные бизнес-модели и не зависит от Retrofit/Room-моделей.

**Как проверить.** Убедиться, что класс находится в `data.network.mappers.operations`, старой копии в `domain` больше нет, а все импорты указывают на новый пакет. Выполнить Gradle-сборку, чтобы обнаружить оставшиеся ссылки на старый путь.

## Как запустить проект в VS Code

VS Code можно использовать как редактор и терминал для проекта. Для Android-разработки также понадобятся Android SDK и эмулятор или подключённое Android-устройство. Для настройки SDK удобнее установить Android Studio — само редактирование кода можно продолжить в VS Code.

### Требования

- **JDK 17** — проект компилируется с `sourceCompatibility`, `targetCompatibility` и `jvmTarget` версии 17.
- **Android SDK Platform 34** — в `app/build.gradle.kts` указано `compileSdk = 34`.
- **Android SDK Platform Tools** (`adb`) и эмулятор Android либо физическое устройство с включённой отладкой по USB.
- **VS Code** и, по желанию, расширение для Kotlin.
- Подключение к интернету для загрузки Gradle-зависимостей и получения сетевых данных приложения.

Версии Android Gradle Plugin и Gradle Wrapper, указанные в проекте: AGP `8.3.2` и Gradle `8.7`. Gradle Wrapper уже находится в репозитории, отдельно устанавливать Gradle обычно не требуется.

### 1. Скачать проект

Откройте терминал и выполните:

```bash
git clone https://github.com/Stetmish/android_architecture_homework.git
cd android_architecture_homework
code .
```

Если команда `code .` не найдена, откройте VS Code вручную и выберите **File → Open Folder**, указав папку `android_architecture_homework`.

### 2. Подготовить Android SDK

Установите Android Studio и через **SDK Manager** установите Android SDK Platform 34 и Android SDK Platform-Tools. Через **Device Manager** создайте эмулятор (или подключите физическое Android-устройство с включённой USB-отладкой).

Убедитесь, что проект видит SDK. Обычно Android Studio создаёт файл `local.properties` автоматически. Если этого не произошло, создайте его в корне проекта и укажите путь к SDK, например:

```properties
# Windows: укажите свой фактический путь
sdk.dir=C\:\\Users\\YOUR_USER\\AppData\\Local\\Android\\Sdk

# macOS (пример):
# sdk.dir=/Users/YOUR_USER/Library/Android/sdk

# Linux (пример):
# sdk.dir=/home/YOUR_USER/Android/Sdk
```

Замените `YOUR_USER` на имя своей учётной записи и оставьте только строку для своей операционной системы. Файл `local.properties` не нужно добавлять в Git.

### 3. Собрать приложение

Откройте встроенный терминал VS Code в корневой папке проекта.

**Windows (PowerShell):**

```powershell
.\gradlew.bat :app:assembleDebug
```

**macOS / Linux:**

```bash
chmod +x gradlew
./gradlew :app:assembleDebug
```

При первой сборке Gradle скачает необходимые зависимости. Успешный результат — сообщение `BUILD SUCCESSFUL`. APK будет создан в каталоге:

```text
app/build/outputs/apk/debug/app-debug.apk
```

### 4. Установить и запустить приложение

Запустите Android-эмулятор или подключите устройство, затем убедитесь, что оно отображается:

```bash
adb devices
```

Установить приложение можно командой:

**Windows:**

```powershell
.\gradlew.bat :app:installDebug
```

**macOS / Linux:**

```bash
./gradlew :app:installDebug
```

Главный экран приложения объявлен стартовым в `AndroidManifest.xml`. Если приложение не открылось автоматически, найдите его в списке приложений эмулятора/устройства. Идентификатор приложения: `com.tinkoff.android_homework`.

### 5. Запустить тесты

Для запуска unit-тестов модуля:

**Windows:**

```powershell
.\gradlew.bat :app:testDebugUnitTest
```

**macOS / Linux:**

```bash
./gradlew :app:testDebugUnitTest
```

Для проверки компиляции Android-приложения используйте `:app:assembleDebug`. Сборка подтверждает, что код компилируется, но не заменяет ручную проверку поведения приложения на эмуляторе или устройстве.

## Итоговая проверка задания

- [ ] `MainViewModel` получает свои зависимости через конструктор и не создаёт Retrofit/Room/репозитории самостоятельно.
- [ ] `DetailViewModel` зависит от `SubscribeDetailUseCase`, а не от класса реализации репозитория.
- [ ] Есть интерфейс репозитория и его реализация `SubscribeDetailRepositoryImpl`.
- [ ] `SubscribeDetailUseCase` делегирует получение деталей репозиторию.
- [ ] `OperationApiToDbMapper` расположен в data-слое; старые импорты обновлены.
- [ ] Проект успешно собирается командой `:app:assembleDebug`.
- [ ] Приложение запускается на эмуляторе/устройстве; загрузка деталей проверена при доступном сетевом подключении.
