---
title: Получить имена полей с подписями UserFieldTable::getLabelFields
description: Метод UserFieldTable::getLabelFields возвращает имена языковых полей — код языка, подписи формы, списка и фильтра, текст ошибки и подсказку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::getLabelFields` возвращает имена полей, в которых хранятся код языка и подписи пользовательского поля. Используйте список, чтобы обойти подписи в результате [getFieldData](get-field-data.md) или отделить их от остального описания.

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function getLabelFields(): array
```

## Возвращаемое значение

Метод возвращает массив строк. Список постоянный и не зависит от поля.

| Значение | Описание |
| --- | --- |
| `LANGUAGE_ID` | Код языка подписей |
| `EDIT_FORM_LABEL` | Подпись в форме редактирования |
| `LIST_COLUMN_LABEL` | Заголовок колонки в списке |
| `LIST_FILTER_LABEL` | Подпись в фильтре списка |
| `ERROR_MESSAGE` | Текст ошибки при заполнении поля |
| `HELP_MESSAGE` | Подсказка к полю |

Первый элемент списка — код языка `LANGUAGE_ID`, а не подпись. Исключите его, если нужны только подписи.

## Примеры

**Пример.** Код выводит имена полей с текстами подписей без кода языка:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$labels = array_diff(UserFieldTable::getLabelFields(), ['LANGUAGE_ID']);

echo implode(', ', $labels);
```

Код выведет `EDIT_FORM_LABEL, LIST_COLUMN_LABEL, LIST_FILTER_LABEL, ERROR_MESSAGE, HELP_MESSAGE`.

## Смотрите также

- [UserFieldTable::getLabelsSelect](get-labels-select.md)
- [UserFieldTable::getFieldData](get-field-data.md)
