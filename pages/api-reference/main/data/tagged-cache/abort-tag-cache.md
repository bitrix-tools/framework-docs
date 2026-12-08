---
title: Отменить список тегов каталога TaggedCache::abortTagCache
description: Метод TaggedCache::abortTagCache закрывает последний начатый каталог кеша и не сохраняет его теги.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaggedCache::abortTagCache` закрывает последний каталог, начатый методом [startTagCache](start-tag-cache.md), и не сохраняет его теги в базу данных. Вызывайте метод вместе с `Cache::abortDataCache`, когда код не сохраняет кеш, например если не получил данные.

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function abortTagCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод закрывает каталог, даже если тегов для него нет. Используйте его вместо [endTagCache](end-tag-cache.md), если не вызывали [registerTag](register-tag.md).
- Теги, которые [registerTag](register-tag.md) добавил внешним начатым каталогам, остаются у них. Вызов `endTagCache` для внешнего каталога сохраняет эти теги.

## Примеры

**Пример.** Код отменяет кеш и теги, если данных нет:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$application = Application::getInstance();
$taggedCache = $application->getTaggedCache();
$cacheDir = '/vendor/units';

$cache = $application->getCache();
if ($cache->startDataCache(3600, 'units_list', $cacheDir))
{
    $taggedCache->startTagCache($cacheDir);
    $taggedCache->registerTag('vendor_units');

    $units = [];

    if (empty($units))
    {
        $taggedCache->abortTagCache();
        $cache->abortDataCache();
    }
    else
    {
        $taggedCache->endTagCache();
        $cache->endDataCache($units);
    }
}

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));
```

Код выведет `bool(false)`, потому что кеш не сохранен.

## Смотрите также

- [TaggedCache::endTagCache](end-tag-cache.md)
- [Cache::abortDataCache](../cache/abort-data-cache.md)
