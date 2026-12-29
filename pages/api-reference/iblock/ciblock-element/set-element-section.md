---
title: Заменить разделы элемента CIBlockElement::SetElementSection
description: 'Метод CIBlockElement::SetElementSection заменяет набор разделов элемента. Пустой массив отвязывает от всех разделов, кеш и поиск метод не обновляет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::SetElementSection` заменяет набор разделов, к которым привязан элемент.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function SetElementSection($ID, $arSections, $bNew = false, $bRightsIBlock = 0, $sectionId = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента |
| arSections\* | `array`, `false` | Задает новый набор разделов. `false` или пустой массив отвязывает от всех разделов |
| bNew | `bool` | Значение `true` добавляет привязки, не читая и не удаляя старые. Передают для только что созданного элемента без привязок |
| bRightsIBlock | `int` | Задает `ID` инфоблока для пересчета расширенных прав |
| sectionId | `int`, `null` | Задает основной раздел. Если не передан, основной раздел выбирается по правилу из раздела «Особенности» |

## Возвращаемое значение

Метод возвращает `true`, если набор разделов пришлось менять, и `false`, если набор уже совпадал. Значение `false` не означает ошибку.

Раздел чужого инфоблока не привязывается, но метод все равно возвращает `true`, и при каждом повторном вызове тоже: он проверяет список на вставку, а не результат запроса.

## Особенности

-  Метод заменяет весь набор привязок. Разделы, которых нет в параметре, от элемента отвязываются.

-  Разделы чужого инфоблока метод молча пропускает. Ошибку он не сообщает.

-  Основной раздел задает параметр `sectionId`. Если он не передан и в инфоблоке не включено сохранение основного раздела, основным становится раздел с меньшим `ID`.

-  Если `sectionId` не входит в новый набор разделов, привязки к этому моменту уже заменены. Прежним остается только основной раздел, и он может указывать на раздел, от которого элемент отвязан.

-  Кеш, фасетный индекс и поисковый индекс метод не обновляет. Как обновить их, описано в разделе [Обновить кеш и индексы](../../../modules/iblocks/property-values.md#refresh-cache-and-indexes).

## Примеры

Пример создает временный инфоблок с двумя разделами и элементом, привязывает элемент к обоим разделам и повторяет вызов с тем же набором.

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
        'CODE' => 'demo_sections',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $section = new CIBlockSection();
    $firstSectionId = $section->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Обувь',
        'CODE' => 'shoes',
    ]);
    $secondSectionId = $section->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Аксессуары',
        'CODE' => 'accessories',
    ]);

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимние сапоги',
    ]);

    $changed = CIBlockElement::SetElementSection($elementId, [$firstSectionId, $secondSectionId]);
    echo 'Разделы изменены: ', var_export($changed, true), PHP_EOL;

    $result = CIBlockElement::GetElementGroups($elementId, true, ['ID', 'NAME']);
    echo 'Разделов у элемента: ', $result->SelectedRowsCount(), PHP_EOL;

    $same = CIBlockElement::SetElementSection($elementId, [$firstSectionId, $secondSectionId]);
    echo 'Повторная установка: ', var_export($same, true), PHP_EOL;

    $row = CIBlockElement::GetList([], ['ID' => $elementId], false, false, ['ID', 'IBLOCK_SECTION_ID'])->Fetch();
    echo 'Основной раздел задан: ', var_export($row['IBLOCK_SECTION_ID'] !== null, true), PHP_EOL;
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
Разделы изменены: true
Разделов у элемента: 2
Повторная установка: false
Основной раздел задан: true
```

## Смотрите также

- [Получить разделы элемента](get-element-groups.md)
- [Привязать элемент к нескольким разделам](../../../modules/iblocks/elements.md#bind-to-sections)
