# WTelegram – Telegram Desktop Fork

Это форк официального Telegram Desktop с предустановленным MTProto прокси.

## Название
**WTelegram** - кастомная версия Telegram Desktop

## Встроенный прокси по умолчанию
- **Сервер**: 103.228.170.204
- **Порт**: 443
- **Секрет**: eef876b440daa1c81a15a6033c873059247777772e676f6f676c652e636f6d
- **Тип**: MTProto (TLS)

Прокси автоматически активируется при первом запуске приложения.

## Измененные файлы

- `Telegram/SourceFiles/core/core_settings_proxy.cpp` - добавлен дефолтный прокси в конструктор

## Сборка

Следуйте официальным инструкциям:
- Windows: [docs/building-win-x64.md](docs/building-win-x64.md)
- macOS: [docs/building-mac.md](docs/building-mac.md)

## Как добавить свой прокси

Отредактируйте файл `Telegram/SourceFiles/core/core_settings_proxy.cpp`:

```cpp
SettingsProxy::SettingsProxy()
: _tryIPv6(!Platform::IsWindows()) {
	MTP::ProxyData defaultProxy;
	defaultProxy.type = MTP::ProxyData::Type::Mtproto;
	defaultProxy.host = "ВАШ_СЕРВЕР";
	defaultProxy.port = ВАШ_ПОРТ;
	defaultProxy.password = "ВАШ_СЕКРЕТ";
	
	_list.push_back(defaultProxy);
	_selected = defaultProxy;
	_settings = MTP::ProxyData::Settings::Enabled;
}
```

## Лицензия

Сохраняется оригинальная лицензия GPLv3 - см. [LICENSE](LICENSE)
