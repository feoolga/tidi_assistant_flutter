# ТиДи Ассистент

Мобильный Flutter-клиент к master-бэкенду AI-агентов. Платформы: Android и Aurora OS.

## Возможности

- чат с AI-агентами из реестра master;
- потоковые ответы по SSE;
- история чатов;
- вложения для `document_chat`;
- RAG-наборы: создание, загрузка документов, чат по набору, источники;
- русский интерфейс, Material 3. Цвет Тиффани очень важен для заказчика.

## Стек

- Flutter 3.32.7, Dart 3.8.1;
- Riverpod (`flutter_riverpod`);
- `http` + SSE;
- `file_picker` — форк для Aurora OS;
- `flutter_markdown_plus`, `flutter_svg`, `flutter_dotenv`, `logger`;
- тесты: `flutter_test`, `mocktail`.

## Архитектура

    screens/widgets → providers → domain → data → core

- `core` — конфиг, сеть, ошибки, логгер;
- `data` — API, DTO, мапперы, репозитории;
- `domain` — модели, сервисы, use-case;
- `providers` — состояние и DI;
- `screens/widgets` — UI без DTO и сетевых вызовов.

Кодогенерации нет: DTO и `copyWith` пишутся руками.

## Запуск

Требования: Flutter 3.32.7 (stable), Dart 3.8.1.

```bash
git clone https://github.com/feoolga/tidi_assistant_flutter.git
cd tidi_assistant_flutter
flutter pub get
```

Создать `.env` по образцу `.env.example`:

Запуск:

```bash
flutter run
```

Для Android-эмулятора, если master на хосте, используйте
`http://10.0.2.2:<порт>/api`.

## Aurora OS

Платформенный код — в `aurora/` (CMakeLists.txt, RPM spec, `.desktop`).

```bash
VBoxManage startvm "AuroraOS-5.1.5.105-MB2" --type gui
```

Запуск — `flutter run` с Flutter, установленным на эмуляторе;
путь зависит от стенда.

## Конфигурация

- URL, таймауты и лимиты — в `lib/core/config/app_config.dart`;
- `.env` попадает в assets, секретов в нём быть не может;
- `USER_ID` — временная авторизация, до внедрения OIDC.

## Статус

- OIDC/Keycloak-авторизация не реализована; в коде используется `X-User-Id`.
- Master уже требует JWT, поэтому работа с текущим боевым контуром не завершена.
- Отмены активного стрима нет; оффлайн-кэша нет.

## Проверки

```bash
flutter analyze
flutter test
```

## Структура

    lib/
      core/       конфиг, сеть, ошибки, логгер
      data/       API, DTO, мапперы, репозитории
      domain/     модели, сервисы, use-case
      providers/  состояние и DI
      screens/    экраны
      widgets/    виджеты
      theme/      тема
    aurora/       платформенный код Aurora OS
    test/         тесты