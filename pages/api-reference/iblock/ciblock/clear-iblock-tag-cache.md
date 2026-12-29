---
title: Сбросить кеш по тегу инфоблока CIBlock::clearIblockTagCache
description: 'Метод CIBlock::clearIblockTagCache очищает каталоги кеша, помеченные тегом iblock_id_ID. Условия работы и связь с отключением сброса.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::clearIblockTagCache` очищает каталоги кеша, помеченные тегом `iblock_id_<ID>`. Тег ставит метод [registerWithTagCache](register-with-tag-cache.md).

Сигнатура метода в классе `CIBlock`:

```php
public static function clearIblockTagCache($iblock_id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblock_id\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  При отключенном сбросе метод молча ничего не делает. Признак сброса ведет пара методов [disableClearTagCache](disable-clear-tag-cache.md) и [enableClearTagCache](enable-clear-tag-cache.md).

-  При неопределенной константе `BX_COMP_MANAGED_CACHE` метод тоже ничего не делает. От константы зависит именно сброс: простановка тега работает и без нее.

-  Сброс выполняет менеджер кеша методом `ClearByTag`. Метод очищает каталоги кеша, помеченные тегом этого инфоблока, целиком.

-  Нулевой идентификатор метод пропускает.

-  Метод не выполняет пропущенный сброс. Если сброс был отключен, после включения сбросьте кеш сами.

## Примеры

Пример заполняет кеш, сбрасывает тег и читает данные повторно. Код выводит признак попадания в кеш на каждом шаге.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_clear_iblock_tag';
$cacheId = 'demo_iblock_row';
$cache = Cache::createInstance();

$isCached = static function () use ($cache, $cacheId, $cacheDir, $iblockId)
{
    if ($cache->initCache(3600, $cacheId, $cacheDir))
    {
        return true;
    }

    $cache->startDataCache();

    $taggedCache = Application::getInstance()->getTaggedCache();
    $taggedCache->startTagCache($cacheDir);
    CIBlock::registerWithTagCache($iblockId);
    $taggedCache->endTagCache();

    $cache->endDataCache(['NAME' => (string)CIBlock::GetArrayByID($iblockId, 'NAME')]);

    return false;
};

try
{
    var_export($isCached());
    echo PHP_EOL;
    var_export($isCached());
    echo PHP_EOL;

    CIBlock::clearIblockTagCache($iblockId);

    var_export($isCached());
    echo PHP_EOL;
}
finally
{
    $cache->cleanDir($cacheDir);
}
```

Код выведет:

```text
false
true
false
```

Третий вызов читает данные заново после сброса тега.

## Смотрите также

- [Поставить тег инфоблока](register-with-tag-cache.md)
- [Отключить сброс кеша](disable-clear-tag-cache.md)
- [Включить сброс кеша](enable-clear-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
