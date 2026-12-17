---
title: Получить значение по ключу данных ResultItem::offsetGet
description: Метод ResultItem::offsetGet возвращает значение из данных элемента результата поиска по ключу. PHP вызывает его при чтении объекта как массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::offsetGet` возвращает значение из данных элемента по ключу. PHP вызывает метод сам, когда объект читают как массив, например `$item['title']`. Ключи те же, что у массива [jsonSerialize](json-serialize.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
#[\ReturnTypeWillChange]
public function offsetGet($offset)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает ключ данных, например `title` или `links` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение по ключу. Для ключа, которого нет в данных, метод возвращает `null` без предупреждения.

## Примеры

**Пример.** Код читает данные элемента как элементы массива:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/', 'kg');

var_dump($item['title'], $item['links']['show']->getUri(), $item['missing']);
```

Код выведет:

```text
string(8) "Kilogram"
string(10) "/units/kg/"
NULL
```

## Смотрите также

- [ResultItem::offsetExists](offset-exists.md)
- [ResultItem::jsonSerialize](json-serialize.md)
