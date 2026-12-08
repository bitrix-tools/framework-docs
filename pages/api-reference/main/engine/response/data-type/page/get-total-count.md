---
title: Получить общее число записей Page::getTotalCount
description: Метод Page::getTotalCount возвращает общее число записей списка. Если в конструктор передали замыкание, метод вызывает его.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::getTotalCount` возвращает общее число записей во всем списке, а не на текущей странице. Если в конструктор передали замыкание, метод вызывает его и возвращает результат.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function getTotalCount()
```

## Возвращаемое значение

Метод возвращает число, которое передали в конструктор, или результат замыкания.

## Особенности

Метод не запоминает результат замыкания и вызывает замыкание при каждом обращении. Если замыкание выполняет запрос к базе данных, сохраните число в переменную и не вызывайте метод повторно.

Метод вызывает только объект `Closure`. Другое значение, например имя функции строкой, метод вернет как есть.

## Примеры

**Пример.** Код вызывает метод дважды. Метод вызывает замыкание оба раза:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$calls = 0;
$page = new Page('units', ['kg', 'g'], static function () use (&$calls)
{
    $calls++;

    return 5;
});

echo $page->getTotalCount() . ' ' . $page->getTotalCount() . ' ' . $calls;
```

Код выведет `5 5 2`.

## Смотрите также

- [Page::__construct](construct.md)
- [Page::getItems](get-items.md)
