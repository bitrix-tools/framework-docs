---
title: Проверить элемент по индексу Collection::offsetExists
description: Метод Collection::offsetExists всегда выбрасывает NotImplementedException, потому что коллекция ORM не поддерживает проверку isset($collection[...]).
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::offsetExists` нужен интерфейсу `ArrayAccess` для проверки `isset($collection[$offset])`. Коллекция ORM такую проверку не поддерживает, поэтому метод всегда выбрасывает исключение. Методы [hasByPrimary](has-by-primary.md) и [has](has.md) проверяют, есть ли объект в коллекции.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function offsetExists($offset): bool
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
| `Bitrix\Main\NotImplementedException` | При любом вызове, в том числе из `isset` и `empty` |

## Примеры

**Пример.** Код проверяет язык через `isset` и через `hasByPrimary`:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\NotImplementedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

try
{
    var_dump(isset($languages['en']));
}
catch (NotImplementedException $exception)
{
    echo 'isset: ' . get_class($exception) . PHP_EOL;
}

var_dump($languages->hasByPrimary('en'));
```

Код выведет `isset: Bitrix\Main\NotImplementedException` и `bool(true)`.

## Смотрите также

- [Collection::hasByPrimary](has-by-primary.md)
- [Collection::offsetGet](offset-get.md)
