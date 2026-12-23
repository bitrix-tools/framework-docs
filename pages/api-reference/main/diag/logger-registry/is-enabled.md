---
title: Проверить журнал LoggerRegistry::isEnabled
description: Метод LoggerRegistry::isEnabled проверяет, включен ли журнал. Он сравнивает значение настройки строго с Y.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerRegistry::isEnabled` проверяет, включен ли журнал с заданным идентификатором. Метод читает настройку `logger_is_enabled_<идентификатор>` модуля `loggers` и сравнивает значение с `Y`.

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerRegistry`:

```php
public function isEnabled(string $loggerId): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| loggerId\* | `string` | Задает идентификатор журнала, например `demo.logger` |

## Возвращаемое значение

Метод возвращает `true`, если значение настройки равно `Y`, и `false` в остальных случаях, в том числе когда настройки нет.

## Особенности

- Сравнение строгое: значение `y` в нижнем регистре метод считает выключенным.
- Метод вызывается из [LoggerFactory::createById](../logger-factory/create-by-id.md), если проверку реестра не отключили параметром `isCheckEnabledFromRegistry`.
- Отсутствие настройки метод считает выключенным журналом, а не ошибкой.

## Примеры

**Пример.** Код выключает демо-журнал, включает его снова и печатает признак для обоих состояний. Блок `finally` возвращает исходное состояние:

```php
<?php
use Bitrix\Main\Diag\LoggerRegistry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$registry = new LoggerRegistry();
$wasEnabled = $registry->isEnabled('demo.logger');

try
{
    $registry->disable('demo.logger');
    echo 'после disable: ' . var_export($registry->isEnabled('demo.logger'), true) . "\n";

    $registry->enable('demo.logger');
    echo 'после enable: ' . var_export($registry->isEnabled('demo.logger'), true) . "\n";
}
finally
{
    if ($wasEnabled)
    {
        $registry->enable('demo.logger');
    }
    else
    {
        $registry->disable('demo.logger');
    }
}
```

Код печатает признак после выключения и после включения.

## Смотрите также

- [LoggerRegistry::enable](enable.md)
- [LoggerRegistry::disable](disable.md)
- [LoggerFactory::createById](../logger-factory/create-by-id.md)
