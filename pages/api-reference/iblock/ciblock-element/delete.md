---
title: Удалить элемент CIBlockElement::Delete
description: 'Метод CIBlockElement::Delete удаляет элемент вместе со значениями свойств, файлами, привязками и правами. Права не проверяет, удаление необратимо и идет без транзакции.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::Delete` удаляет элемент инфоблока и связанные с ним данные.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function Delete($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента |

## Возвращаемое значение

Метод возвращает `true` или `false`.

| Результат | Когда возвращается |
| --- | --- |
| `true` | Элемент удален или элемента с таким `ID` не было |
| `false` | `ID` не больше нуля или удаление отменил обработчик события |

## Особенности

-  Метод удаляет значения свойств, файлы картинок и файловых свойств, привязки к разделам, права, SEO-шаблоны, запись поиска, копии документооборота и ссылки на элемент в свойствах типа «Привязка к элементам».

-  Права пользователя метод не проверяет. Удаление необратимо и выполняется без транзакции, поэтому частичная ошибка оставляет данные в промежуточном состоянии.

-  Отменить удаление может обработчик события `OnBeforeIBlockElementDelete`. После удаления вызываются `OnIBlockElementDelete` и `OnAfterIBlockElementDelete`. Метод статический, поэтому причину отказа читают через `$APPLICATION->GetException()`, а не методом `getLastError`.

## Примеры

Пример создает временный инфоблок с элементом и удаляет элемент, несуществующий идентификатор и нулевой идентификатор.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_delete',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
    ]);

    if (!$elementId)
    {
        throw new RuntimeException($element->getLastError());
    }

    echo 'Элемент удален: ', var_export(CIBlockElement::Delete($elementId), true), PHP_EOL;
    echo 'Несуществующий элемент: ', var_export(CIBlockElement::Delete(999999999), true), PHP_EOL;
    echo 'Нулевой ID: ', var_export(CIBlockElement::Delete(0), true), PHP_EOL;
    echo 'Элемент остался: ', var_export(CIBlockElement::GetByID($elementId)->Fetch() !== false, true), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
Элемент удален: true
Несуществующий элемент: true
Нулевой ID: false
Элемент остался: false
```

## Смотрите также

- [Удалить элемент](../../../modules/iblocks/elements.md#delete-element)
- [Изменить элемент](update.md)
