---
title: Сбросить кеш типов инфоблоков TypeTable::cleanCache
description: 'Метод TypeTable::cleanCache сбрасывает кеш ORM-запросов типа и управляемый кеш CIBlockType. Когда его вызывать после записи типов и названий.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `TypeTable::cleanCache` сбрасывает кеш ORM-запросов класса и управляемый кеш, в котором классический класс `CIBlockType` хранит типы и названия. Вызывайте метод после записи названий через [TypeLanguageTable](../type-language-table/index.md).

Сигнатура метода в классе `Bitrix\Iblock\TypeTable`:

```php
public static function cleanCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Методы `add()`, `update()` и `delete()` класса `TypeTable` вызывают `cleanCache()` сами. После `TypeTable::update()` метод `CIBlockType::GetByID()` сразу возвращает новое значение.

- Запись названий через `TypeLanguageTable` управляемый кеш типов не сбрасывает. После `TypeLanguageTable::update()` метод `CIBlockType::GetByIDLang()` возвращает прежнее название, пока не вызван `TypeTable::cleanCache()`.

- Метод не сбрасывает кеш запросов самого `TypeLanguageTable`, для него вызовите `TypeLanguageTable::cleanCache()`.

## Примеры

Пример меняет название типа через `TypeLanguageTable::update()` и читает его методом `CIBlockType::GetByIDLang()` до сброса кеша и после.

```php
<?php
use Bitrix\Iblock\TypeLanguageTable;
use Bitrix\Iblock\TypeTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$typeId = 'demo_clean_cache';

try
{
    TypeTable::add(['ID' => $typeId]);
    TypeLanguageTable::add([
        'IBLOCK_TYPE_ID' => $typeId,
        'LANGUAGE_ID' => 'ru',
        'NAME' => 'Одежда',
    ]);

    $before = CIBlockType::GetByIDLang($typeId, 'ru');
    echo 'До изменения: ', $before['NAME'], PHP_EOL;

    TypeLanguageTable::update(
        ['IBLOCK_TYPE_ID' => $typeId, 'LANGUAGE_ID' => 'ru'],
        ['NAME' => 'Зимняя одежда']
    );

    $stale = CIBlockType::GetByIDLang($typeId, 'ru');
    echo 'После изменения без сброса: ', $stale['NAME'], PHP_EOL;

    TypeTable::cleanCache();

    $fresh = CIBlockType::GetByIDLang($typeId, 'ru');
    echo 'После сброса кеша: ', $fresh['NAME'], PHP_EOL;
}
finally
{
    CIBlockType::Delete($typeId);
}
```

Код выведет:

```text
До изменения: Одежда
После изменения без сброса: Одежда
После сброса кеша: Зимняя одежда
```

## Смотрите также

- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
- [CIBlockType::GetByIDLang](../ciblock-type/get-by-id-lang.md)
- [DataManager](../../main/orm/data/data-manager/index.md)
