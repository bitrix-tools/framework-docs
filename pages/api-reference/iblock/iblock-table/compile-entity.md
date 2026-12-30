---
title: Создать ORM-класс элементов инфоблока IblockTable::compileEntity
description: 'Метод IblockTable::compileEntity возвращает описание ORM-класса элементов Element{ApiCode}Table по символьному коду API или объекту инфоблока, и false, если кода нет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `IblockTable::compileEntity` создает описание ORM-класса элементов `\Bitrix\Iblock\Elements\Element{ApiCode}Table` для инфоблока с символьным кодом API. Если класс уже создан в этом запросе, метод возвращает готовое описание.

Сигнатура метода в классе `Bitrix\Iblock\IblockTable`:

```php
public static function compileEntity($iblockApiCode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblockApiCode\* | `string`, [Iblock](../iblock/index.md) | Задает символьный код API инфоблока или объект ORM инфоблока. Строка сравнивается с полем `API_CODE`. Числовой `ID` не подходит. Если передан объект `Iblock`, метод получает его `API_CODE` методом `fillApiCode()` |

## Возвращаемое значение

Метод возвращает объект `Bitrix\Iblock\ORM\ElementEntity` или `false`.

Метод возвращает `false`, если инфоблок с переданным `API_CODE` не найден или символьный код API у инфоблока пуст.

Полезные методы описания:

| Метод | Что возвращает |
| --- | --- |
| `getDataClass()` | Имя скомпилированного класса таблицы, например `\Bitrix\Iblock\Elements\ElementClothesTable`. Метод унаследован от `Bitrix\Main\ORM\Entity` |
| `getIblock()` | Объект ORM инфоблока `\Bitrix\Iblock\Iblock`, для которого построен класс |
| `getSingleValueTableName()` | Имя таблицы одиночных значений свойств: общая таблица для версии 1 или отдельная таблица инфоблока для версии 2 |
| `getMultiValueTableName()` | Имя таблицы множественных значений свойств: общая таблица для версии 1 или отдельная таблица инфоблока для версии 2 |

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | В `API_CODE` есть символ, недопустимый для имени класса, например дефис. `CIBlock::Add` и `CIBlock::Update` такой код не принимают, но его можно записать через `IblockTable::update` |

## Особенности

-  Если свойство инфоблока добавлено после первого вызова `compileEntity`, в этом запросе оно в сгенерированный класс не попадет: повторный вызов возвращает уже созданное описание.

-  Первая буква кода API в имени класса становится прописной: код `news` дает класс `ElementNewsTable`.

-  В сгенерированный класс попадают только свойства инфоблока с заполненным символьным кодом. Свойство с пустым кодом метод пропускает. Код свойства становится именем поля в ORM-запросе.

-  Если код свойства совпадает с именем поля элемента, например `NAME`, в классе остается поле элемента. Обратиться к такому свойству через ORM-класс по его коду нельзя. При создании класса PHP выдает предупреждение `E_USER_WARNING`.

-  Для множественного свойства метод добавляет в класс связь `PropertyOneToMany`, для одиночного — `PropertyReference`. Имя связи совпадает с кодом свойства.

-  Метод также добавляет в класс связь `SECTIONS` с разделами инфоблока через `SectionElementTable`.

## Примеры

Примеры показывают получение описания по символьному коду API и по объекту инфоблока.

### Получить класс элементов

Получите описание ORM-класса элементов инфоблока с кодом API `newsapicode` и выведите названия трех его элементов.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$entity = IblockTable::compileEntity('newsapicode');

if ($entity === false)
{
    echo 'Инфоблок не найден', PHP_EOL;
    return;
}

$dataClass = $entity->getDataClass();
echo 'Класс элементов: ', $dataClass, PHP_EOL;

$elements = $dataClass::query()
    ->setSelect(['ID', 'NAME'])
    ->setOrder(['ID' => 'ASC'])
    ->setLimit(3);

foreach ($elements->fetchAll() as $element)
{
    echo $element['ID'], ' — ', $element['NAME'], PHP_EOL;
}
```

Например:

```text
Класс элементов: \Bitrix\Iblock\Elements\ElementNewsapicodeTable
1 — Форум производителей одежды в России
2 — Международная выставка одежды Salon De Fashion
3 — Новое веяние в одежде - получено прочное водостойкое соединение
```

### Передать объект инфоблока

Получите объект инфоблока методом `fetchObject()` и передайте его в метод вместо кода API.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_clothes_object';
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
        'CODE' => 'demo_clothes_object',
        'API_CODE' => 'DemoClothesObject',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $iblockObject = IblockTable::getById($iblockId)->fetchObject();
    $entity = IblockTable::compileEntity($iblockObject);

    echo 'Класс элементов: ', $entity->getDataClass(), PHP_EOL;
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
Класс элементов: \Bitrix\Iblock\Elements\ElementDemoClothesObjectTable
```

## Смотрите также

- [Создать ORM-классы всех инфоблоков](compile-all-entities.md)
- [Найти инфоблок по символьному коду](resolve-id-by-code.md)
- [Получить ORM-класс элементов](../../../modules/iblocks/property-values.md#get-orm-class)
