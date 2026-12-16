---
title: Получить геоданные GeoIp\Result::getGeoData
description: Метод GeoIp\Result::getGeoData возвращает объект GeoIp\Data с геоданными — страной, городом, координатами и другими полями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getGeoData` возвращает геоданные — объект [Data](../data/index.md). Список полей объекта — на странице [Data](../data/index.md#properties).

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Result`:

```php
public function getGeoData()
```

## Возвращаемое значение

Метод возвращает объект [Data](../data/index.md). Конструктор результата создает пустой объект `Data`, поэтому метод не возвращает `null`, даже если обработчик не передал геоданные.

## Примеры

**Пример.** Код запрашивает геоданные для адреса `203.0.113.10` и выводит временную зону и класс обработчика. Если обработчик бросил исключение, код выводит сообщение о недоступности геоданных:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    $result = Manager::getDataResult('203.0.113.10', 'en');

    if ($result === null)
    {
        echo 'Геоданные не получены';
    }
    else
    {
        $geoData = $result->getGeoData();

        echo htmlspecialcharsbx($geoData->timezone) . "\n";
        echo htmlspecialcharsbx($geoData->handlerClass);
    }
}
catch (\Exception $e)
{
    echo 'Геоданные недоступны';
}
```

Если обработчик вернул геоданные, код выведет временную зону и имя класса обработчика. Если ни один обработчик не вернул успешный результат, [Manager::getDataResult](../manager/get-data-result.md) возвращает `null`, и код выведет `Геоданные не получены`.

## Смотрите также

- [GeoIp\Result::setGeoData](set-geo-data.md)
- [Data](../data/index.md)
- [Manager::getDataResult](../manager/get-data-result.md)
