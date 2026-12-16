---
title: Получить название страны Manager::getCountryName
description: Статический метод Manager::getCountryName возвращает название страны по IP-адресу из ответа обработчика геолокации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getCountryName` возвращает название страны по IP-адресу. Название метод берет из свойства `countryName` ответа обработчика геолокации.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getCountryName($ip = '', $lang = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip | `string` | IP-адрес. По умолчанию `''` — метод берет адрес текущего посетителя из [getRealIp](get-real-ip.md) |
| lang | `string` | Код языка названия, например `en`. Если код передан, метод пропускает обработчики, которые не поддерживают этот язык. По умолчанию `''` — подходят все обработчики |

## Возвращаемое значение

Метод возвращает название страны из ответа обработчика.

- `''` — нет установленного и активного обработчика, который поддерживает язык из `lang` и отдает нужное поле, ни один такой обработчик не ответил без ошибки или адрес не передан и адрес посетителя определить не удалось.
- `null` — обработчик ответил, но названия страны для этого адреса в ответе нет.

## Исключения

Метод бросает те же исключения, что и [getDataResult](get-data-result.md#exceptions).

## Особенности

- Метод получает данные через [getDataResult](get-data-result.md) и передает поле `countryName` как обязательное. Обработчики, у которых этого поля нет в [getProvidingData](../base/get-providing-data.md), метод пропускает.
- В консольном скрипте адреса посетителя нет. Передавайте IP в параметре `ip`.

## Примеры

**Пример.** Код получает название страны на английском языке и выводит его:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$countryName = Manager::getCountryName('92.50.195.50', 'en');

if ($countryName === '' || $countryName === null)
{
    echo 'Страна не определена';
}
else
{
    echo htmlspecialcharsbx($countryName);
}
```

Если ни один обработчик с поддержкой языка `en` не вернул название страны, код выведет `Страна не определена`.

## Смотрите также

- [Manager::getCountryCode](get-country-code.md)
- [Manager::getCityName](get-city-name.md)
