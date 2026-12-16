---
title: Создать набор полей страны ProvidingData::createForCountry
description: Метод ProvidingData::createForCountry создает набор полей обработчика геолокации, который заполняет континент и страну — названия и коды.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ProvidingData::createForCountry` создает набор полей для обработчика, который определяет только континент и страну. Набор возвращают обработчики `GeoIP2` с базой `country` и `MaxMind` с сервисами `GeoLite2Country`, `GeoIP2Country`.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\ProvidingData`:

```php
public static function createForCountry(): ProvidingData
```

## Возвращаемое значение

Метод возвращает новый объект [ProvidingData](index.md), в котором равны `true` четыре свойства:

- `continentName` — название континента,
- `continentCode` — код континента,
- `countryName` — название страны,
- `countryCode` — код страны.

Остальные свойства не заполнены.

## Примеры

**Пример.** Код создает набор полей и выводит свойства, равные `true`:

```php
<?php
use Bitrix\Main\Service\GeoIp\ProvidingData;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$providingData = ProvidingData::createForCountry();

echo implode(', ', array_keys(array_filter(get_object_vars($providingData))));
```

Код выведет `continentName, countryName, continentCode, countryCode`.

## Смотрите также

- [ProvidingData::createForCity](create-for-city.md)
- [Base::getProvidingData](../base/get-providing-data.md)
