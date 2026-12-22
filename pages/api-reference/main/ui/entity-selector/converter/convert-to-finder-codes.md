---
title: Перевести элементы в коды получателей Converter::convertToFinderCodes
description: Метод Converter::convertToFinderCodes переводит пары «тип элемента — идентификатор» из диалога ui.entity-selector в коды получателей вида U1, SG3 или DR5. Элементы других типов метод не включает в результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::convertToFinderCodes` переводит элементы, которые пользователь выбрал в диалоге [ui.entity-selector](../../../../../ui/entity-selector/index.md), в коды получателей. Коды нужны, например, чтобы сохранить получателей в правах доступа или передать их в метод `merge` класса [FinderDestTable](../../../finder-dest-table/index.md). Метод [convertFromFinderCodes](convert-from-finder-codes.md) выполняет обратный перевод.

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\Converter`:

```php
public static function convertToFinderCodes(array $entitiesList = [])
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| entitiesList | `array` | Задает список элементов. Элемент — массив из типа и идентификатора с ключами `0` и `1`, например `['user', 1]` или `['department', '5:F']`. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив кодов получателей с ключами — номерами от нуля, например `['U1', 'D5']`. Порядок кодов совпадает с порядком элементов. Как элементы соответствуют кодам — в разделе [Соответствие кодов и элементов](index.md#codes).

Метод не включает в результат:

- элементы типов, которых нет в правилах метода [getCompatEntities](get-compat-entities.md), например `my-entity` или `meta-user` с любым идентификатором, кроме `all-users`,
- элементы, у которых идентификатор не число, например `['crm-deal', 'abc']`,
- элементы без идентификатора.

## Особенности

- Метод сравнивает тип элемента с учетом регистра. Элемент `['User', 2]` не попадает в результат.
- Идентификатор может быть числом или строкой. Элементы `['user', 1]` и `['user', '1']` дают код `U1`.
- У отделов и узлов структуры префикс зависит от окончания идентификатора. Окончание `:F` дает префикс `D` или `SNT`, любое другое — `DR` или `SNTR`. В код попадают только цифры из начала идентификатора.
- Метод не убирает повторы.

## Примеры

**Пример.** Код переводит элементы диалога выбора в коды получателей:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$codes = Converter::convertToFinderCodes([
    ['meta-user', 'all-users'],
    ['user', 1],
    ['User', 2],
    ['project', '3'],
    ['department', '5:F'],
    ['department', 5],
    ['structure-node', '4:F'],
    ['crm-deal', 'abc'],
    ['my-entity', 7],
]);

echo implode(', ', $codes);
```

Код выведет `UA, U1, SG3, D5, DR5, SNT4`.

Метод не перевел элемент `['User', 2]` из-за регистра и элемент `['crm-deal', 'abc']` — из-за идентификатора. Типа `my-entity` нет в правилах.

## Смотрите также

- [Converter::convertFromFinderCodes](convert-from-finder-codes.md)
- [Converter::getCompatEntities](get-compat-entities.md)
- [FinderDestTable](../../../finder-dest-table/index.md)
