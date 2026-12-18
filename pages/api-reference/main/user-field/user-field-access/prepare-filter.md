---
title: Подготовить фильтр прав UserFieldAccess::prepareFilter
description: Метод UserFieldAccess::prepareFilter заменяет в фильтре коды объектов на доступные пользователю и удаляет ключи с ENTITY_ID.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::prepareFilter` готовит фильтр ORM для таблицы пользовательских полей. Он заменяет условие по коду объекта на список доступных кодов и возвращает `null`, если доступных объектов не осталось.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function prepareFilter(array $filter = []): ?array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| filter | `array` | Исходный фильтр ORM. По умолчанию — `[]`, тогда метод берет все доступные объекты |

## Возвращаемое значение

Массив с тремя элементами или `null`.

#|
|| Ключ | Описание ||
|| LOGIC<br>`string` | Логика фильтра, всегда `AND` ||
|| =ENTITY_ID<br>`array` | Коды доступных объектов со строгим сравнением ||
|| 0<br>`array` | Остаток исходного фильтра как вложенный фильтр. Для пустого исходного фильтра — пустой массив ||
|#

Метод возвращает `null`, если после отбора по доступным кодам не осталось ни одного значения.

## Особенности

Метод удаляет из фильтра все ключи, в имени которых есть `ENTITY_ID`. Значения он берет только из ключа с именем ровно `ENTITY_ID`. Поэтому запись вида `'=ENTITY_ID' => [...]` теряет значения, ключ удаляется, а сами коды в результат не попадают.

Значение ключа `ENTITY_ID` может быть строкой или массивом. Строку метод превращает в массив из одного элемента.

Если в фильтре нет ключа `ENTITY_ID`, метод подставляет все коды из `getAvailableEntityIds`.

Коды, которых нет среди доступных, метод удаляет из списка. Сравнение строгое, поэтому строка и число с одинаковым значением считаются разными.

## Примеры

**Пример.** Код проверяет четыре фильтра, пустой, с префиксом `=`, с чужим кодом и с дополнительным условием:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER', 'CRM_DEAL'];
    }
}

$access = new UserFieldAccessDemo(1);

echo json_encode($access->prepareFilter([]), JSON_UNESCAPED_SLASHES) . PHP_EOL;
echo json_encode($access->prepareFilter(['=ENTITY_ID' => ['USER']]), JSON_UNESCAPED_SLASHES) . PHP_EOL;
echo json_encode($access->prepareFilter(['ENTITY_ID' => ['IBLOCK_1']]), JSON_UNESCAPED_SLASHES) . PHP_EOL;
echo json_encode($access->prepareFilter(['ENTITY_ID' => 'USER', '=ID' => 5]), JSON_UNESCAPED_SLASHES);
```

Код выведет:

```text
{"LOGIC":"AND","=ENTITY_ID":["USER","CRM_DEAL"],"0":[]}
{"LOGIC":"AND","=ENTITY_ID":["USER","CRM_DEAL"],"0":[]}
null
{"LOGIC":"AND","=ENTITY_ID":["USER"],"0":{"=ID":5}}
```

## Смотрите также

- [canReadWithFilter](can-read-with-filter.md)
- [canRead](can-read.md)
