---
title: Создать элемент результата поиска ResultItem::__construct
description: Конструктор ResultItem создает элемент результата поиска с названием, ссылкой на просмотр и идентификатором.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ResultItem::__construct` создает элемент результата поиска. Конструктор задает название методом [setTitle](set-title.md), ссылку на просмотр методом [setShowLink](set-show-link.md) и идентификатор методом [setId](set-id.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function __construct($title, $showLink, $id = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Задает название элемента |
| showLink\* | `Bitrix\Main\Web\Uri` или `string` | Задает ссылку на просмотр элемента. Строку конструктор преобразует в объект [Uri](../../web/uri/index.md) и добавляет ссылку в список ссылок под именем `show` |
| id | `mixed` | Задает идентификатор элемента, например число или строковый код. По умолчанию — `null` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Примеры

**Пример.** Код создает элемент и выводит его ссылки:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/', 'kg');

echo json_encode($item->getLinks(), JSON_UNESCAPED_SLASHES);
```

Код выведет `{"show":"/units/kg/"}`.

## Смотрите также

- [ResultItem::setShowLink](set-show-link.md)
- [ResultItem::jsonSerialize](json-serialize.md)
