---
title: Вернуть инфоблок в теги кеша CIBlock::enableTagCache
description: 'Метод CIBlock::enableTagCache снимает запрет на тег инфоблока, поставленный методом disableTagCache. Тег снова связывает кеш с инфоблоком.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::enableTagCache` снимает запрет, который ставит [disableTagCache](disable-tag-cache.md). После вызова [registerWithTagCache](register-with-tag-cache.md) снова ставит тег инфоблока.

Сигнатура метода в классе `CIBlock`:

```php
public static function enableTagCache($iblock_id)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| iblock_id\* | `int` | Задает идентификатор инфоблока. Метод приводит значение к числу |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Метод убирает идентификатор из внутреннего списка исключений целиком. Счетчика здесь нет, поэтому один вызов снимает любой запрет этого инфоблока.

-  Метод не ставит тег сам. Тег ставит следующий вызов [registerWithTagCache](register-with-tag-cache.md) внутри сбора тегов.

-  Записи кеша, собранные без тега, метод не связывает с инфоблоком. Сброс тега на такой каталог не действует, а очистить каталог можно и вручную.

-  Нулевой идентификатор метод пропускает.

## Примеры

Пример исключает инфоблок из тегов, возвращает его и вызывает сброс тега. Код выводит признак попадания в кеш.

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 1;
$cacheDir = '/demo_enable_tag';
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
    CIBlock::disableTagCache($iblockId);
    CIBlock::enableTagCache($iblockId);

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

Тег поставлен, поэтому сброс очищает кеш.

## Смотрите также

- [Исключить инфоблок из тегов](disable-tag-cache.md)
- [Поставить тег инфоблока](register-with-tag-cache.md)
- [Тегированный кеш](../../../performance/caching.md#tagged-cache)
