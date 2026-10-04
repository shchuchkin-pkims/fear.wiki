# Сборка из исходных текстов и участие в разработке

Раздел для разработчиков: как собрать F.E.A.R. из исходных текстов, запустить тесты, выпустить релиз и предложить изменения.

## Содержание

1. [Структура репозитория](#структура-репозитория)
2. [Сборка настольных программ](#сборка-настольных-программ)
3. [Сборка только ретранслятора](#сборка-только-ретранслятора)
4. [Сборка клиента Android](#сборка-клиента-android)
5. [Тесты](#тесты)
6. [Выпуск релиза](#выпуск-релиза)
7. [Стиль кода](#стиль-кода)
8. [Pull request](#pull-request)
9. [Проверка подписей релизов](#проверка-подписей-релизов)

## Структура репозитория

```
fear/
├── client-console/     # fear: консольный клиент и ретранслятор (C11)
├── identity/           # общая библиотека: личность, ключи комнаты, ротация,
│                       # кадры чата, звонки, ящик, TLS, STUN (C11)
├── gui/                # fear_gui: графический клиент (C++17, Qt 6)
├── audio_call/         # программа голосовых звонков (Opus, PortAudio)
├── video_call/         # программа видеозвонков (FFmpeg/VP8, SDL3)
├── key-exchange/       # ручная передача ключа комнаты
├── updater/            # программа обновления; tools/fear-sign – подпись релизов
├── admin/              # fear_admin: администрирование базы ретранслятора (Qt 6)
├── web/                # мост WebSocket и браузерный клиент (не обновлены под 0.6.0)
├── tests/              # тесты ctest, фаззинг разборщиков
├── doc/                # руководство, обзор, решения, описания релизов (doc/release-notes)
├── .github/workflows/  # CI: тесты, сборки Linux и Windows, образ Docker, описания релизов
├── Dockerfile          # образ ретранслятора ghcr.io/shchuchkin-pkims/fear-server
└── CMakeLists.txt
```

Клиент Android – отдельный репозиторий [fear-mobile](https://github.com/shchuchkin-pkims/fear-mobile); его устройство описано в [Architecture](Architecture#клиент-android).

## Сборка настольных программ

Linux (Ubuntu 22.04 и новее, Debian 12):

```
git clone https://github.com/shchuchkin-pkims/fear.git
cd fear
./build.sh deps     # зависимости; SDL3 при необходимости собирается из исходников
./build.sh          # сборка
```

Программы появляются в `build/bin/`. Графический клиент – отдельный проект CMake в `gui/`, его можно пересобрать отдельно:

```
make -C build/gui -j$(nproc) fear_gui     # результат – build/fear_gui
```

Windows: MinGW-w64 (MSYS2), CMake, Qt 6 и библиотеки в каталоге `lib/` с фиксированными именами; `build.bat` проверяет всё нужное до запуска CMake и перечисляет недостающее. Подробности – [doc/BUILD.md](https://github.com/shchuchkin-pkims/fear/blob/main/doc/BUILD.md).

Параметры CMake:

| Параметр | По умолчанию | Значение |
|----------|--------------|----------|
| `FEAR_GUI_ONLY` | OFF | Не собирать звонки, обновление и key-exchange |
| `FEAR_TLS` | ON | TLS через OpenSSL, если он найден |
| `FEAR_BUILD_ADMIN` | ON | Собирать `fear_admin` (нужен Qt 6, только Linux) |
| `FEAR_BUILD_TESTS` | ON | Собирать тесты |
| `FEAR_STATIC_MEDIA` | OFF | Статические FFmpeg и SDL3 (так собирает CI для релизов) |

Каталог результатов – всегда `build/bin` внутри дерева исходников, независимо от каталога сборки CMake.

## Сборка только ретранслятора

```
sudo apt install build-essential cmake pkg-config libsodium-dev libsqlite3-dev libssl-dev
cmake -S . -B build -DFEAR_GUI_ONLY=ON -DFEAR_BUILD_ADMIN=OFF -DFEAR_BUILD_TESTS=OFF
cmake --build build --target fear -j$(nproc)
```

Тот же `fear` – и консольный клиент. Локальная проверка:

```
./build/bin/fear server --port 8888
./build/bin/fear client --host 127.0.0.1 --port 8888 --room test --name Alice --auto
./build/bin/fear client --host 127.0.0.1 --port 8888 --room test --name Bob   --auto
```

## Сборка клиента Android

Требования: JDK 17 или новее (CI использует 21), Android SDK с API 34; Gradle 8.13 поставляется обёрткой.

```
git clone https://github.com/shchuchkin-pkims/fear-mobile.git
cd fear-mobile
./gradlew testDebugUnitTest assembleDebug
```

Отладочный APK – `app/build/outputs/apk/debug/app-debug.apk`. Релизная сборка требует ключа подписи; путь и пароли задаются в `local.properties`, затем `./gradlew assembleRelease`. APK с отладочной подписью не установится поверх релизного: Android требует того же ключа.

Установка: `adb install -r app/build/outputs/apk/release/app-release.apk` – только в основной профиль (user 0).

## Тесты

Настольная часть – `ctest` в каталоге сборки: модульные тесты криптографического ядра (векторы отпечатка, ключей эпох, ротации, адреса ящика, ключей звонка), интеграционные тесты ретранслятора с несколькими клиентами (вход, ротация, офлайн-ящик, чтение контейнеров только владельцем, выход звонка по сигналу) и фаззинг разборщиков кадров.

```
cd build && ctest --output-on-failure -j4
```

Android – `./gradlew testDebugUnitTest` (JVM-тесты конструкций протокола на тех же векторах). CI запускает тесты обеих платформ на каждый push в `dev` и `main`.

Перед выпуском проводится живая проверка на нескольких устройствах через настоящий ретранслятор: сообщения, личные чаты, офлайн-доставка, голосовые и видеозвонки в группах и личных чатах.

## Выпуск релиза

1. Описание релиза пишется в `doc/release-notes/vX.Y.Z.md`: первая строка – название `vX.Y.Z – Тема`, дальше текст; правила стиля – в [doc/release-notes/README.md](https://github.com/shchuchkin-pkims/fear/blob/main/doc/release-notes/README.md). Черновик из коммитов: `python3 .github/scripts/release-notes.py draft vX.Y.Z`.
2. Тег ставится с тем же текстом: `git tag -a vX.Y.Z -F doc/release-notes/vX.Y.Z.md`.
3. После отправки тега CI создаёт релиз с названием и описанием, собирает архивы для Linux и Windows, подписывает их ключом из секрета `FEAR_SIGN_KEY` и прикладывает вместе с `.sig`, публикует образ ретранслятора с тегами версии.
4. APK собирается с релизным ключом локально и прикладывается к релизу fear-mobile как `fear-android-vX.Y.Z.apk`.

Правка файла описания в `main` или `dev` обновляет уже выпущенный релиз: описания на странице релизов вручную не редактируются.

## Стиль кода

### C и C++

- C11 и C++17, отступ 4 пробела.
- Возвращаемые значения всех криптографических вызовов проверяются; секреты затираются (`sodium_memzero`) сразу после использования.
- Комментарии объясняют, почему код устроен так, а не что он делает; язык комментариев в файле единый.
- Qt: классы в `PascalCase`, методы в `camelCase`, поля с префиксом `m_`.

### Kotlin

- Kotlin Coding Conventions.
- ViewModel – единственный источник состояния интерфейса; компоненты интерфейса не обращаются к хранилищам напрямую.
- Без `GlobalScope`: корутины в `viewModelScope` или в области жизни компонента.

### Протокол

- Любое изменение формата на проводе – новая доменная строка (`…v3`) и тестовые векторы, общие для обеих платформ, написанные до реализации.

## Pull request

1. Форк и ветка для задачи (`fix/тема`, `feature/тема`).
2. Изменение протокола – сначала обсуждение в Issues.
3. Перед отправкой: сборка и `ctest` на Linux, `./gradlew testDebugUnitTest assembleDebug` для Android, обновлённые [Сетевой протокол](Architecture-Wire-Protocol) и [Криптография](Security-Cryptography), если затронуты.
4. Сообщения коммитов – что меняется, почему и что было раньше.
5. PR – против ветки `dev`.

## Проверка подписей релизов

Архивы для Linux и Windows подписаны Ed25519; подпись – base64 в файле `.sig` рядом с архивом, открытый ключ – `pubkey=` в `bin/updater.conf`. Проверка OpenSSL (1.1.1 и новее):

```
printf -- '-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEASuANEXd3se5JpOq24wJnfGnFF9WS5nzGsle8mBS2Wr8=\n-----END PUBLIC KEY-----\n' > fear-release.pem
tr -d '\r\n' < fear-linux-x86_64-v0.6.0.zip.sig | base64 -d > fear.sig.bin
openssl pkeyutl -verify -pubin -inkey fear-release.pem -rawin \
    -in fear-linux-x86_64-v0.6.0.zip -sigfile fear.sig.bin
```

Ожидаемый ответ – `Signature Verified Successfully`. Префикс `MCowBQYDK2VwAyEA` – стандартный заголовок открытого ключа Ed25519 в формате SubjectPublicKeyInfo.

APK проверяется по сертификату подписи: `apksigner verify --print-certs fear-android-v0.6.0.apk` – SHA-256 сертификата `c7b89abf8ff8e1b661ace6a737b8cdb92d88e18bf55d4c96d949048d6fe2ffdd`.
