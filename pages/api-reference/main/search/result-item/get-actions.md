---
title: Получить список действий элемента ResultItem::getActions
description: Метод ResultItem::getActions возвращает список действий элемента результата поиска. Класс не заполняет список, поэтому метод возвращает пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getActions` возвращает список действий элемента. В классе нет метода, который заполняет этот список, поэтому метод всегда возвращает пустой массив. В JSON список попадает в ключ `actions`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getActions()
```

## Возвращаемое значение

Метод возвращает пустой массив.

## Примеры

**Пример.** Код выводит список действий элемента:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');

var_dump($item->getActions());
```

Код выведет:

```text
array(0) {
}
```

## Смотрите также

- [ResultItem::getLinks](get-links.md)
- [ResultItem::getAttributes](get-attributes.md)
