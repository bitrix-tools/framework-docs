---
title: Задать идентификатор элемента ResultItem::setId
description: Метод ResultItem::setId задает идентификатор элемента результата поиска.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::setId` задает идентификатор элемента. В JSON идентификатор попадает в ключ `id`.

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function setId($id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| id\* | `mixed` | Задает идентификатор, например число или строковый код. Метод сохраняет значение без проверки и приведения типа |

## Возвращаемое значение

Метод возвращает тот же объект `ResultItem`, чтобы продолжить цепочку вызовов.

## Примеры

**Пример.** Код задает идентификатор и выводит данные элемента по ключу `id`:

```php
<?php
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = (new ResultItem('Kilogram', '/units/kg/'))->setId(7);

var_dump($item['id']);
```

Код выведет `int(7)`.

## Смотрите также

- [ResultItem::getId](get-id.md)
