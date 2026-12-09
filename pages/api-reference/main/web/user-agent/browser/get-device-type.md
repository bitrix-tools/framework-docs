---
title: Получить тип устройства Browser::getDeviceType
description: Метод Browser::getDeviceType возвращает тип устройства в виде константы DeviceType, например компьютер, телефон или планшет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::getDeviceType` возвращает тип устройства.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function getDeviceType(): int
```

## Возвращаемое значение

Метод возвращает целое число — константу класса [DeviceType](../device-type/index.md). Список констант — на странице [DeviceType](../device-type/index.md#константы). Если тип не определен, метод возвращает `DeviceType::UNKNOWN`, то есть `0`.

## Особенности

- Название типа на текущем языке или на языке из параметра возвращает метод [DeviceType::getDescription](../device-type/get-description.md). Он принимает необязательный код языка и возвращает массив названий, где ключ — константа типа.

## Примеры

**Пример.** Код определяет тип устройства и выводит его название:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect('Bitrix24/Darwin iPad');
$names = DeviceType::getDescription('ru');

echo $names[$browser->getDeviceType()];
```

Код выведет `Планшет`.

## Смотрите также

- [Browser::setDeviceType](set-device-type.md)
- [Browser::detect](detect.md)
