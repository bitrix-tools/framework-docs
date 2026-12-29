---
title: Поставить тег инфоблока в кеш CIBlock::registerWithTagCache
description: 'Метод CIBlock::registerWithTagCache ставит тег iblock_id_ID в собираемый кеш. Полный цикл с кешем, сбросом тега и повторным чтением.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::registerWithTagCache` ставит тег `iblock_id_<ID>` в собираемый кеш. Тег связывает каталог кеша с инфоблоком, чтобы метод [clearIblockTagCache](clear-iblock-tag-cache.md) мог его сбросить.

Сигнатура метода в классе `CIBlock`:

```php
public static function registerWithTagCache($iblock_id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblock_id\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Тег ставится только внутри сбора тегов, между вызовами `startTagCache` и `endTagCache` менеджера кеша. Вне сбора метод ничего не записывает.

-  Для инфоблока, который исключен методом [disableTagCache](disable-tag-cache.md), тег не ставится.

-  Метод `RegisterTag` и сбор тегов константу `BX_COMP_MANAGED_CACHE` не проверяют, поэтому тег записывается и без нее. От константы зависит сброс: [clearIblockTagCache](clear-iblock-tag-cache.md) без нее ничего не сбрасывает.

-  Нулевой идентификатор метод пропускает.

## Примеры

Пример показывает полный цикл. Первое чтение заполняет кеш, второе читает его, сброс тега заставляет прочитать данные заново.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_iblock_tag';
$cacheId = 'demo_iblock_name';
$cache = Cache::createInstance();

$readName = static function () use ($cache, $cacheId, $cacheDir, $iblockId)
{
    if ($cache->initCache(3600, $cacheId, $cacheDir))
    {
        return ['source' => 'кеш', 'name' => (string)$cache->getVars()];
    }

    $cache->startDataCache();

    $taggedCache = Application::getInstance()->getTaggedCache();
    $taggedCache->startTagCache($cacheDir);
    CIBlock::registerWithTagCache($iblockId);
    $taggedCache->endTagCache();

    $name = (string)CIBlock::GetArrayByID($iblockId, 'NAME');
    $cache->endDataCache($name);

    return ['source' => 'база данных', 'name' => $name];
};

try
{
    echo $readName()['source'], PHP_EOL;
    echo $readName()['source'], PHP_EOL;

    CIBlock::clearIblockTagCache($iblockId);

    echo $readName()['source'], PHP_EOL;
}
finally
{
    $cache->cleanDir($cacheDir);
}
```

Код выведет:

```text
база данных
кеш
база данных
```

## Смотрите также

- [Сбросить кеш инфоблока](clear-iblock-tag-cache.md)
- [Исключить инфоблок из тегов](disable-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
