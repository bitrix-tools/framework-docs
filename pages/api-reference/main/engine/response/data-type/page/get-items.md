---
title: Получить записи страницы Page::getItems
description: Метод Page::getItems возвращает массив записей текущей страницы списка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::getItems` возвращает записи текущей страницы. В массив попадают и изменения, которые код внес, когда обращался к объекту как к массиву.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function getItems()
```

## Возвращаемое значение

Метод возвращает массив записей. Если в конструктор передали объект `Traversable`, ключи массива — номера с нуля.

## Примеры

**Пример.** Код добавляет запись в страницу и выводит все записи:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g'], 3);
$page[] = 't';

echo implode(',', $page->getItems());
```

Код выведет `kg,g,t`.

## Смотрите также

- [Page::__construct](construct.md)
- [Page::getIterator](get-iterator.md)
