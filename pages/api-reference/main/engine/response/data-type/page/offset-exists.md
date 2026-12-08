---
title: Проверить, есть ли запись Page::offsetExists
description: Метод Page::offsetExists проверяет, есть ли в записях страницы ключ. Для записи со значением null метод тоже возвращает true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::offsetExists` проверяет, есть ли в записях страницы заданный ключ. Функции `isset` и `empty` для объекта вызывают его сами. Метод входит в интерфейс `ArrayAccess`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function offsetExists($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int`, `string` | Задает ключ записи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если ключ есть в записях, иначе `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `TypeError` | Ключа нет, а в конструктор передали вместо записей `null` или число |

## Особенности

Для записи со значением `null` метод тоже возвращает `true`. Поэтому `isset($page['oz'])` для такой записи вернет `true`, а для обычного массива — `false`.

## Примеры

**Пример.** Код проверяет обычную запись, запись со значением `null` и отсутствующий ключ:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg' => 'Kilogram', 'oz' => null], 2);

var_dump(isset($page['kg']), isset($page['oz']), isset($page['lb']));
```

Код выведет `bool(true)`, `bool(true)` и `bool(false)`.

## Смотрите также

- [Page::offsetGet](offset-get.md)
