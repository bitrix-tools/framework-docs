---
title: Проверить, есть ли объект в коллекции Collection::has
description: Метод Collection::has проверяет, есть ли в коллекции объект с тем же первичным ключом, что у переданного объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::has` проверяет, есть ли в коллекции объект с тем же первичным ключом, что у переданного объекта. Метод сравнивает ключи, а не сами объекты, поэтому другой объект с тем же ключом тоже дает `true`.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function has(EntityObject $object)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| object\* | [EntityObject](../entity-object/index.md) | Задает объект таблицы коллекции |

## Возвращаемое значение

Метод возвращает `true`, если объект с таким ключом есть в коллекции, иначе `false`. У нового объекта без первичного ключа ключ — хеш объекта, поэтому метод возвращает `true` только для того же объекта.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Объект принадлежит другой таблице |

## Примеры

**Пример.** Код создает коллекцию языков и проверяет ее другим объектом с тем же ключом. Запросов к базе данных нет:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::wakeUpCollection(['en', 'ru']);

var_dump($languages->has(LanguageTable::wakeUpObject('en')));
```

Код выведет `bool(true)`.

## Смотрите также

- [Collection::hasByPrimary](has-by-primary.md)
- [Collection::getByPrimary](get-by-primary.md)
