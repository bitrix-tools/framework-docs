---
title: Получить текущий объект EventMessageThemeCompiler::getInstance
description: Статический метод EventMessageThemeCompiler::getInstance возвращает текущий объект сборки письма. Если объект не создан, метод бросает ObjectNotFoundException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getInstance` возвращает объект, который сохранил [createInstance](create-instance.md). Его вызывают из тела почтового шаблона и из компонентов письма, чтобы прочитать сайт, язык и шаблон сайта текущего письма.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public static function getInstance()
```

## Возвращаемое значение

Метод возвращает текущий объект `EventMessageThemeCompiler`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ObjectNotFoundException` | Объект не создан методом [createInstance](create-instance.md) или уже сброшен методом [unsetInstance](unset-instance.md) |

## Примеры

**Пример.** Код вызывает метод без текущего объекта, перехватывает исключение, затем создает объект и получает его. В `finally` объект сбрасывается:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    EventMessageThemeCompiler::getInstance();
}
catch (\Bitrix\Main\ObjectNotFoundException $e)
{
    echo $e->getMessage() . PHP_EOL;
}

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    var_dump(EventMessageThemeCompiler::getInstance() === $compiler);
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
createInstance() should be called before getInstance()
bool(true)
```

## Смотрите также

- [EventMessageThemeCompiler::createInstance](create-instance.md)
- [EventMessageThemeCompiler::unsetInstance](unset-instance.md)
