---
title: Получить элемент по индексу Collection::offsetGet
description: Метод Collection::offsetGet всегда выбрасывает NotImplementedException, потому что коллекция ORM не поддерживает чтение $collection[...].
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::offsetGet` нужен интерфейсу `ArrayAccess` для чтения `$collection[$offset]`. Коллекция ORM чтение по индексу не поддерживает, поэтому метод всегда выбрасывает исключение. Метод [getByPrimary](get-by-primary.md) возвращает объект по ключу, массив из [getAll](get-all.md) — объект по номеру.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function offsetGet($offset)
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

**Пример.** Код читает язык по индексу и по ключу:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\NotImplementedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

try
{
    $language = $languages[0];
}
catch (NotImplementedException $exception)
{
    echo get_class($exception) . PHP_EOL;
}

echo $languages->getByPrimary('ru')->getLid();
```

Код выведет `Bitrix\Main\NotImplementedException` и `ru`.

## Смотрите также

- [Collection::getByPrimary](get-by-primary.md)
- [Collection::getAll](get-all.md)
