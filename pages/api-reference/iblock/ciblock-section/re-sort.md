---
title: Пересчитать дерево разделов CIBlockSection::ReSort
description: 'Метод CIBlockSection::ReSort пересчитывает границы дерева, уровни и признак активности разделов по SORT и NAME. Вызывают с идентификатором инфоблока, права не проверяет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::ReSort` пересчитывает дерево разделов инфоблока. Заново считает `LEFT_MARGIN`, `RIGHT_MARGIN`, `DEPTH_LEVEL` и `GLOBAL_ACTIVE`. Замены в D7 нет.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function ReSort(
    $IBLOCK_ID,
    $ID = 0,
    $cnt = 0,
    $depth = 0,
    $ACTIVE = "Y"
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| IBLOCK_ID\* | `int` | Задает идентификатор инфоблока, дерево которого пересчитывается |
| ID | `int` | Служебный параметр для рекурсии. Задает раздел, с которого начинается пересчет. Вызывающий код оставляет `0` |
| cnt | `int` | Служебный параметр для рекурсии. Задает текущий счетчик границ. Вызывающий код оставляет `0` |
| depth | `int` | Служебный параметр для рекурсии. Задает текущий уровень вложенности. Вызывающий код оставляет `0` |
| ACTIVE | `string` | Служебный параметр для рекурсии. Задает активность родительского пути. Вызывающий код оставляет `Y` |

## Возвращаемое значение

При вызове с `ID` равным `0` метод возвращает `true`. Остальные значения возвращаются при рекурсивных вызовах.

## Особенности

- Вызывайте метод только с идентификатором инфоблока. Остальные параметры нужны внутренней рекурсии, при своих значениях дерево пересчитается частично.

- Порядок обхода задают поля `SORT` и `NAME`. Разделы с одинаковым индексом сортировки упорядочиваются по названию.

- Признак `GLOBAL_ACTIVE` метод считает по цепочке родителей. Раздел получает `Y`, только если активны все его родители и он сам.

- Права пользователя метод не проверяет. В конце он пересчитывает права инфоблока через `CIBlockRights::Recalculate`, чтобы права разделов соответствовали новому дереву.

- Метод нужен после серии вызовов [Add](add.md) или [Update](update.md) с `bResort` равным `false`, а также после прямой записи в базу.

## Примеры

Пример создает временный инфоблок с двумя разделами без пересчета дерева, затем пересчитывает дерево и выводит уровень и левую границу каждого раздела.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_resort',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
]);

if ($iblockId <= 0)
{
    throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
}

try
{
    $section = new CIBlockSection();
    $section->Add(['NAME' => 'Одежда', 'IBLOCK_ID' => $iblockId, 'SORT' => 100], false);
    $section->Add(['NAME' => 'Обувь', 'IBLOCK_ID' => $iblockId, 'SORT' => 200], false);

    CIBlockSection::ReSort($iblockId);

    $rows = CIBlockSection::GetTreeList(
        ['IBLOCK_ID' => $iblockId, 'CHECK_PERMISSIONS' => 'N'],
        ['NAME', 'DEPTH_LEVEL', 'LEFT_MARGIN']
    );
    while ($row = $rows->Fetch())
    {
        echo $row['NAME'], ' — уровень ', $row['DEPTH_LEVEL'], ', левая граница ', $row['LEFT_MARGIN'], PHP_EOL;
    }
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
Одежда — уровень 1, левая граница 1
Обувь — уровень 1, левая граница 3
```

## Смотрите также

- [Добавить раздел](add.md)
- [Получить дерево разделов](get-tree-list.md)
