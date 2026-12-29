---
title: Заменить все значения свойств CIBlockElement::SetPropertyValues
description: 'Метод CIBlockElement::SetPropertyValues заменяет значения свойств элемента. Без кода свойства удаляет непереданные нефайловые свойства, с кодом меняет одно свойство.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде значения свойств пишут через `set()` и `save()` объекта элемента, если проект не обрабатывает события этих методов. Для этого задайте инфоблоку символьный код API, а свойству — символьный код.

Классический метод нужен, если проект подписан на события `OnIBlockElementSetPropertyValues` и `OnAfterIBlockElementSetPropertyValues`.

Способы записи свойств сравнены в разделе [Заменить методы классического API](../../../modules/iblocks/property-values.md#classic-api-replacements).

{% endnote %}

Метод `CIBlockElement::SetPropertyValues` записывает значения свойств элемента. Без кода свойства он заменяет набор значений всех активных нефайловых свойств.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function SetPropertyValues($ELEMENT_ID, $IBLOCK_ID, $PROPERTY_VALUES, $PROPERTY_CODE = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ELEMENT_ID\* | `int` | Задает `ID` элемента |
| IBLOCK_ID\* | `int` | Задает `ID` инфоблока |
| PROPERTY_VALUES\* | `array` | Задает значения свойств. Ключ — код или `ID` свойства. С параметром `PROPERTY_CODE` передают само значение |
| PROPERTY_CODE | `string`, `false` | Задает код одного свойства. `false` означает замену набора всех активных нефайловых свойств |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Без параметра `PROPERTY_CODE` метод удаляет значения всех активных нефайловых свойств, которых нет в параметре `PROPERTY_VALUES`. С этим параметром метод меняет только одно свойство, в том числе неактивное.

-  С параметром `PROPERTY_CODE` в `PROPERTY_VALUES` передают само значение, а не массив «код — значение». Например, `CIBlockElement::SetPropertyValues($id, $iblockId, 'текст', 'TEXT')`.

-  Свойство можно задать и по `ID`, не только по коду.

-  Файловые свойства, которых нет в значениях, метод не трогает. Удаляют файл значением `['del' => 'Y']`.

-  Неизвестный вариант списка метод молча отбрасывает, но старое значение к этому моменту уже удалено. Свойство-список становится пустым.

-  Об ошибках метод не сообщает и обязательность свойств не проверяет.

-  Дату изменения элемента, кеш, фасетный индекс и поиск метод не обновляет.

-  Если `IBLOCK_ID` равен `0`, метод инфоблок сам не определяет, в отличие от [SetPropertyValuesEx](set-property-values-ex.md). Передавайте `ID` инфоблока.

## Примеры

Пример записывает два свойства, затем передает только одно из них и показывает, что второе свойство очистилось.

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
        'CODE' => 'demo_set_props',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    foreach (['ARTNUMBER' => 'Артикул', 'MATERIAL' => 'Материал'] as $code => $name)
    {
        $property = new CIBlockProperty();
        $property->Add([
            'IBLOCK_ID' => $iblockId,
            'CODE' => $code,
            'NAME' => $name,
            'PROPERTY_TYPE' => 'S',
        ]);
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
    ]);

    CIBlockElement::SetPropertyValues($elementId, $iblockId, [
        'ARTNUMBER' => 'А-100',
        'MATERIAL' => 'хлопок',
    ]);

    CIBlockElement::SetPropertyValues($elementId, $iblockId, [
        'ARTNUMBER' => 'А-100',
    ]);

    $result = CIBlockElement::GetProperty($iblockId, $elementId, ['sort' => 'asc'], ['EMPTY' => 'N']);

    while ($row = $result->Fetch())
    {
        echo $row['CODE'], ': ', var_export($row['VALUE'], true), PHP_EOL;
    }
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
ARTNUMBER: 'А-100'
```

## Смотрите также

- [Изменить переданные свойства](set-property-values-ex.md)
- [Записать значение свойства по коду](set-property-value-code.md)
