---
title: Создать результат GeoIp\Result::__construct
description: Конструктор GeoIp\Result создает успешный результат без ошибок и с пустым объектом GeoIp\Data.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Result::__construct` создает результат, который возвращает обработчик геолокации. Новый результат успешный, ошибок нет. Геоданные — новый объект [Data](../data/index.md), все поля которого не заполнены.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Result`:

```php
public function __construct()
```

## Особенности

Метод [getGeoData](get-geo-data.md) у нового результата возвращает объект `Data`, а не `null`. Заполненные геоданные передайте методом [setGeoData](set-geo-data.md).

## Примеры

**Пример.** Код создает результат и выводит признак успеха, класс объекта геоданных и код страны:

```php
<?php
use Bitrix\Main\Service\GeoIp\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();

var_dump($result->isSuccess());
echo get_class($result->getGeoData()) . "\n";
var_dump($result->getGeoData()->countryCode);
```

Код выведет:

```text
bool(true)
Bitrix\Main\Service\GeoIp\Data
NULL
```

## Смотрите также

- [GeoIp\Result::setGeoData](set-geo-data.md)
- [Bitrix\Main\Result::__construct](../../../result/construct.md)
