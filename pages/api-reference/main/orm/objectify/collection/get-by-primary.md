---
title: Получить объект по ключу Collection::getByPrimary
description: Метод Collection::getByPrimary возвращает объект коллекции по первичному ключу или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::getByPrimary` возвращает объект коллекции по первичному ключу. Метод ищет только среди объектов коллекции и не обращается к базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function getByPrimary($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `mixed` | Задает первичный ключ. Для простого ключа — значение, например `5` или `'en'`, либо массив `['ID' => 5]`. Для составного ключа — массив с каждым полем ключа |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

Метод приводит значение к типу поля ключа. Поэтому строка `'5'` находит объект с ключом `5`.

## Возвращаемое значение

Метод возвращает объект [EntityObject](../entity-object/index.md). Если объекта с таким ключом в коллекции нет, метод возвращает `null`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В метод передали одно значение, а первичный ключ таблицы составной |

## Примеры

**Пример.** Код загружает языки коллекцией и берет из нее объект по ключу `ru` и по ключу `de`, которого нет в коллекции:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$languages->fill(['NAME']);

$language = $languages->getByPrimary('ru');
echo $language->getName();
var_dump($languages->getByPrimary('de'));
```

Код выведет `Russian` и `NULL`.

## Смотрите также

- [Collection::hasByPrimary](has-by-primary.md)
- [Collection::find](find.md)
