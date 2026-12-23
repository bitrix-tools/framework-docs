---
title: Получить включенные журналы LoggerRegistry::getEnabledLoggersIds
description: Метод LoggerRegistry::getEnabledLoggersIds возвращает идентификаторы всех включенных журналов. Объявлен тип iterable, а возвращается массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `LoggerRegistry::getEnabledLoggersIds` возвращает идентификаторы всех включенных журналов. Метод читает настройки модуля `loggers` и отбирает те, что начинаются с `logger_is_enabled_` и равны `Y`.

Сигнатура метода в классе `Bitrix\Main\Diag\LoggerRegistry`:

```php
public function getEnabledLoggersIds(): iterable
```

## Возвращаемое значение

Метод возвращает массив идентификаторов без префикса. Если включенных журналов нет, массив пустой.

## Особенности

- Тип возврата объявлен как `iterable`, а фактически метод возвращает массив. Поэтому результат можно перебрать в `foreach` и применить к нему функции для массивов.
- Порядок идентификаторов совпадает с порядком настроек, который вернул [Option::getForModule](../../config/option/get-for-module.md). Порядок не гарантирован.
- Метод читает все настройки модуля `loggers`, а не только настройки журналов. Остальные он отбрасывает по префиксу.

## Примеры

**Пример.** Код включает демо-журнал и печатает, попал ли идентификатор в список. Блок `finally` возвращает исходное состояние:

```php
<?php
use Bitrix\Main\Diag\LoggerRegistry;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$registry = new LoggerRegistry();
$wasEnabled = $registry->isEnabled('demo.logger');

try
{
    $registry->enable('demo.logger');
    $ids = $registry->getEnabledLoggersIds();

    echo 'массив: ' . var_export(is_array($ids), true) . "\n";
    echo 'demo.logger в списке: ' . var_export(in_array('demo.logger', $ids, true), true) . "\n";
}
finally
{
    if (!$wasEnabled)
    {
        $registry->disable('demo.logger');
    }
}
```

Код печатает тип результата и наличие идентификатора в списке.

## Смотрите также

- [LoggerRegistry::isEnabled](is-enabled.md)
- [LoggerRegistry::enable](enable.md)
- [Option::getForModule](../../config/option/get-for-module.md)
