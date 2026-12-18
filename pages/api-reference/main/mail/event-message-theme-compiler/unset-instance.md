---
title: Сбросить текущий объект EventMessageThemeCompiler::unsetInstance
description: Статический метод EventMessageThemeCompiler::unsetInstance сбрасывает текущий объект сборки письма. После сброса getInstance бросает ObjectNotFoundException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::unsetInstance` сбрасывает объект, который сохранил [createInstance](create-instance.md). После сброса метод [getInstance](get-instance.md) бросает исключение.

`EventMessageCompiler::setMailBody` вызывает метод после сборки тела письма, поэтому следующий вызов `createInstance` не получает объект предыдущего письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public static function unsetInstance()
```

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Если текущего объекта нет, метод ничего не делает и не бросает исключение. Поэтому его можно вызывать в `finally` без проверки.

## Примеры

**Пример.** Код сбрасывает объект и проверяет, что `getInstance` больше его не возвращает:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    EventMessageThemeCompiler::unsetInstance();

    try
    {
        EventMessageThemeCompiler::getInstance();
    }
    catch (\Bitrix\Main\ObjectNotFoundException $e)
    {
        echo $e->getMessage() . PHP_EOL;
    }
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
createInstance() should be called before getInstance()
```

## Смотрите также

- [EventMessageThemeCompiler::createInstance](create-instance.md)
- [EventMessageThemeCompiler::getInstance](get-instance.md)
