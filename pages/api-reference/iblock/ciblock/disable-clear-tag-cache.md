---
title: Отключить сброс кеша по тегам CIBlock::disableClearTagCache
description: 'Метод CIBlock::disableClearTagCache уменьшает счетчик сброса кеша. Пока счетчик отрицательный, clearIblockTagCache ничего не сбрасывает.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::disableClearTagCache` отключает сброс кеша по тегам инфоблоков. Метод уменьшает внутренний счетчик, поэтому отключение действует, пока счетчик отрицательный.

Сигнатура метода в классе `CIBlock`:

```php
public static function disableClearTagCache()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Счетчик начинает с нуля, и при нулевом значении сброс включен. Один вызов метода делает счетчик равным минус единице и отключает сброс.

-  Методы работают как счетчик. Лишний вызов [enableClearTagCache](enable-clear-tag-cache.md) поднимет счетчик выше нуля, и следующий вызов `disableClearTagCache` сброс не отключит.

-  Пока сброс отключен, метод [clearIblockTagCache](clear-iblock-tag-cache.md) молча ничего не сбрасывает. Записи кеша остаются прежними.

-  Отключение не выполняет отложенный сброс. После включения сбросьте кеш сами.

-  Состояние счетчика действует в пределах запроса. В следующем запросе счетчик снова равен нулю.

## Примеры

Пример отключает сброс и вызывает сброс тега. Код выводит признак попадания в кеш.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_disable_clear_tag';
$cacheId = 'demo_iblock_row';
$cache = Cache::createInstance();
$disabled = false;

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
    $disabled = true;

    var_export($isCached());
    echo PHP_EOL;

    CIBlock::clearIblockTagCache($iblockId);

    var_export($isCached());
    echo PHP_EOL;
}
finally
{
    if ($disabled)
    {
        CIBlock::enableClearTagCache();
    }

    $cache->cleanDir($cacheDir);
}
```

Код выведет:

```text
false
true
```

После сброса тега кеш остался на месте.

## Смотрите также

- [Включить сброс кеша](enable-clear-tag-cache.md)
- [Сбросить кеш инфоблока](clear-iblock-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
