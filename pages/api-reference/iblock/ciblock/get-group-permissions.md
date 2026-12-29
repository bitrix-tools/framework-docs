---
title: Получить права всех групп на инфоблок CIBlock::GetGroupPermissions
description: 'Метод CIBlock::GetGroupPermissions возвращает права всех групп на инфоблок в простом режиме массивом «группа — буква права».'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::GetGroupPermissions` возвращает права всех групп на инфоблок в простом режиме. Права расширенного режима метод не учитывает.

Сигнатура метода в классе `CIBlock`:

```php
public static function GetGroupPermissions($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод возвращает массив вида `[идентификатор группы => буква права]`. Если идентификатор не больше нуля или прав нет, массив пустой.

## Особенности

-  Метод читает только простой режим прав. Записи расширенного режима в результат не попадают.

-  Права администратора метод не добавляет. Право `X` появляется в массиве, только если оно записано группе в простом режиме.

## Примеры

Пример создает инфоблок с кодом `demo_group_rights`, записывает права и выводит их массивом. Инфоблок удаляется в блоке `finally`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblock = new CIBlock();
$iblockId = null;

try
{
    $iblockId = $iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_group_rights',
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        echo 'Ошибка: ', strip_tags($iblock->getLastError()), PHP_EOL;

        return;
    }

    CIBlock::SetPermission($iblockId, [2 => 'R']);

    $permissions = CIBlock::GetGroupPermissions($iblockId);
    echo 'Группа 2: ', $permissions[2] ?? 'нет', PHP_EOL;
    echo 'Всего групп: ', count($permissions), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Например:

```text
Группа 2: R
Всего групп: 1
```

## Смотрите также

- [Заменить права групп](set-permission.md)
- [Получить право пользователя](get-permission.md)
- [Простой и расширенный режим прав](../../../modules/iblocks/setup.md#simple-rights)
