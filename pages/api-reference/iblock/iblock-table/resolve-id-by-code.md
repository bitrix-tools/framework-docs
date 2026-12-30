---
title: Найти инфоблок по символьному коду IblockTable::resolveIdByCode
description: 'Метод IblockTable::resolveIdByCode возвращает идентификатор инфоблока по символьному коду CODE и при необходимости проверяет привязку к сайту. Кеш и сброс кеша.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `IblockTable::resolveIdByCode` находит инфоблок по символьному коду `CODE` и возвращает его идентификатор. Вторым аргументом можно проверить, привязан ли инфоблок к сайту.

Сигнатура метода в классе `Bitrix\Iblock\IblockTable`:

```php
public static function resolveIdByCode(string $code, ?string $siteId = null): ?int
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает символьный код инфоблока. Маска не поддерживается. Учет регистра зависит от сравнения строк в базе данных. Для пустой строки метод сразу возвращает `null` |
| siteId | `string\|null` | Задает идентификатор сайта для проверки привязки инфоблока. Значение `null` и пустая строка отключают проверку сайта. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает идентификатор инфоблока или `null`.

Метод возвращает `null`, если код пуст, инфоблок с таким кодом не найден или инфоблок не привязан к указанному сайту.

## Особенности

-  Оба запроса метод выполняет с кешем ORM на 86 400 секунд. Первый запрос ищет инфоблок по полю `CODE`, второй, при заданном сайте, проверяет запись привязки в `IblockSiteTable`.

-  Кеш сбрасывает метод `CIBlock::CleanCache`. Его вызывают `CIBlock::Add`, `CIBlock::Update`, `CIBlock::Delete`, `CIBlock::SetFields` и запись через `IblockTable`: после добавления, изменения и удаления записи кеш инфоблока сбрасывается.

-  Если у нескольких инфоблоков одинаковый `CODE`, метод берет первую найденную запись: сортировка в запросе не задана, а выборка ограничена одной строкой. Проверка сайта при этом сверяется только с этой записью.

-  Метод ищет по полю `CODE`, а не по символьному коду API `API_CODE`. Для поиска ORM-класса элементов используйте [compileEntity](compile-entity.md).

## Примеры

Создайте временный инфоблок с кодом `demo_id_by_code`, привязанный к сайту `s1`, и найдите его по коду и по коду с сайтом.

```php
<?php
use Bitrix\Iblock\IblockTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$type = new CIBlockType();
$typeId = 'demo_id_by_code';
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
        'CODE' => 'demo_id_by_code',
        'SITE_ID' => 's1',
        'WORKFLOW' => 'N',
    ]);

    $foundId = IblockTable::resolveIdByCode('demo_id_by_code');
    echo 'Поиск по коду: ', $foundId === $iblockId ? 'найден' : 'не найден', PHP_EOL;

    $siteIblockId = IblockTable::resolveIdByCode('demo_id_by_code', 's1');
    echo 'Поиск по коду и сайту s1: ', $siteIblockId === $iblockId ? 'найден' : 'не найден', PHP_EOL;

    echo 'Пустой код: ', var_export(IblockTable::resolveIdByCode(''), true), PHP_EOL;
    echo 'Чужой сайт: ', var_export(IblockTable::resolveIdByCode('demo_id_by_code', 's2'), true), PHP_EOL;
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
Поиск по коду: найден
Поиск по коду и сайту s1: найден
Пустой код: NULL
Чужой сайт: NULL
```

## Смотрите также

- [Создать ORM-класс элементов](compile-entity.md)
- [Получить список инфоблоков CIBlock::GetList](../ciblock/get-list.md)
- [Найти инфоблок по коду](../../../modules/iblocks/setup.md#find-iblock)
- [Проверить право на инфоблок](../../../security/access-control.md#check-iblock-right)
