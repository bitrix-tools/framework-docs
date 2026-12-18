---
title: Получить название элемента ResultItem::getTitle
description: Метод ResultItem::getTitle возвращает название элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getTitle` возвращает название элемента, которое задали в конструкторе или методом [setTitle](set-title.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getTitle()
```

## Возвращаемое значение

Метод возвращает название в том виде, в котором его передали.

## Примеры

**Пример.** Код создает элемент и выводит его название:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');

echo $item->getTitle();
```

Код выведет `Kilogram`.

## Смотрите также

- [ResultItem::setTitle](set-title.md)
