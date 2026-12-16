---
title: Задать геоданные GeoIp\Result::setGeoData
description: Метод GeoIp\Result::setGeoData заменяет объект GeoIp\Data в результате и возвращает сам результат, поэтому вызов можно продолжить цепочкой.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setGeoData` заменяет геоданные в результате объектом [Data](../data/index.md). Свой обработчик геолокации вызывает метод в [Base::getDataResult](../base/get-data-result.md), когда геоданные получены.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Result`:

```php
public function setGeoData(Data $geoData)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| geoData\* | `Bitrix\Main\Service\GeoIp\Data` | Геоданные |

## Возвращаемое значение

Метод возвращает объект результата, поэтому вызов можно продолжить цепочкой.

## Особенности

Метод не меняет признак успеха и не удаляет ошибки результата.

## Примеры

**Пример.** Код заполняет объект `Data`, передает его в новый результат и выводит сеть и временную зону:

```php
<?php
use Bitrix\Main\Service\GeoIp\Data;
use Bitrix\Main\Service\GeoIp\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$geoData = new Data();
$geoData->lang = 'en';
$geoData->ipNetwork = '203.0.113.0/24';
$geoData->timezone = 'UTC';

$result = (new Result())->setGeoData($geoData);

echo $result->getGeoData()->ipNetwork . ' ' . $result->getGeoData()->timezone;
```

Код выведет `203.0.113.0/24 UTC`.

## Смотрите также

- [GeoIp\Result::getGeoData](get-geo-data.md)
- [Data](../data/index.md)
- [Геолокация: добавить свой обработчик](../../../../../advanced/geolocation.md#custom-handler)
