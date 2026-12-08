---
title: Задать запись по ключу Page::offsetSet
description: Метод Page::offsetSet задает запись страницы по ключу или добавляет ее в конец, если ключ не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::offsetSet` задает запись страницы по ключу. Присваивание `$page['kg'] = ...` вызывает его само. Метод входит в интерфейс `ArrayAccess`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int`, `string`, `null` | Задает ключ записи. Если передать `null`, метод добавит запись в конец, как `$page[] = $value` |
| value\* | `mixed` | Задает запись |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Метод не меняет общее число записей. После добавления записей метод [getTotalCount](get-total-count.md) вернет прежнее значение.

## Примеры

**Пример.** Код заменяет одну запись и добавляет другую в конец:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g'], 2);
$page[1] = 'lb';
$page[] = 'oz';

echo implode(',', $page->getItems()) . ' ' . $page->getTotalCount();
```

Код выведет `kg,lb,oz 2`.

## Смотрите также

- [Page::offsetGet](offset-get.md)
- [Page::offsetUnset](offset-unset.md)
