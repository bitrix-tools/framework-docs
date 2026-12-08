---
title: Проверить, пустое ли значение ScalarField::isValueEmpty
description: Метод ScalarField::isValueEmpty проверяет, считается ли значение пустым. С помощью этого метода DataManager::checkFields проверяет обязательные поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isValueEmpty` проверяет, считается ли значение пустым. Значение пустое, если после приведения к строке получается пустая строка. Метод сначала собирает объект `Bitrix\Main\DB\SqlExpression` в строку SQL методом [compile](../../../db/sql-expression/compile.md).

С помощью этого метода [DataManager::checkFields](../../data/data-manager/check-fields.md) проверяет [обязательные поля](configure-required.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isValueEmpty($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `mixed` | Задает проверяемое значение |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true` для `null`, `''` и `false`. Для `0`, `'0'` и строки из пробелов метод возвращает `false`.

## Особенности

Некоторые наследники проверяют пустоту по-своему:

- `BooleanField` не считает пустым `false`,
- `TextField` с сериализацией не считает пустым массив,
- `ArrayField` и `JsonField` считают пустым пустой массив, а массив с элементами — нет.

Значения других типов `ArrayField` и `JsonField` проверяют как `ScalarField`.

## Примеры

**Пример.** Код проверяет несколько значений и выводит результат по каждому:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('CODE');

foreach ([null, '', ' ', 0, '0', false] as $value)
{
    echo var_export($value, true) . ' => ' . var_export($field->isValueEmpty($value), true) . "\n";
}
```

Код выведет:

```text
NULL => true
'' => true
' ' => false
0 => false
'0' => false
false => true
```

## Смотрите также

- [ScalarField::configureRequired](configure-required.md)
- [DataManager::checkFields](../../data/data-manager/check-fields.md)
