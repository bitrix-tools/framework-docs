---
title: Сбросить кеш по тегу TaggedCache::clearByTag
description: Метод TaggedCache::clearByTag находит каталоги кеша с тегом, удаляет их кеш через Cache::cleanDir и удаляет записи о тегах этих каталогов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaggedCache::clearByTag` удаляет кеш всех каталогов с тегом. Метод находит в базе данных каталоги, к которым [endTagCache](end-tag-cache.md) привязал тег, и для каждого каталога вызывает [Cache::cleanDir](../cache/clean-dir.md). Вызывайте метод после изменения данных, от которых зависит кеш.

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function clearByTag($tag): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tag\* | `string` или `true` | Задает тег, например `vendor_units`. Значение `true` сбрасывает кеш всех каталогов, у которых есть хотя бы один тег, кроме `*`. Метод удаляет и записи с тегом `*` этих каталогов |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод удаляет все ключи каталога. В файловом кеше он удаляет и вложенные каталоги, в Memcache и Redis — только сам каталог. Чтобы сбрасывать разные данные независимо, храните их в разных каталогах.
- Сброс работает только с корневым каталогом кеша по умолчанию — `cache`. Метод создает объект `Cache::createInstance()` и вызывает `cleanDir` с этим каталогом. Кеш, сохраненный с другим `baseDir`, остается.
- Файловый механизм кеша удаляет каталог отложенно. Метод `Cache::cleanDir` переименовывает каталог в `<каталог>.~<число>`, а ядро удаляет его позже. Метод `Cache::initCache` сразу перестает находить кеш.
- Метод удаляет найденные записи о теге и все остальные теги тех же каталогов. Кеш каталога удален, поэтому его теги больше не нужны.
- Сброс не учитывает сайт и соль из `Cache::getSalt`, которые [endTagCache](end-tag-cache.md) сохранил вместе с тегом, поэтому затрагивает кеш с тегом на всех сайтах.
- Ядро вызывает `clearByTag(true)`, когда администратор выключает управляемый кеш компонентов на странице настроек кеша.

## Примеры

**Пример.** Код помечает кеш тегом `vendor_units`, сбрасывает тег и проверяет, что кеш больше не читается:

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
- [Cache::cleanDir](../cache/clean-dir.md)
- [Application::getTaggedCache](../../application/get-tagged-cache.md)
