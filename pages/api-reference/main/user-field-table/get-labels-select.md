---
title: Получить список подписей для выборки UserFieldTable::getLabelsSelect
description: Метод UserFieldTable::getLabelsSelect возвращает массив для параметра select, который выбирает код языка и подписи пользовательского поля через связь.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldTable::getLabelsSelect` возвращает массив для параметра `select`. С ним выборка [getList](../orm/data/data-manager/get-list.md) вернет код языка и подписи пользовательского поля. Связь с подписями добавьте в параметр `runtime` методом [getLabelsReference](get-labels-reference.md).

Сигнатура метода в классе `Bitrix\Main\UserFieldTable`:

```php
public static function getLabelsSelect(?string $referenceName = null): array
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| referenceName | `string`, `null` | Задает имя связи с подписями, такое же, как в `getLabelsReference`. По умолчанию — `null`. Для `null` и пустой строки метод берет имя `LABELS` |

## Возвращаемое значение

Метод возвращает ассоциативный массив. Ключ — имя поля из [getLabelFields](get-label-fields.md), под которым выборка вернет подпись. Значение — путь к подписи через связь, например `LABELS.EDIT_FORM_LABEL`.

## Особенности

Метод не добавляет в `select` поля самого класса `UserFieldTable`. Объедините массив с нужными полями функцией `array_merge`.

## Примеры

**Пример.** Код выводит список подписей для связи с именем `TEXTS`:

```php
<?php
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserFieldTable::getLabelsSelect('TEXTS') as $alias => $path)
{
    echo $alias . ' => ' . $path . "\n";
}
```

Код выведет:

```text
LANGUAGE_ID => TEXTS.LANGUAGE_ID
EDIT_FORM_LABEL => TEXTS.EDIT_FORM_LABEL
LIST_COLUMN_LABEL => TEXTS.LIST_COLUMN_LABEL
LIST_FILTER_LABEL => TEXTS.LIST_FILTER_LABEL
ERROR_MESSAGE => TEXTS.ERROR_MESSAGE
HELP_MESSAGE => TEXTS.HELP_MESSAGE
```

Пример выборки с подписями — на странице [getLabelsReference](get-labels-reference.md).

## Смотрите также

- [UserFieldTable::getLabelsReference](get-labels-reference.md)
- [UserFieldTable::getLabelFields](get-label-fields.md)
