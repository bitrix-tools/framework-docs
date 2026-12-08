---
title: Убрать объект по ключу Collection::removeByPrimary
description: Метод Collection::removeByPrimary убирает объект из коллекции по первичному ключу. Метод не удаляет запись в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::removeByPrimary` убирает объект из коллекции по первичному ключу. Метод работает как [remove](remove.md), но принимает ключ вместо объекта. Запись в базе данных остается.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function removeByPrimary($primary)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primary\* | `mixed` | Задает первичный ключ. Для простого ключа — значение, например `5` или `'en'`, либо массив `['ID' => 5]`. Для составного ключа — массив с каждым полем ключа |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В метод передали одно значение, а первичный ключ таблицы составной |

## Особенности

- Если объекта с таким ключом в коллекции нет, метод все равно ставит отметку «удален». Для отметки метод создает объект по ключу без запроса к базе данных.
- В отличие от [remove](remove.md), метод не проверяет, удалена ли запись объекта.

## Примеры

**Пример.** Код убирает язык из коллекции по ключу. Запросов к базе данных нет:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);
$languages->removeByPrimary('en');

echo count($languages) . ' ' . implode(',', $languages->getLidList());
```

Код выведет `1 ru`.

## Смотрите также

- [Collection::remove](remove.md)
- [Collection::sysRemove](sys-remove.md)
