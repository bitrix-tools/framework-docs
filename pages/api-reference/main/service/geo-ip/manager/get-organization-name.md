---
title: Получить название организации Manager::getOrganizationName
description: Статический метод Manager::getOrganizationName возвращает название организации, которой принадлежит IP-адрес, из ответа обработчика геолокации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getOrganizationName` возвращает название организации, которой принадлежит IP-адрес. Название метод берет из свойства `organizationName` ответа обработчика геолокации.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getOrganizationName($ip = '', $lang = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip | `string` | IP-адрес. По умолчанию `''` — метод берет адрес текущего посетителя из [getRealIp](get-real-ip.md) |
| lang | `string` | Код языка, например `en`. Если код передан, метод пропускает обработчики, которые не поддерживают этот язык. По умолчанию `''` — подходят все обработчики |

## Возвращаемое значение

Метод возвращает название организации из ответа обработчика.

- `''` — нет установленного и активного обработчика, который поддерживает язык из `lang` и отдает нужное поле, ни один такой обработчик не ответил без ошибки или адрес не передан и адрес посетителя определить не удалось.
- `null` — обработчик ответил, но названия организации для этого адреса в ответе нет.

## Исключения

Метод бросает те же исключения, что и [getDataResult](get-data-result.md#exceptions).

## Особенности

- Метод получает данные через [getDataResult](get-data-result.md) и передает поле `organizationName` как обязательное. Обработчики, у которых этого поля нет в [getProvidingData](../base/get-providing-data.md), метод пропускает.
- В консольном скрипте адреса посетителя нет. Передавайте IP в параметре `ip`.

## Примеры

**Пример.** Код получает название организации для адреса и выводит его:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$organization = Manager::getOrganizationName('92.50.195.50');

if ($organization === '' || $organization === null)
{
    echo 'Организация не определена';
}
else
{
    echo htmlspecialcharsbx($organization);
}
```

Если ни один обработчик не вернул название организации, код выведет `Организация не определена`.

## Смотрите также

- [Manager::getIspName](get-isp-name.md)
- [Manager::getDataResult](get-data-result.md)
