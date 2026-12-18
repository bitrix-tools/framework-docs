---
title: Получить ссылку на просмотр элемента ResultItem::getShowLink
description: Метод ResultItem::getShowLink возвращает ссылку на просмотр элемента результата поиска объектом Uri.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::getShowLink` возвращает ссылку на просмотр элемента, которую задали в конструкторе или методом [setShowLink](set-show-link.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function getShowLink()
```

## Возвращаемое значение

Метод возвращает объект [Uri](../../web/uri/index.md), даже если ссылку передали строкой.

## Особенности

Методы [setLinks](set-links.md) и [addLink](add-link.md) меняют ссылку `show` в списке ссылок, но не меняют значение `getShowLink`. После их вызова метод возвращает прежнюю ссылку, даже если в списке ссылок и в JSON она другая или ее нет.

## Примеры

**Пример.** Код получает ссылку на просмотр и выводит ее строкой:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');
$showLink = $item->getShowLink();

echo get_class($showLink) . ' ' . $showLink->getUri();
```

Код выведет `Bitrix\Main\Web\Uri /units/kg/`.

## Смотрите также

- [ResultItem::setShowLink](set-show-link.md)
- [ResultItem::getLinks](get-links.md)
