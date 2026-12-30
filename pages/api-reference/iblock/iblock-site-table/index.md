---
title: IblockSiteTable — ORM-класс привязок инфоблоков к сайтам
description: 'Класс Bitrix\Iblock\IblockSiteTable читает через ORM привязки инфоблоков к сайтам: одна запись — один сайт одного инфоблока, первичный ключ составной.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Iblock`

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `IblockSiteTable` — ORM-класс таблицы привязок инфоблоков к сайтам. Одна запись — один сайт одного инфоблока. Инфоблок может работать на нескольких сайтах, и тогда у него несколько записей.

## Когда использовать

Используйте класс, чтобы читать привязки инфоблоков к сайтам через ORM.

- Читаете, на каких сайтах работает инфоблок, и получаете названия сайтов через связь `SITE`.
- Отбираете инфоблоки сайта с условиями по их полям через связь `IBLOCK`.
- Строите выборку по привязкам нескольких инфоблоков с условием по полю `IBLOCK_ID`.

Поле `LID` в [IblockTable](../iblock-table/index.md) хранит только один сайт инфоблока — последний из переданных в `SITE_ID`. Полный набор сайтов инфоблока хранят записи `IblockSiteTable`.

Для записи привязок передайте сайты в поле `SITE_ID` метода [CIBlock::Add()](../ciblock/add.md) или [CIBlock::Update()](../ciblock/update.md). Метод удаляет прежние привязки инфоблока и создает новые для переданных сайтов. Идентификаторы, которых нет среди сайтов системы, пропускает.

В [CIBlock::Update()](../ciblock/update.md) поле `SITE_ID` заменяет весь набор сайтов, поэтому, чтобы добавить сайт, передайте и прежние. Без `SITE_ID` привязки не меняются.

Запись через ORM меняет только записи привязок: после нее `LID` инфоблока расходится с привязками, а компоненты с тегированным кешем показывают прежние данные до его сброса. Сбросить тегированный кеш инфоблока можно методом [CIBlock::clearIblockTagCache()](../ciblock/clear-iblock-tag-cache.md).

ORM-запрос не проверяет права пользователя. Список инфоблоков с учетом прав возвращает классический метод [CIBlock::GetList()](../ciblock/get-list.md).

## Поля {#fields}

В колонке «Тип» указан класс поля ORM.

| Поле | Тип | Описание |
| --- | --- | --- |
| `IBLOCK_ID` | `IntegerField` | Идентификатор инфоблока. Часть первичного ключа |
| `SITE_ID` | `StringField` | Идентификатор сайта. Часть первичного ключа, не длиннее 2 символов |

### Связи

Связи присоединяют связанные записи в том же запросе. Чтобы получить связь, укажите ее в `select`.

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `IBLOCK` | [`IblockTable`](../iblock-table/index.md) | Инфоблок записи, связь по полю `IBLOCK_ID` |
| `SITE` | [`SiteTable`](../../main/site-table/index.md) | Сайт записи, связь по полю `SITE_ID` с полем `LID` сайта |

## Составной ключ {#primary-key}

Первичный ключ записи составной — `IBLOCK_ID` и `SITE_ID`. Метод `getById()` с одним значением выбрасывает `ArgumentException`. Передавайте массив: `getByPrimary(['IBLOCK_ID' => 1, 'SITE_ID' => 's1'])`. Такой же массив принимают `update()` и `delete()`. Все сайты инфоблока выбирайте через `getList()` с фильтром `=IBLOCK_ID`.

## Кеш запросов {#cache}

Запрос с ключом `cache` в `getList` сохраняет результат в кеше ORM-запросов класса. Этот кеш сбрасывают методы записи самого класса, `CIBlock::Add`, `CIBlock::Update`, `CIBlock::Delete`, `CIBlock::SetFields` и методы записи `IblockTable`; вызывать `cleanCache()` вручную после них не нужно.

## Наследование

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md). Методы выборки, записи и сброса кеша работают как в классе [DataManager](../../main/orm/data/data-manager/index.md).

## Примеры

Первый и второй примеры читают данные, третий создает временный инфоблок и удаляет его в блоке `finally`.

### Прочитать сайты инфоблока

Код выбирает привязки инфоблока `1` и получает название сайта через связь `SITE`.

```php
<?php
use Bitrix\Iblock\IblockSiteTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$sites = IblockSiteTable::getList([
    'select' => ['SITE_ID', 'SITE_NAME' => 'SITE.NAME'],
    'filter' => ['=IBLOCK_ID' => 1],
    'order' => ['SITE_ID' => 'ASC'],
])->fetchAll();

foreach ($sites as $site)
{
    echo $site['SITE_ID'], ': ', $site['SITE_NAME'], PHP_EOL;
}
```

Например:

```text
s1: Интернет-магазин (Сайт по умолчанию)
```

### Прочитать активные инфоблоки сайта

Код выбирает первые три активных инфоблока сайта `s1` и получает их названия через связь `IBLOCK`.

```php
<?php
use Bitrix\Iblock\IblockSiteTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblocks = IblockSiteTable::getList([
    'select' => ['IBLOCK_ID', 'IBLOCK_NAME' => 'IBLOCK.NAME'],
    'filter' => ['=SITE_ID' => 's1', '=IBLOCK.ACTIVE' => 'Y'],
    'order' => ['IBLOCK_ID' => 'ASC'],
    'limit' => 3,
])->fetchAll();

foreach ($iblocks as $iblock)
{
    echo $iblock['IBLOCK_ID'], ': ', $iblock['IBLOCK_NAME'], PHP_EOL;
}
```

Например:

```text
1: Новости
2: Одежда
3: Одежда (предложения)
```

### Изменить сайты инфоблока

Пример рассчитан на систему с сайтами `s1` и `st`. Код создает временный тип и инфоблок с сайтами `st` и `s1`, затем меняет список сайтов методом `CIBlock::Update()` и удаляет инфоблок в блоке `finally`.

```php
<?php
use Bitrix\Iblock\IblockSiteTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_iblock_site';
$iblock = new CIBlock();
$iblockId = 0;

$printState = static function (int $iblockId, string $label): void {
    $rows = IblockSiteTable::getList([
        'select' => ['SITE_ID', 'LID' => 'IBLOCK.LID'],
        'filter' => ['=IBLOCK_ID' => $iblockId],
        'order' => ['SITE_ID' => 'ASC'],
    ])->fetchAll();

    echo 'LID инфоблока ', $label, ': ', $rows[0]['LID'] ?? '', PHP_EOL;
    echo 'Сайты ', $label, ': ', implode(', ', array_column($rows, 'SITE_ID')), PHP_EOL;
};

try
{
    $type->Add([
        'ID' => $typeId,
        'SECTIONS' => 'Y',
        'LANG' => ['ru' => ['NAME' => 'Демонстрационный тип', 'SECTION_NAME' => 'Разделы', 'ELEMENT_NAME' => 'Элементы']],
    ]);

    $iblockId = (int)$iblock->Add([
        'NAME' => 'Демонстрационный инфоблок',
        'CODE' => 'demo_iblock_site',
        'IBLOCK_TYPE_ID' => $typeId,
        'SITE_ID' => ['st', 's1'],
        'WORKFLOW' => 'N',
    ]);

    $printState($iblockId, 'после добавления');

    $iblock->Update($iblockId, ['SITE_ID' => 'st']);

    $printState($iblockId, 'после изменения');
}
finally
{
    if ($iblockId > 0)
    {
        CIBlock::Delete($iblockId);
    }
    $type->Delete($typeId);
}
```

Код выведет:

```text
LID инфоблока после добавления: s1
Сайты после добавления: s1, st
LID инфоблока после изменения: st
Сайты после изменения: st
```

## Смотрите также

- [IblockTable](../iblock-table/index.md)
- [IblockTable::resolveIdByCode()](../iblock-table/resolve-id-by-code.md)
- [SiteTable](../../main/site-table/index.md)
- [Создание и настройка инфоблоков](../../../modules/iblocks/setup.md)
- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
