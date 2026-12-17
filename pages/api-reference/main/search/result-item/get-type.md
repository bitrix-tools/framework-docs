---
title: Получить тип элемента ResultItem::getType
description: Метод ResultItem::getType возвращает тип элемента результата поиска, например file или folder.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getType` возвращает тип элемента, который задали методом [setType](set-type.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getType()
```

## Возвращаемое значение

Метод возвращает тип элемента. Если тип не задан, метод возвращает `null`.

## Примеры

**Пример.** Код задает тип элемента и выводит его:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))->setType('unit');

echo $item->getType();
```

Код выведет `unit`.

## Смотрите также

- [ResultItem::setType](set-type.md)
