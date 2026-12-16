---
title: Создать набор полей города ProvidingData::createForCity
description: Метод ProvidingData::createForCity создает набор полей обработчика геолокации, который заполняет страну, регион, город, координаты, временную зону, провайдера и автономную систему.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ProvidingData::createForCity` создает набор полей для обработчика, который определяет местоположение с точностью до города. Набор возвращают обработчики `GeoIP2` с базой `city` и `MaxMind` с сервисами `GeoLite2City`, `GeoIP2City`, `GeoIP2Insights`.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\ProvidingData`:

```php
public static function createForCity(): ProvidingData
```

## Возвращаемое значение

Метод возвращает новый объект [ProvidingData](index.md). В нем равны `true` свойства из [createForCountry](create-for-country.md) и еще 14 свойств:

- `regionName`, `regionCode` — регион,
- `subRegionName`, `subRegionCode` — административная единица второго уровня,
- `cityName`, `cityGeonameId` — город и его идентификатор в базе GeoNames,
- `latitude`, `longitude` — координаты,
- `timezone` — временная зона,
- `zipCode` — почтовый индекс,
- `ispName` — интернет-провайдер,
- `organizationName` — организация,
- `asn`, `asnOrganizationName` — автономная система и ее владелец.

Свойства `regionGeonameId` и `subRegionGeonameId` метод не заполняет.

## Примеры

**Пример.** Код создает набор полей и выводит свойства, равные `true`:

```php
<?php
use Bitrix\Main\Service\GeoIp\ProvidingData;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$providingData = ProvidingData::createForCity();

echo implode(', ', array_keys(array_filter(get_object_vars($providingData))));
```

Код выведет:

```text
continentName, countryName, regionName, subRegionName, cityName, continentCode, countryCode, regionCode, subRegionCode, cityGeonameId, zipCode, latitude, longitude, timezone, ispName, organizationName, asn, asnOrganizationName
```

## Смотрите также

- [ProvidingData::createForCountry](create-for-country.md)
- [Base::getProvidingData](../base/get-providing-data.md)
