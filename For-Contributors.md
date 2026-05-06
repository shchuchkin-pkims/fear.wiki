# Сборка из исходных текстов и порядок участия в разработке

Этот раздел адресован разработчикам, желающим собирать F.E.A.R. из исходных текстов, изучать кодовую базу или предлагать изменения.

## Содержание

1. [Структура репозитория](#структура-репозитория)
2. [Сборка серверной и консольной частей](#сборка-серверной-и-консольной-частей)
3. [Сборка графического клиента Desktop](#сборка-графического-клиента-desktop)
4. [Сборка клиента Android](#сборка-клиента-android)
5. [Запуск тестов](#запуск-тестов)
6. [Стиль кода](#стиль-кода)
7. [Порядок открытия pull request](#порядок-открытия-pull-request)
8. [Проверка подписей релизов](#проверка-подписей-релизов)

## Структура репозитория

```
fear/
├── client-console/         # консольный клиент и сервер (C11)
│   └── src/                # main.c, server.c, server_db.c, ...
├── identity/               # разделяемая библиотека идентичности (C)
│   ├── identity.c          # ключи, отпечатки, pm_room_id, pm_room_key
│   ├── identity_backup.c   # формат .fbk и его шифрование
│   ├── server_proto.c      # обёртки команд REGISTER_HANDLE, BLOB_*
│   └── contacts_cipher.c   # формат FCN1 (зашифрованные контакты)
├── gui/                    # графический клиент Desktop (C++/Qt6)
│   └── src/
│       ├── main.cpp
│       ├── chatwindow.{cpp,h}
│       ├── backend.{cpp,h}    # обёртка над consoleл-клиентом через QProcess
│       ├── widgets/           # ChatArea, Sidebar, ChatListItem, Avatar
│       ├── theme/             # Theme.cpp с цветами для светлой/тёмной тем
│       └── ...
├── doc/                    # архитектурные документы и спецификации
│   └── architecture-decisions.md
├── Dockerfile              # серверный образ ghcr.io/.../fear-server
└── CMakeLists.txt          # корневой
```

Клиент Android живёт в отдельном репозитории-зеркале (`AndroidStudioProjects/FEAR/`). Его структура описана в [Architecture: Android клиент](Architecture#клиент-android).

## Сборка серверной и консольной частей

Сборка тестировалась на Ubuntu 22.04, Debian 12, Alpine 3.19; Cygwin/MSYS2 на Windows.

```
sudo apt install build-essential cmake libsodium-dev libsqlite3-dev pkg-config git
git clone https://github.com/shchuchkin-pkims/fear.git
cd fear
mkdir build && cd build
cmake ..
make -j$(nproc)
```

Готовые исполняемые файлы:
- `build/bin/fear` — консольный клиент.
- `build/bin/fear-server` — сервер-ретранслятор.

Запуск:
```
./bin/fear-server --port 8888 --data-dir ./data
./bin/fear client --host 127.0.0.1 --port 8888 --room test --name Alice --create
./bin/fear client --host 127.0.0.1 --port 8888 --room test --name Bob   --join
```

## Сборка графического клиента Desktop

Графический клиент использует тот же `cmake`-проект, но является отдельной целью, расположенной в подкаталоге `gui/`. Команда из корневого Makefile-а (`make fear_gui`) ссылается на устаревший stub и не работает; используйте сборку из `build/gui/`:

```
sudo apt install qt6-base-dev qt6-base-dev-tools libqrencode-dev libzbar-dev
cd build
cmake ..
make -j$(nproc)
make -C gui -j$(nproc) fear_gui
```

Файл появится по пути `build/fear_gui` (намеренно вне `bin/` — это исторический выбор). Запуск:
```
./fear_gui
```

При разработке полезно иметь два терминала: один с `tail -f /tmp/fear-debug.log`, второй для запуска. Для отладки крашей рекомендуется gdb с `set debuginfod enabled off`.

## Сборка клиента Android

Требования:
- JDK 17.
- Android SDK с API 34.
- Android NDK (для библиотеки libsodium).
- Gradle 8.13 (поставляется в составе обёртки `gradlew`).

Debug-сборка (без подписи):
```
cd AndroidStudioProjects/FEAR
./gradlew assembleDebug
```
APK: `app/build/outputs/apk/debug/app-debug.apk`.

Release-сборка требует наличия keystore. Путь к нему и пароль конфигурируются через `local.properties`:
```
KEYSTORE_PATH=/абсолютный/путь/keystore.jks
KEYSTORE_PASSWORD=...
KEY_ALIAS=...
KEY_PASSWORD=...
```
Затем:
```
./gradlew assembleRelease
```
APK: `app/build/outputs/apk/release/app-release.apk`.

Установка на устройство (учтите, что `adb install` ставит APK только в первичный профиль user 0):
```
adb shell am force-stop com.fear   # на случай работающего процесса со старой подписью
adb install -r app/build/outputs/apk/release/app-release.apk
```

## Запуск тестов

В версии 0.5.0 автоматизированных тестов нет. Запланировано на Phase C: тестовые векторы для всех KDF-операций до начала переработки криптографии.

Ручное тестирование происходит против двух локальных клиентов и локального сервера. Основные сценарии:
- Подключение, отправка/получение сообщения, проверка подписи.
- Передача файла с вычислением SHA-256 на стороне получателя.
- Аудио-вызов, видео-вызов.
- Регистрация handle, lookup handle с другого клиента.
- Создание/восстановление бэкапа `.fbk` и через QR-код.

## Стиль кода

### C / C++

- C-код придерживается стандарта C11. Используется `static`-внутренние функции, явные приведения типов, проверка возвращаемых значений всех криптографических вызовов.
- C++-код придерживается C++17. Qt-наследники используют `Q_OBJECT` и сигналы/слоты. Имена классов в `PascalCase`, методы в `camelCase`, member-переменные с префиксом `m_`.
- Отступы 4 пробела, без табов.
- Комментарии — на английском или русском, единый язык в одном файле. Доминирующий язык в текущей кодовой базе — английский для функционала и русский для архитектурных пояснений в `doc/`.

### Kotlin (Android)

- Стиль Kotlin Conventions, проверяется ktlint (планируется к интеграции в CI).
- ViewModels — единая точка истины для UI; UI компонентам не следует напрямую обращаться к Repository.
- Запрещено использование GlobalScope; для координированных корутин — `viewModelScope` или scope активити.

### Документация

- Технические документы — на русском, в академическом стиле, без жаргона.
- README репозитория — двуязычный.

## Порядок открытия pull request

1. Создайте форк репозитория и ветку для своей задачи (`fix/тема` или `feature/тема`).
2. Внесите изменения. Если они затрагивают wire-протокол — сначала откройте обсуждение в Issues.
3. Перед коммитом убедитесь, что:
   - Сборка проходит на Linux (`make -j$(nproc)` и `make -C gui fear_gui`).
   - Сборка Android-клиента (`./gradlew assembleRelease`) завершается без ошибок.
   - Изменения протокола, если они есть, отражены в [Architecture-Wire-Protocol](Architecture-Wire-Protocol).
4. Пишите содержательные сообщения коммитов: что меняется, почему, что было раньше.
5. Откройте PR против ветки `dev`. Описание PR должно содержать: контекст задачи, перечень изменений, ручное подтверждение работоспособности, список затронутых файлов.
6. После ревью внесите правки в той же ветке (force-push допустим). После одобрения PR будет смерджен с rebase.

## Проверка подписей релизов

После выхода Phase 0 (включает minisign-подпись) каждый релизный артефакт сопровождается отделённой подписью с расширением `.minisig`. Проверка:

```
sudo apt install minisign

# Загрузите публичный ключ проекта (опубликован на сайте и в Acknowledgements)
curl -O https://fear-project.ru/keys/fear-release.pub

# Скачайте артефакт и его подпись
curl -LO https://github.com/shchuchkin-pkims/fear/releases/download/v0.5.0/app-release.apk
curl -LO https://github.com/shchuchkin-pkims/fear/releases/download/v0.5.0/app-release.apk.minisig

# Проверка
minisign -V -p fear-release.pub -m app-release.apk
```

Если выводится `Signature and comment signature verified`, файл аутентичен и не повреждён.
