---
title: Создать объект браузера Browser::__construct
description: Конструктор Browser::__construct создает объект браузера с заданными названием, платформой и типом устройства.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Browser::__construct` создает объект браузера с заданными названием, платформой и типом устройства. Определить браузер по строке User-Agent помогает метод [detect](detect.md), а конструктор нужен в своем детекторе и в тестах.

Сигнатура конструктора в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function __construct(?string $name = null, ?string $platform = null, ?int $deviceType = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name | `string` или `null` | Задает название браузера или приложения, например `Bitrix24.Desktop`. По умолчанию — `null` |
| platform | `string` или `null` | Задает платформу, например `Windows`. По умолчанию — `null` |
| deviceType | `int` или `null` | Задает тип устройства константой класса `Bitrix\Main\Web\UserAgent\DeviceType`. При `null` тип будет `DeviceType::UNKNOWN`. По умолчанию — `null` |

## Особенности

- Конструктор не проверяет значения. Тип устройства может быть любым целым числом, не только константой `DeviceType`.
- Строку User-Agent конструктор не принимает. Ее задает метод [setUserAgent](set-user-agent.md).

## Примеры

**Пример.** Код создает объект браузера для своего клиента:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = new Browser('MyCrawler', 'Linux', DeviceType::DESKTOP);

echo $browser->getName() . ' ' . $browser->getPlatform() . ' ' . $browser->getDeviceType();
```

Код выведет `MyCrawler Linux 1`.

## Смотрите также

- [Browser::detect](detect.md)
- [Browser::setDeviceType](set-device-type.md)
