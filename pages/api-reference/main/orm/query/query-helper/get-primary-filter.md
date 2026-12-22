---
title: Построить условие по первичным ключам QueryHelper::getPrimaryFilter
description: Метод QueryHelper::getPrimaryFilter строит объект ConditionTree с условием IN по списку значений первичного ключа и не поддерживает составной ключ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `QueryHelper::getPrimaryFilter` строит дерево условий [ConditionTree](../filter/condition-tree/index.md), которое отбирает записи по списку первичных ключей. Метод [decompose](decompose.md) вызывает его, чтобы следующие запросы читали только записи, найденные первым запросом.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\QueryHelper`:

```php
public static function getPrimaryFilter($primaryNames, $primaryValues)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| primaryNames\* | `array` | Задает имена полей первичного ключа, например `['ID']`. Метод [Entity::getPrimaryArray](../../entity/get-primary-array.md) возвращает список полей ключа сущности |
| primaryValues\* | `array` | Задает список записей. Каждая запись — массив или объект ORM, в котором значение ключа доступно по имени поля ключа, например `[['ID' => 1], ['ID' => 3]]` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\ORM\Query\Filter\ConditionTree`. Если в ключе одно поле, в дереве одно условие [whereIn](../filter/condition-tree/where-in.md) со значениями ключа из всех записей.

## Особенности

- Если список записей пустой, метод возвращает дерево без условий. Метод `whereIn` не добавляет условие для пустого списка. Запрос с таким фильтром возвращает все записи. Проверяйте список до вызова.
- Метод не поддерживает составной первичный ключ. Для нескольких полей ключа метод задает логику `OR` и строит условие для каждой записи, но не добавляет эти условия в дерево. В итоге метод возвращает пустое дерево, и запрос с таким фильтром возвращает все записи. Для составного ключа соберите условие сами из вложенных `ConditionTree`.

## Примеры

**Пример.** Код строит условие по двум идентификаторам языков и проверяет SQL-запрос, не выполняя его:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\QueryHelper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = QueryHelper::getPrimaryFilter(['LID'], [['LID' => 'en'], ['LID' => 'ru']]);

$sql = LanguageTable::query()->setSelect(['LID'])->where($filter)->getQuery();

echo str_contains($sql, "`LID` IN ('en', 'ru')") ? 'IN filter' : 'other';
echo "\n";
echo count(QueryHelper::getPrimaryFilter(['LID'], [])->getConditions());
```

На сайте с MySQL код выведет:

```text
IN filter
0
```

Для пустого списка записей метод вернул дерево без условий.

## Смотрите также

- [QueryHelper::decompose](decompose.md)
- [ConditionTree::whereIn](../filter/condition-tree/where-in.md)
- [ConditionTree::where](../filter/condition-tree/where.md)
