---
title: Обновить поисковый индекс CIBlockElement::UpdateSearch
description: 'Метод CIBlockElement::UpdateSearch перестраивает запись элемента в поисковом индексе или удаляет ее, если элемент не опубликован. Флаг перезаписи передают вторым аргументом.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::UpdateSearch` обновляет запись элемента в поисковом индексе модуля `search`.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function UpdateSearch($ID, $bOverWrite=false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента |
| bOverWrite | `bool` | Задает перезапись записи индекса. По умолчанию — `false` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Без модуля `search` метод ничего не делает и сразу завершается.

-  Индекс получает только опубликованный активный элемент активного инфоблока, у которого включен `INDEX_ELEMENT`. В остальных случаях метод удаляет запись элемента из индекса.

-  Флаг перезаписи передается в метод индексации модуля `search`. Без него запись не переписывается, если дата изменения элемента совпадает с датой в индексе.

-  После записи значений свойств методами [SetPropertyValuesEx](set-property-values-ex.md) и [SetPropertyValues](set-property-values.md) вызывайте метод с флагом перезаписи: `UpdateSearch($id, true)`. Эти методы дату изменения элемента не меняют, а без флага запись с той же датой индекс пропускает, и индекс остается прежним.

## Примеры

Пример создает временный инфоблок с включенной индексацией, добавляет элемент без обновления поиска и строит индекс с перезаписью. Запись индекса пример читает методом `CSearch::GetIndex()`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');
Loader::includeModule('search');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_search',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
        'INDEX_ELEMENT' => 'Y',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
        'ACTIVE' => 'Y',
    ], false, false);

    $before = CSearch::GetIndex('iblock', $elementId);
    echo 'До переиндексации: ', var_export(is_array($before), true), PHP_EOL;

    CIBlockElement::UpdateSearch($elementId, true);

    $after = CSearch::GetIndex('iblock', $elementId);
    echo 'После переиндексации: ', var_export(is_array($after), true), PHP_EOL;
    echo 'TITLE: ', $after['TITLE'], PHP_EOL;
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
До переиндексации: false
После переиндексации: true
TITLE: Зимняя коллекция
```

## Смотрите также

- [Изменить переданные свойства](set-property-values-ex.md)
- [Заменить все значения свойств](set-property-values.md)
- [Обновить кеш и индексы](../../../modules/iblocks/property-values.md#refresh-cache-and-indexes)
