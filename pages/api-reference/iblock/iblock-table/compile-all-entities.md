---
title: Создать ORM-классы элементов всех инфоблоков IblockTable::compileAllEntities
description: 'Метод IblockTable::compileAllEntities проходит по всем инфоблокам и создает описания ORM-классов их элементов. Подписка на событие главного модуля onVirtualClassBuildList.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `IblockTable::compileAllEntities` создает описания ORM-классов элементов `\Bitrix\Iblock\Elements\Element{ApiCode}Table` для всех инфоблоков с символьным кодом API. Для каждого инфоблока метод вызывает [compileEntity](compile-entity.md).

Сигнатура метода в классе `Bitrix\Iblock\IblockTable`:

```php
public static function compileAllEntities()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Имя класса недопустимо: в `API_CODE` инфоблока есть символ, недопустимый для имени класса, например дефис. Классы оставшихся инфоблоков в этом случае не создаются |

## Особенности

-  Метод читает поле `API_CODE` всех инфоблоков и передает каждый объект инфоблока в `compileEntity`. Инфоблоки с пустым `API_CODE` метод пропускает.

-  Модуль `iblock` подписывает метод на событие `onVirtualClassBuildList` главного модуля. Событие отправляет команда `orm:annotate` при сборке аннотаций для виртуальных классов. Поэтому в коде проекта обычно достаточно вызвать `compileEntity` для нужного инфоблока, а `compileAllEntities` нужен только для сборки аннотаций всех классов.

## Примеры

Создайте временный инфоблок с кодом API `DemoAllClothes`, вызовите метод и проверьте, что класс элементов появился в этом запросе.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_all_clothes';
$typeCreated = false;
$iblockId = null;

try
{
    if (!TypeTable::getById($typeId)->fetch())
    {
        $type->Add(['ID' => $typeId, 'SECTIONS' => 'Y', 'LANG' => ['ru' => ['NAME' => 'Одежда']]]);
        $typeCreated = true;
    }

    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => $typeId,
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_all_clothes',
        'API_CODE' => 'DemoAllClothes',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    IblockTable::compileAllEntities();

    $dataClass = '\Bitrix\Iblock\Elements\ElementDemoAllClothesTable';
    echo 'Класс элементов создан: ', class_exists($dataClass, false) ? 'да' : 'нет', PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }

    if ($typeCreated)
    {
        $type->Delete($typeId);
    }
}
```

Код выведет:

```text
Класс элементов создан: да
```

## Смотрите также

- [Создать ORM-класс элементов инфоблока](compile-entity.md)
- [Получить ORM-класс элементов](../../../modules/iblocks/property-values.md#get-orm-class)
- [Схема работы инфоблоков и основные объекты](../../../modules/iblocks/architecture.md)
