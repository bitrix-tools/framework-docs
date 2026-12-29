---
title: Исключить инфоблок из тегов кеша CIBlock::disableTagCache
description: 'Метод CIBlock::disableTagCache запрещает registerWithTagCache ставить тег инфоблока. Записи кеша перестают зависеть от сброса тега инфоблока.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::disableTagCache` запрещает методу [registerWithTagCache](register-with-tag-cache.md) ставить тег инфоблока. Записи кеша, собранные после вызова, перестают зависеть от сброса тега этого инфоблока.

Сигнатура метода в классе `CIBlock`:

```php
public static function disableTagCache($iblock_id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblock_id\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Метод записывает идентификатор во внутренний список исключений. Список действует в пределах запроса.

-  Это не счетчик. Повторный вызов ничего не меняет, а [enableTagCache](enable-tag-cache.md) убирает запись из списка целиком.

-  Метод влияет только на простановку тега. Уже собранные записи кеша с тегом инфоблока метод не трогает.

-  Нулевой идентификатор метод пропускает.

## Примеры

Пример исключает инфоблок из тегов и вызывает сброс тега. Код выводит признак попадания в кеш.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_disable_tag';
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
    CIBlock::disableTagCache($iblockId);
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
        CIBlock::enableTagCache($iblockId);
    }

    $cache->cleanDir($cacheDir);
}
```

Код выведет:

```text
false
true
```

Тег не поставлен, поэтому сброс кеш не обновил.

## Смотрите также

- [Вернуть инфоблок в теги](enable-tag-cache.md)
- [Поставить тег инфоблока](register-with-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
