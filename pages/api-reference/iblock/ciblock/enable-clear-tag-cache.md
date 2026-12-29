---
title: Включить сброс кеша по тегам CIBlock::enableClearTagCache
description: 'Метод CIBlock::enableClearTagCache увеличивает счетчик сброса кеша. Сброс работает, пока счетчик не отрицательный.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::enableClearTagCache` включает сброс кеша по тегам инфоблоков. Метод увеличивает внутренний счетчик, который уменьшает [disableClearTagCache](disable-clear-tag-cache.md).

Сигнатура метода в классе `CIBlock`:

```php
public static function enableClearTagCache()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Сброс включен, пока счетчик не отрицательный. При нуле он включен, поэтому для обычной работы вызывать метод не нужно.

-  Методы работают как счетчик, а не как выключатель. Каждый вызов меняет значение на единицу, поэтому лишний вызов поднимает счетчик выше нуля.

-  Метод не выполняет пропущенный сброс. Если кеш не сбрасывался, пока сброс был отключен, сбросьте его методом [clearIblockTagCache](clear-iblock-tag-cache.md) после включения.

-  Состояние счетчика действует в пределах запроса.

## Примеры

Пример отключает и снова включает сброс, после чего вызывает сброс тега. Код выводит признак попадания в кеш.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_enable_clear_tag';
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
    CIBlock::disableClearTagCache();
    CIBlock::enableClearTagCache();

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
false
```

После включения сброса кеш очищается по тегу.

## Смотрите также

- [Отключить сброс кеша](disable-clear-tag-cache.md)
- [Сбросить кеш инфоблока](clear-iblock-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
