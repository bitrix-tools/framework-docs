---
title: TaggedCache — сброс кеша по тегу
description: Класс Bitrix\Main\Data\TaggedCache привязывает теги к каталогам кеша и удаляет кеш всех каталогов с тегом методом clearByTag.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TaggedCache` связывает каталог кеша [Cache](../cache/index.md) с тегом, например `vendor_units`. Код, который меняет данные, вызывает [clearByTag](clear-by-tag.md), и класс удаляет кеш всех каталогов с этим тегом. Так не нужно помнить, в каких каталогах лежит кеш с этими данными.

Метод [Application::getTaggedCache](../../application/get-tagged-cache.md) возвращает объект тегированного кеша, один на запрос:

```php
use Bitrix\Main\Application;

$taggedCache = Application::getInstance()->getTaggedCache();
```

Теги хранятся в базе данных. Каждая запись связывает тег с каталогом кеша, сайтом `SITE_ID` и солью — хешем имени текущего скрипта из [Cache::getSalt](../cache/get-salt.md).

Подробнее — в статье [Кеширование](../../../../performance/caching.md#tagged-cache).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает отдельный объект тегированного кеша | |
| [startTagCache](start-tag-cache.md) | Начинает список тегов для каталога кеша | |
| [registerTag](register-tag.md) | Добавляет тег к начатым каталогам | |
| [endTagCache](end-tag-cache.md) | Сохраняет теги начатых каталогов в базу данных | |
| [abortTagCache](abort-tag-cache.md) | Отменяет список тегов каталога | |
| [clearByTag](clear-by-tag.md) | Удаляет кеш всех каталогов с тегом | |
| [deleteAllTags](delete-all-tags.md) | Удаляет все записи о тегах | |

## Как пометить кеш тегом и сбросить его

Класс привязывает тег к каталогу кеша, а не к ключу. Поэтому передайте в [startTagCache](start-tag-cache.md) тот же каталог, что в `initDir` методов [Cache::initCache](../cache/init-cache.md) и [Cache::startDataCache](../cache/start-data-cache.md). Корневой каталог кеша `baseDir` оставьте по умолчанию — `cache`. Метод [clearByTag](clear-by-tag.md) удаляет кеш только в нем.

1. Начните запись кеша методом [Cache::startDataCache](../cache/start-data-cache.md). Он возвращает `true`, если кеша нет.
2. Начните список тегов каталога методом [startTagCache](start-tag-cache.md).
3. Добавьте тег методом [registerTag](register-tag.md).
4. Сохраните теги в базу данных методом [endTagCache](end-tag-cache.md).
5. Сохраните данные в кеш методом [Cache::endDataCache](../cache/end-data-cache.md).

Если данные не получены и кеш сохранять не нужно, вызовите [abortTagCache](abort-tag-cache.md) и [Cache::abortDataCache](../cache/abort-data-cache.md).

После изменения данных вызовите [clearByTag](clear-by-tag.md). Метод удаляет кеш каждого каталога с тегом через [Cache::cleanDir](../cache/clean-dir.md) и удаляет записи о тегах этих каталогов.

**Пример.** Код сохраняет список единиц измерения в кеш с тегом `vendor_units`, затем сбрасывает тег и проверяет, что кеш больше не читается:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$application = Application::getInstance();
$taggedCache = $application->getTaggedCache();
$cache = $application->getCache();
$cacheDir = '/vendor/units';

if ($cache->initCache(3600, 'units_list', $cacheDir))
{
    $units = $cache->getVars();
}
elseif ($cache->startDataCache())
{
    $taggedCache->startTagCache($cacheDir);

    $units = ['kg', 'g'];

    if (empty($units))
    {
        $taggedCache->abortTagCache();
        $cache->abortDataCache();
    }
    else
    {
        $taggedCache->registerTag('vendor_units');
        $taggedCache->endTagCache();
        $cache->endDataCache($units);
    }
}

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));

// данные изменились — сбрасываем кеш по тегу
$taggedCache->clearByTag('vendor_units');

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));
```

Код выведет `bool(true)` и `bool(false)`. До сброса тега кеш читается, после сброса — нет.

## Смотрите также

- [Cache](../cache/index.md)
- [Application::getTaggedCache](../../application/get-tagged-cache.md)
- [Кеширование](../../../../performance/caching.md#tagged-cache)
