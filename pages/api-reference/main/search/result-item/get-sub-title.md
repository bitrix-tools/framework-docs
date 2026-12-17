---
title: Получить подзаголовок элемента ResultItem::getSubTitle
description: Метод ResultItem::getSubTitle возвращает подзаголовок элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getSubTitle` возвращает подзаголовок элемента, который задали методом [setSubTitle](set-sub-title.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getSubTitle()
```

## Возвращаемое значение

Метод возвращает подзаголовок. Если подзаголовок не задан, метод возвращает `null`.

## Примеры

**Пример.** Код задает подзаголовок элемента и выводит его:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))->setSubTitle('Unit of mass');

echo $item->getSubTitle();
```

Код выведет `Unit of mass`.

## Смотрите также

- [ResultItem::setSubTitle](set-sub-title.md)
