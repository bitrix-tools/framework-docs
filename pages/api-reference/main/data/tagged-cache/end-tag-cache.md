---
title: Сохранить теги начатых каталогов TaggedCache::endTagCache
description: Метод TaggedCache::endTagCache сохраняет в базу данных теги начатых каталогов кеша и закрывает последний начатый каталог.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaggedCache::endTagCache` сохраняет теги в базу данных и закрывает последний каталог, начатый методом [startTagCache](start-tag-cache.md). Вызывайте метод после [registerTag](register-tag.md).

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function endTagCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод сохраняет теги всех начатых каталогов, а не только последнего, и пропускает каталог с пустым именем.
- Метод не добавляет повторно тег, который уже есть у каталога в базе данных. Для каждого каталога он один раз читает существующие теги и запоминает их в объекте. Метод отбирает теги по сайту `SITE_ID` и соли — хешу имени текущего скрипта из `Cache::getSalt`, строке вида `/a1b`.
- Запись в базу данных содержит тег, каталог, константу `SITE_ID` и соль из `Cache::getSalt`. Поэтому вызывайте метод после подключения пролога, который определяет `SITE_ID`.
- Если на объекте еще не вызывали [registerTag](register-tag.md) с начатым каталогом, метод не закрывает каталог. Флаг первого вызова не сбрасывается до конца жизни объекта, поэтому для каталога без тегов всегда вызывайте [abortTagCache](abort-tag-cache.md).

## Примеры

**Пример.** Код сохраняет кеш с тегом и сбрасывает тег:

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
    $taggedCache->endTagCache();
    $cache->endDataCache(['kg', 'g']);
}

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));

$taggedCache->clearByTag('vendor_units');

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [TaggedCache::registerTag](register-tag.md)
- [TaggedCache::abortTagCache](abort-tag-cache.md)
- [Cache::endDataCache](../cache/end-data-cache.md)
