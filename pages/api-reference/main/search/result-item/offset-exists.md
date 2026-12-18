---
title: Проверить ключ данных элемента ResultItem::offsetExists
description: Метод ResultItem::offsetExists проверяет, есть ли ключ в данных элемента результата поиска. PHP вызывает его для isset и empty.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::offsetExists` проверяет, есть ли ключ в данных элемента. PHP вызывает метод сам для `isset($item['title'])` и `empty($item['title'])`. Ключи те же, что у массива [jsonSerialize](json-serialize.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function offsetExists($offset): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `string` | Задает ключ данных, например `title` или `links` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если ключ есть в данных элемента, даже если его значение `null`. Для других ключей метод возвращает `false`.

## Примеры

**Пример.** Код проверяет ключи элемента без подзаголовка:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');

var_dump(isset($item['subTitle']), isset($item['showLink']));
```

Код выведет:

```text
bool(true)
bool(false)
```

Ключ `subTitle` есть, хотя подзаголовок не задан. Ключа `showLink` в данных нет, ссылка на просмотр хранится в `links`.

## Смотрите также

- [ResultItem::offsetGet](offset-get.md)
- [ResultItem::jsonSerialize](json-serialize.md)
