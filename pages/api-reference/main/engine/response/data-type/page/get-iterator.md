---
title: Получить итератор записей Page::getIterator
description: Метод Page::getIterator возвращает итератор ArrayIterator по записям страницы. Через него объект перебирают в foreach.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::getIterator` возвращает итератор по записям страницы. Конструкция `foreach` вызывает его сама. Метод входит в интерфейс `IteratorAggregate`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function getIterator()
```

## Возвращаемое значение

Метод возвращает новый объект `ArrayIterator` с копией массива записей.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | В конструктор передали вместо записей не массив и не объект, например `null` или число |

## Примеры

**Пример.** Код перебирает записи страницы в `foreach`:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg' => 'Kilogram', 'g' => 'Gram'], 2);

foreach ($page as $code => $title)
{
    echo $code . '=' . $title . PHP_EOL;
}
```

Код выведет:

```text
kg=Kilogram
g=Gram
```

## Смотрите также

- [Page::getItems](get-items.md)
