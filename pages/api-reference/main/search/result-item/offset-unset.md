---
title: Удалить значение как из массива ResultItem::offsetUnset
description: Метод ResultItem::offsetUnset запрещает удаление данных элемента результата поиска как из массива и выбрасывает NotSupportedException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::offsetUnset` запрещает удаление данных элемента как из массива, например `unset($item['subTitle'])`. PHP вызывает метод сам при таком удалении, и метод всегда выбрасывает исключение. Чтобы удалить атрибут, используйте метод [unsetAttribute](unset-attribute.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Принимает ключ, который PHP передает при удалении. Метод его не использует |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | При любом вызове |

## Примеры

**Пример.** Код пытается удалить подзаголовок как из массива и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\NotSupportedException;
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');

try
{
    unset($item['subTitle']);
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `ResultItem provides ArrayAccess only for reading`.

## Смотрите также

- [ResultItem::offsetSet](offset-set.md)
- [ResultItem::unsetAttribute](unset-attribute.md)
