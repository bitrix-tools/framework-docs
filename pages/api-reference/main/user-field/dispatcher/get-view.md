---
title: Получить объект вывода Dispatcher::getView
description: Метод Dispatcher::getView возвращает заданный объект вывода с интерфейсом IDisplay, а без него выбрасывает ObjectNotFoundException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::getView` возвращает объект вывода, который задан методом [setView](set-view.md).

Если объект не задан, метод выбрасывает исключение. Поэтому код, который выводит поля через [getResult](get-result.md), сначала задает объект.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function getView()
```

## Возвращаемое значение

Метод возвращает объект с интерфейсом [Bitrix\Main\UserField\IDisplay](../i-display/index.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ObjectNotFoundException` | Объект вывода не задан методом [setView](set-view.md) |

## Примеры

**Пример.** Код вызывает метод без объекта вывода и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\ObjectNotFoundException;
use Bitrix\Main\UserField\Dispatcher;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dispatcher = new Dispatcher();

try
{
    $dispatcher->getView();
}
catch (ObjectNotFoundException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Не задан объект вывода`.

## Смотрите также

- [setView](set-view.md)
- [getResult](get-result.md)
