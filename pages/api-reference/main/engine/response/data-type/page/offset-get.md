---
title: Получить запись по ключу Page::offsetGet
description: Метод Page::offsetGet возвращает запись страницы по ключу или null, если ключа нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::offsetGet` возвращает запись страницы по ключу. Обращение `$page['kg']` вызывает его само. Метод входит в интерфейс `ArrayAccess`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function offsetGet($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int`, `string` | Задает ключ записи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает запись или `null`, если ключа нет. PHP не выдает предупреждение о несуществующем ключе.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | В конструктор передали вместо записей `null` или число |

## Примеры

**Пример.** Код читает существующую и отсутствующую запись:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg' => 'Kilogram'], 1);

var_dump($page['kg'], $page['lb']);
```

Код выведет `string(8) "Kilogram"` и `NULL`.

## Смотрите также

- [Page::offsetExists](offset-exists.md)
- [Page::offsetSet](offset-set.md)
