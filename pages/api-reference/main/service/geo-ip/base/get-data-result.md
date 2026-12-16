---
title: Получить геоданные Base::getDataResult
description: Абстрактный метод Base::getDataResult возвращает геоданные для IP-адреса из источника обработчика. Метод возвращает объект GeoIp\Result или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getDataResult` получает геоданные для IP-адреса из источника обработчика и возвращает их в объекте [Result](../result/index.md). Метод абстрактный, каждый обработчик реализует его сам.

Чтобы получить геоданные на сайте, вызывайте [Manager::getDataResult](../manager/get-data-result.md), а не метод обработчика. Класс `Manager` выбирает обработчик, кеширует результат и заполняет служебные поля.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
abstract public function getDataResult($ip, $lang = '');
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip\* | `string` | IP-адрес, для которого нужны геоданные |
| lang | `string` | Код языка названий, например `en`. По умолчанию `''` |

## Возвращаемое значение

Метод возвращает объект [Result](../result/index.md). Геоданные лежат в объекте [Data](../data/index.md), его возвращает [Result::getGeoData](../result/get-geo-data.md). Ошибки читают унаследованными методами `isSuccess` и `getErrorMessages`.

Базовый класс допускает и возврат `null`. Готовые обработчики `null` не возвращают.

| Обработчик | Ошибка в результате | Язык названий |
| --- | --- | --- |
| `GeoIP2` | Не задан путь к файлу базы, файла нет, файл не является базой MMDB или поврежден. Если адреса нет в базе, результат успешный, объект `Data` пустой. Другие сбои обработчик не превращает в ошибку и бросает исключение, они перечислены в разделе [Особенности](#features) | Из `lang`, если пусто — `en` |
| `MaxMind` | Не заданы `USER_ID` или `LICENSE_KEY`, сервис не ответил, вернул статус не `200` или ответ не разбирается как JSON | Из `lang`, если пусто — `en` |
| `Extension` | Ошибок не возвращает. Заполняет поля из тех баз расширения `geoip`, которые доступны | Всегда `en` |
| `SypexGeo` | Сервис не ответил, вернул статус не `200` или ответ не разбирается как JSON | Из `lang`, если пусто — `en` |

## Особенности {#features}

Метод обработчика, вызванный напрямую, не проверяет [isActive](is-active.md) и [isInstalled](is-installed.md), не читает кеш и не заполняет свойства `Data::$ip` и `Data::$handlerClass`. Это делает `Manager::getDataResult`.

Обработчик `GeoIP2` бросает исключения в двух случаях:

- `\InvalidArgumentException` — файл базы существует, но не открывается на чтение, IP-адрес некорректен или адрес IPv6 передан для базы только с адресами IPv4,
- `\BadMethodCallException` — тип базы в файле не совпадает с настройкой `TYPE`, например в настройке `city`, а файл — база стран.

Если файл не является базой MMDB или поврежден, обработчик не бросает исключение, а возвращает результат с ошибкой. Метод [Manager::getDataResult](../manager/get-data-result.md#exceptions) вызывает обработчик без перехвата исключений, поэтому исключение доходит до вызывающего кода.

Свой обработчик сообщает `Manager` об исходе так:

- `null` — данных для адреса нет, `Manager` переходит к следующему обработчику,
- результат с ошибкой — `Manager` переходит к следующему обработчику. Если логирование включено методом [Manager::setLogErrors](../manager/set-log-errors.md), `Manager` передает ошибки в логгер `main.GeoIpManager`. Логгер получает ошибки, только если он описан в разделе `loggers` файла `.settings.php`,
- успешный результат — `Manager` возвращает его и следующие обработчики не опрашивает, даже если объект `Data` пустой.

Ошибку добавляют в результат методом `addError` с объектом [Error](../../../error/index.md).

## Примеры

**Пример.** Код вызывает обработчик `GeoIP2` напрямую и выводит ошибки, текст исключения или код страны:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\GeoIP2');

try
{
    $result = $handler?->getDataResult('203.0.113.10', 'en');

    if ($result === null)
    {
        echo 'Нет данных';
    }
    elseif (!$result->isSuccess())
    {
        echo htmlspecialcharsbx(implode("\n", $result->getErrorMessages()));
    }
    else
    {
        echo htmlspecialcharsbx($result->getGeoData()->countryCode);
    }
}
catch (\Exception $e)
{
    echo htmlspecialcharsbx($e->getMessage());
}
```

Если в настройках `GeoIP2` путь к файлу базы не задан или задан пустой строкой, на сайте с русским языком интерфейса код выведет:

```text
Не указан путь к файлу БД.
```

Пример своей реализации метода — в статье [Геолокация](../../../../../advanced/geolocation.md#custom-handler).

## Смотрите также

- [Manager::getDataResult](../manager/get-data-result.md)
- [Result](../result/index.md)
- [Data](../data/index.md)
- [Base::getProvidingData](get-providing-data.md)
