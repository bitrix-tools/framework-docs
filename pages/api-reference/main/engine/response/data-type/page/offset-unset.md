---
title: Удалить запись по ключу Page::offsetUnset
description: Метод Page::offsetUnset удаляет запись страницы по ключу. Метод не меняет ключи остальных записей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Page::offsetUnset` удаляет запись страницы по ключу. Конструкция `unset($page['kg'])` вызывает его сама. Метод входит в интерфейс `ArrayAccess`.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\DataType\Page`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `int`, `string` | Задает ключ записи |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Метод не перенумеровывает оставшиеся записи. Если удалить запись из списка с номерами, в JSON записи попадут объектом с ключами, а не массивом.

## Примеры

**Пример.** Код удаляет первую запись и выводит JSON страницы:

```php
<?php
use Bitrix\Main\Engine\Response\DataType\Page;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$page = new Page('units', ['kg', 'g', 't'], 3);
unset($page[0]);

echo json_encode($page);
```

Код выведет `{"units":{"1":"g","2":"t"}}`.

## Смотрите также

- [Page::offsetSet](offset-set.md)
- [Page::jsonSerialize](json-serialize.md)
