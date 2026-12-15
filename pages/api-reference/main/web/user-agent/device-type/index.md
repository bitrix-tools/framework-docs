---
title: DeviceType — типы устройств
description: Класс Bitrix\Main\Web\UserAgent\DeviceType содержит константы типов устройств, например компьютера, телефона и планшета, и возвращает названия типов на нужном языке.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\UserAgent`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DeviceType` задает коды типов устройств. Код типа возвращает метод [Browser::getDeviceType](../browser/get-device-type.md), а ядро сохраняет его в списке устройств пользователя. Константы класса нужны, чтобы сравнить тип с конкретным значением, а метод [getDescription](get-description.md) — чтобы показать название типа пользователю.

Модуль `main` по названиям типов показывает устройства пользователя в административном разделе и в уведомлении о входе с нового устройства. Модули `intranet`, `intranetmobile` и `security` используют класс в истории входов и при подтверждении входа.

## Константы {#constants}

| Константа | Значение | Устройство | Название в русском языковом файле |
| --- | --- | --- | --- |
| `UNKNOWN` | `0` | Тип не определен | Неизвестно |
| `DESKTOP` | `1` | Компьютер | Десктоп |
| `MOBILE_PHONE` | `2` | Телефон | Телефон |
| `TABLET` | `3` | Планшет | Планшет |
| `TV` | `4` | Телевизор | ТВ |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getDescription](get-description.md) | Возвращает названия типов устройств на текущем или заданном языке | |

## Примеры

**Пример.** Код проверяет, открыта ли страница с телефона или планшета:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$deviceType = Browser::detect('Bitrix24/Darwin iPad')->getDeviceType();
$isMobile = in_array($deviceType, [DeviceType::MOBILE_PHONE, DeviceType::TABLET], true);

echo $isMobile ? 'Мобильное устройство' : 'Другое устройство';
```

Код выведет `Мобильное устройство`.

## Смотрите также

- [Browser](../browser/index.md)
- [Browser::getDeviceType](../browser/get-device-type.md)
