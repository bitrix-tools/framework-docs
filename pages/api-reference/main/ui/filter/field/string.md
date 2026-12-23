---
title: Подготовить строковое поле Field::string
description: Метод Field::string возвращает готовое описание однострочного текстового поля для фильтра main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::string` возвращает описание однострочного текстового поля фильтра. Компонент `main.ui.filter` вызывает метод для полей с типом `string` и для полей, у которых тип не задан или неизвестен.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function string($name, $defaultValue = "", $label = "", $placeholder = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| defaultValue | `string` | Задает начальное значение поля. По умолчанию — пустая строка |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку в пустом поле. По умолчанию — пустая строка |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>` |
| `TYPE` | `string` | Всегда `STRING` |
| `NAME` | `string` | Код поля из параметра `name` |
| `VALUE` | `string` | Начальное значение из параметра `defaultValue` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |

## Особенности

Метод не проверяет и не экранирует значения. Компонент выводит начальное значение, только если это строка или число.

## Примеры

**Пример.** Код готовит поле «Название» с начальным значением `kg` и выводит описание:

```php
<?php
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = Field::string('NAME', 'kg', 'Название', 'Введите название');

echo json_encode($field, JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT);
```

Код выведет:

```text
{
    "ID": "field_NAME",
    "TYPE": "STRING",
    "NAME": "NAME",
    "VALUE": "kg",
    "LABEL": "Название",
    "PLACEHOLDER": "Введите название"
}
```

## Смотрите также

- [Field::textarea](textarea.md)
- [Какой метод вызывает компонент](index.md#types)
