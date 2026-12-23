---
title: Подготовить многострочное поле Field::textarea
description: Метод Field::textarea возвращает готовое описание многострочного текстового поля для фильтра main.ui.filter.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::textarea` возвращает описание многострочного текстового поля фильтра. Компонент `main.ui.filter` вызывает метод для полей с типом `textarea`. Высота поля меняется вместе с текстом.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function textarea($name, $defaultValue = "", $label = "", $placeholder = "")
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
| `TYPE` | `string` | Всегда `TEXTAREA` |
| `NAME` | `string` | Код поля из параметра `name` |
| `VALUE` | `string` | Начальное значение из параметра `defaultValue` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |

## Особенности

Фильтр возвращает введенный текст одной строкой вместе с переносами. Если пользователь вводит несколько значений по одному в строке, разделите текст в своем коде до того, как строить условия выборки.

## Примеры

**Пример.** Код готовит поле «Коды» с двумя строками и делит начальное значение на отдельные коды:

```php
<?php
use Bitrix\Main\UI\Filter\Field;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = Field::textarea('CODES', "kg\nm", 'Коды', 'По одному коду в строке');

echo $field['TYPE'] . PHP_EOL;
echo json_encode(preg_split('/\R/', $field['VALUE']));
```

Код выведет:

```text
TEXTAREA
["kg","m"]
```

## Смотрите также

- [Field::string](string.md)
- [Options::getFilter](../options/get-filter.md)
