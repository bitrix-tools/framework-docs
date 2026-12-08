---
title: Проверить, есть ли объект с ключом Collection::hasByPrimary
description: Метод Collection::hasByPrimary проверяет, есть ли в коллекции объект с указанным первичным ключом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::hasByPrimary` проверяет, есть ли в коллекции объект с указанным первичным ключом. Метод проверяет только объекты коллекции и не обращается к базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function hasByPrimary($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `mixed` | Задает первичный ключ. Для простого ключа — значение, например `5` или `'en'`, либо массив `['ID' => 5]`. Для составного ключа — массив с каждым полем ключа |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Метод приводит значение к типу поля ключа. Поэтому строка `'5'` находит объект с ключом `5`.

## Возвращаемое значение

Метод возвращает `true`, если объект с таким ключом есть в коллекции, иначе `false`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В метод передали одно значение, а первичный ключ таблицы составной |

## Примеры

**Пример.** Код проверяет коллекцию языков по двум ключам. Запросов к базе данных нет:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

var_dump($languages->hasByPrimary('ru'), $languages->hasByPrimary(['LID' => 'de']));
```

Код выведет `bool(true) bool(false)`.

## Смотрите также

- [Collection::getByPrimary](get-by-primary.md)
- [Collection::has](has.md)
