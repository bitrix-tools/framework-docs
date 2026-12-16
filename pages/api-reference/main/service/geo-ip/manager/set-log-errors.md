---
title: Включить запись ошибок в лог Manager::setLogErrors
description: Статический метод Manager::setLogErrors включает и выключает запись ошибок обработчиков геолокации в логгер main.GeoIpManager.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::setLogErrors` включает и выключает запись ошибок обработчиков геолокации в лог. Метод [getDataResult](get-data-result.md) пропускает обработчик, который вернул ошибку, и не передает ошибку в результат. Запись в логе показывает причину пустого ответа.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function setLogErrors($isLog)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isLog\* | `bool` | `true` включает запись ошибок, `false` выключает. По умолчанию запись выключена |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Ошибки пишет логгер с идентификатором `main.GeoIpManager`. Без настройки этого логгера в секции `loggers` файла `.settings.php` ошибки никуда не записываются. Как настроить логгер — в разделе [Настройка в .settings.php](../../../../../advanced/logger.md#loggers-settings) статьи «Логгеры».
- В лог попадает ответ обработчика с ошибкой. Если обработчик вернул `null` вместо результата, записи нет.
- Запись в лог содержит IP-адрес, язык, идентификатор записи обработчика, тексты ошибок и стек вызовов.
- Настройка действует до конца хита для всех вызовов класса `Manager`.

## Примеры

**Пример.** Код включает запись ошибок на время одного запроса геоданных и выключает ее в блоке `finally`:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Manager::setLogErrors(true);

try
{
    $geoResult = Manager::getDataResult('92.50.195.50');
}
finally
{
    Manager::setLogErrors(false);
}

echo $geoResult === null ? 'Нет данных, проверьте лог main.GeoIpManager' : 'Данные получены';
```

Если ни один обработчик не ответил без ошибки, код выведет `Нет данных, проверьте лог main.GeoIpManager`.

## Смотрите также

- [Manager::getDataResult](get-data-result.md)
- [LoggerFactory](../../../diag/logger-factory/index.md)
