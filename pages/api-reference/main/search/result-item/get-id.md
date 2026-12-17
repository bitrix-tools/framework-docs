---
title: Получить идентификатор элемента ResultItem::getId
description: Метод ResultItem::getId возвращает идентификатор элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getId` возвращает идентификатор элемента, который задали в конструкторе или методом [setId](set-id.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getId()
```

## Возвращаемое значение

Метод возвращает идентификатор в том виде, в котором его передали, без приведения типа. Если идентификатор не задан, метод возвращает `null`.

## Примеры

**Пример.** Код создает элемент без идентификатора, задает идентификатор и выводит значения:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');
var_dump($item->getId());

$item->setId('kg');
var_dump($item->getId());
```

Код выведет:

```text
NULL
string(2) "kg"
```

## Смотрите также

- [ResultItem::setId](set-id.md)
