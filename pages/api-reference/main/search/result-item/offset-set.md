---
title: Записать значение как в массив ResultItem::offsetSet
description: Метод ResultItem::offsetSet запрещает запись в элемент результата поиска как в массив и выбрасывает NotSupportedException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultItem::offsetSet` запрещает запись в объект как в массив, например `$item['title'] = 'Gram'`. PHP вызывает метод сам при такой записи, и метод всегда выбрасывает исключение. Чтобы изменить данные элемента, используйте методы `set*`, например [setTitle](set-title.md).

Сигнатура метода в классе `Bitrix\Main\Search\ResultItem`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Принимает ключ, который PHP передает при записи. Метод его не использует |
| value\* | `mixed` | Принимает значение, которое PHP передает при записи. Метод его не использует |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | При любом вызове |

## Примеры

**Пример.** Код пытается записать название как в массив и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\NotSupportedException;
use Bitrix\Main\Search\ResultItem;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$item = new ResultItem('Kilogram', '/units/kg/');

try
{
    $item['title'] = 'Gram';
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `ResultItem provides ArrayAccess only for reading`.

## Смотрите также

- [ResultItem::offsetUnset](offset-unset.md)
- [ResultItem::setTitle](set-title.md)
