# WTelegram

Кастомная версия Telegram Desktop со встроенным прокси-сервером.

## Основные изменения

✅ **Встроенный MTProto прокси** - автоматически подключается при первом запуске
✅ **Собственный сервер** - VPS в Германии (103.228.170.204)
✅ **Быстрое соединение** - скорость до 100 Мбит/с
✅ **TLS обфускация** - сложнее обнаружить и заблокировать
✅ **Анти-удаление сообщений** - удаленные сообщения остаются с меткой "[Удаленное сообщение]"

## Измененные файлы

- `Telegram/SourceFiles/core/version.h` - название приложения
- `Telegram/SourceFiles/core/core_settings_proxy.cpp` - встроенный прокси
- `Telegram/SourceFiles/history/history_item.h` - поля для анти-удаления
- `Telegram/SourceFiles/history/history_item.cpp` - функция destroy() изменена

## Сборка

См. официальную документацию:
- [Windows x64](docs/building-win-x64.md)
- [macOS](docs/building-mac.md)

## Лицензия

GPLv3 - см. [LICENSE](LICENSE)
