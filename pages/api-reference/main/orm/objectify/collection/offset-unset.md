---
title: Удалить элемент по индексу Collection::offsetUnset
description: Метод Collection::offsetUnset всегда выбрасывает NotImplementedException, потому что коллекция ORM не поддерживает вызов unset($collection[...]).
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::offsetUnset` нужен интерфейсу `ArrayAccess` для вызова `unset($collection[$offset])`. Коллекция ORM такой вызов не поддерживает, поэтому метод всегда выбрасывает исключение. Методы [remove](remove.md) и [removeByPrimary](remove-by-primary.md) убирают объект из коллекции.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function offsetUnset($offset): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Задает индекс. Метод его не использует |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод не возвращает значение, потому что всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | При любом вызове |

## Примеры

**Пример.** Код убирает язык через `unset` и через `removeByPrimary`:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\NotImplementedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

try
{
    unset($languages['en']);
}
catch (NotImplementedException $exception)
{
    echo get_class($exception) . PHP_EOL;
}

$languages->removeByPrimary('en');
echo count($languages);
```

Код выведет `Bitrix\Main\NotImplementedException` и `1`.

## Смотрите также

- [Collection::removeByPrimary](remove-by-primary.md)
- [Collection::remove](remove.md)
