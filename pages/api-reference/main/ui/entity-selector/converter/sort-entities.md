---
title: Отсортировать элементы по типу Converter::sortEntities
description: Метод Converter::sortEntities сортирует пары «тип элемента — идентификатор» по типу — сначала все пользователи, затем пользователи почты, группы, отделы и элементы CRM.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::sortEntities` сортирует элементы диалога выбора [ui.entity-selector](../../../../../ui/entity-selector/index.md) по типу. Например, модуль Социальная сеть сортирует так получателей сообщения Живой ленты после вызова метода [convertFromFinderCodes](convert-from-finder-codes.md), чтобы показать их в диалоге по группам.

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\Converter`:

```php
public static function sortEntities(array $entities = [])
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| entities | `array` | Задает список элементов. Элемент — массив из типа и идентификатора с ключами `0` и `1`, например `['user', '1']`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает отсортированный массив элементов с ключами — номерами от нуля. Метод не меняет переданный массив.

Публичное статическое свойство `Converter::$sampleSortPriority` задает порядок типов:

1. `meta-user`
2. `user`
3. `mail-contact`
4. `project`
5. `department`
6. `crm-company`
7. `crm-contact`
8. `crm-lead`
9. `crm-deal`
10. `crm-quote`
11. `crm-order`
12. `crm-product`

Элементы одного типа остаются в исходном порядке. Метод не сортирует их по идентификатору.

## Особенности

Метод ставит в начало, вместе с `meta-user`, элементы типов, которых нет в списке, например `structure-node` или типа вашего модуля. Для такого типа функция `array_search` возвращает `false`, а при сравнении `false` равно позиции `0` типа `meta-user`. Если такие элементы должны идти в конце, отсортируйте их отдельно.

## Примеры

**Пример.** Код сортирует элементы разных типов:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = Converter::sortEntities([
    ['crm-deal', '10'],
    ['department', '5:F'],
    ['user', '7'],
    ['structure-node', '4'],
    ['project', '3'],
    ['user', '2'],
    ['meta-user', 'all-users'],
]);

echo json_encode($items);
```

Код выведет:

```text
[["structure-node","4"],["meta-user","all-users"],["user","7"],["user","2"],["project","3"],["department","5:F"],["crm-deal","10"]]
```

Тип `structure-node` попал в начало, потому что его нет в списке порядка. Пользователи `7` и `2` остались в исходном порядке.

## Смотрите также

- [Converter::convertFromFinderCodes](convert-from-finder-codes.md)
- [Converter](index.md)
