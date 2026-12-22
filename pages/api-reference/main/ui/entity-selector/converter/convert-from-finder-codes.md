---
title: Перевести коды получателей в элементы Converter::convertFromFinderCodes
description: Метод Converter::convertFromFinderCodes переводит коды получателей вида U1, SG3 или DR5 в пары «тип элемента — идентификатор» для диалога ui.entity-selector. Коды, которые не подходят ни под одно правило, метод не включает в результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::convertFromFinderCodes` переводит коды получателей в пары «тип элемента — идентификатор». Диалог выбора [ui.entity-selector](../../../../../ui/entity-selector/index.md) принимает такие пары, например в списке заранее выбранных элементов. Метод [convertToFinderCodes](convert-to-finder-codes.md) выполняет обратный перевод.

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\Converter`:

```php
public static function convertFromFinderCodes(array $codesList = [])
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| codesList | `array` | Задает список кодов получателей, например `['U1', 'SG3', 'DR5']`. Ключи массива метод не учитывает. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив пар с ключами — номерами от нуля. Пара — массив из типа элемента и идентификатора-строки, например `['user', '1']`. Порядок пар совпадает с порядком кодов. Как коды соответствуют элементам — в разделе [Соответствие кодов и элементов](index.md#codes).

Метод не включает в результат коды, которые не подходят ни под одно правило, например `G2`, `AU` или `SG3_K`.

## Особенности

- Метод сравнивает коды с правилами без учета регистра. Исключение — код `UA`. Код `u1` дает пару `['user', '1']`, а код `ua` не попадает в результат.
- Для отделов и узлов структуры регистр меняет результат. Метод добавляет окончание `:F`, только если префикс в коде точно совпал с `D` или `SNT`. Код `d5` дает пару `['department', '5']` так же, как код `DR5`, а не `['department', '5:F']`. Передавайте коды в верхнем регистре.
- Метод не обрезает пробелы. Код `' U1'` не подходит ни под одно правило.
- Метод не убирает повторы. Если код встречается дважды, в результате две одинаковые пары.
- Для элементов CRM метод берет как идентификатор все символы после префикса. Код `CRMDEALabc` дает пару `['crm-deal', 'abc']`.

## Примеры

**Пример.** Код переводит коды получателей и выводит пары:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = Converter::convertFromFinderCodes([
    'U1', 'u1', 'UA', 'ua', 'SG3', 'DR5', 'D5', 'd5', 'MC7', 'CRMDEAL10', 'SNT4', 'G2',
]);

echo json_encode($items);
```

Код выведет:

```text
[["user","1"],["user","1"],["meta-user","all-users"],["project","3"],["department","5"],["department","5:F"],["department","5"],["mail-contact","7"],["crm-deal","10"],["structure-node","4:F"]]
```

Метод не перевел коды `ua` и `G2`. Код `d5` в нижнем регистре дал отдел с подотделами так же, как код `DR5`.

## Смотрите также

- [Converter::convertToFinderCodes](convert-to-finder-codes.md)
- [Converter::sortEntities](sort-entities.md)
- [FinderDestTable::convertRights](../../../finder-dest-table/convert-rights.md)
