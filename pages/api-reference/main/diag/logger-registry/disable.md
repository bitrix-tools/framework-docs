---
title: Выключить журнал LoggerRegistry::disable
description: Метод LoggerRegistry::disable выключает журнал по идентификатору и удаляет настройку модуля loggers. Значение N он не записывает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerRegistry::disable` выключает журнал по идентификатору. Он удаляет настройку `logger_is_enabled_<идентификатор>` модуля `loggers`.

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerRegistry`:

```php
public function disable(string $loggerId): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| loggerId\* | `string` | Задает идентификатор журнала, например `demo.logger` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод удаляет настройку методом [Option::delete](../../config/option/delete.md), а не записывает `N`. Поэтому после выключения настройки в базе нет.
- Повторный вызов для выключенного журнала ничего не меняет.

## Примеры

**Пример.** Код включает демо-журнал, выключает его и печатает состояние. Блок `finally` возвращает исходное состояние:

```php
<?php
use Bitrix\Main\Diag\LoggerRegistry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$registry = new LoggerRegistry();
$wasEnabled = $registry->isEnabled('demo.logger');

try
{
    $registry->enable('demo.logger');
    $registry->disable('demo.logger');

    if ($registry->isEnabled('demo.logger'))
    {
        echo 'журнал demo.logger включен';
    }
    else
    {
        echo 'журнал demo.logger выключен';
    }
}
finally
{
    if ($wasEnabled)
    {
        $registry->enable('demo.logger');
    }
}
```

Код печатает, включен ли журнал после удаления настройки.

## Смотрите также

- [LoggerRegistry::enable](enable.md)
- [LoggerRegistry::isEnabled](is-enabled.md)
