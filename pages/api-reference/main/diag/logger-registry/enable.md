---
title: Включить журнал LoggerRegistry::enable
description: Метод LoggerRegistry::enable записывает признак включения журнала в настройку модуля loggers со значением Y.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerRegistry::enable` включает журнал по идентификатору. Он записывает настройку `logger_is_enabled_<идентификатор>` модуля `loggers` со значением `Y` методом [Option::set](../../config/option/set.md).

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerRegistry`:

```php
public function enable(string $loggerId): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| loggerId\* | `string` | Задает идентификатор журнала, например `demo.logger` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Повторный вызов для включенного журнала ничего не меняет: значение уже равно `Y`.

## Примеры

**Пример.** Код включает демо-журнал и печатает состояние журнала после записи. В блоке `finally` код возвращает исходное состояние:

```php
<?php
use Bitrix\Main\Diag\LoggerRegistry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$registry = new LoggerRegistry();
$wasEnabled = $registry->isEnabled('demo.logger');

try
{
    $registry->enable('demo.logger');

    if ($registry->isEnabled('demo.logger'))
    {
        echo 'журнал demo.logger включен';
    }
    else
    {
        echo 'состояние журнала demo.logger не изменилось';
    }
}
finally
{
    if (!$wasEnabled)
    {
        $registry->disable('demo.logger');
    }
}
```

Код печатает, включен ли журнал после записи.

## Смотрите также

- [LoggerRegistry::disable](disable.md)
- [LoggerRegistry::isEnabled](is-enabled.md)
- [LoggerFactory::createById](../logger-factory/create-by-id.md)
