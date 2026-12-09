---
title: Browser — определение браузера по User-Agent
description: Класс Bitrix\Main\Web\UserAgent\Browser хранит название браузера, платформу и тип устройства. Метод detect определяет их по строке User-Agent, в первую очередь для приложений Битрикс24.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\UserAgent`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Browser` нужен, чтобы узнать, пришел запрос из мобильного приложения Битрикс24, из приложения для компьютера или из браузера. Ядро по нему записывает устройства, с которых входил пользователь. Модули `intranet`, `intranetmobile` и `security` показывают по нему браузер и устройство при входе, а модуль `im` отличает мобильное приложение от браузера.

Объект создает статический метод [detect](detect.md). Он разбирает строку User-Agent и заполняет название, платформу и тип устройства. Объект можно создать и конструктором, например в своем детекторе.

Детектор ядра надежно определяет только приложения Битрикс24. Обычные браузеры он определяет, только если в PHP подключена база `browscap`. Подробнее — на странице [detect](detect.md).

## Типы устройств

Тип устройства — константа класса `DeviceType`, например `DeviceType::TABLET` для планшета. Список констант — на странице [DeviceType](../device-type/index.md#константы). Названия типов на языке интерфейса возвращает метод [DeviceType::getDescription](../device-type/get-description.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с названием, платформой и типом устройства | |
| [detect](detect.md) | Определяет браузер по строке User-Agent | |
| [getName](get-name.md) | Возвращает название браузера или приложения | |
| [setName](set-name.md) | Задает название браузера или приложения | |
| [getPlatform](get-platform.md) | Возвращает платформу | |
| [setPlatform](set-platform.md) | Задает платформу | |
| [getDeviceType](get-device-type.md) | Возвращает тип устройства | |
| [setDeviceType](set-device-type.md) | Задает тип устройства | |
| [getUserAgent](get-user-agent.md) | Возвращает строку User-Agent | |
| [setUserAgent](set-user-agent.md) | Задает строку User-Agent | |

## Примеры

**Пример.** Код определяет клиент текущего запроса и выводит описание:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect();
$deviceNames = DeviceType::getDescription();

echo ($browser->getName() ?? 'Неизвестный браузер') . ', '
    . ($browser->getPlatform() ?? 'неизвестная платформа') . ', '
    . $deviceNames[$browser->getDeviceType()];
```

Для запроса из мобильного приложения Битрикс24 на iPhone код выведет `Bitrix24.Mobile, iOS, Телефон`. Без базы `browscap` для обычного браузера код выведет `Неизвестный браузер, неизвестная платформа, Неизвестно`.

## Смотрите также

- [Browser::detect](detect.md)
- [ServiceLocator](../../../di/service-locator/index.md)
- [DeviceType](../device-type/index.md)
