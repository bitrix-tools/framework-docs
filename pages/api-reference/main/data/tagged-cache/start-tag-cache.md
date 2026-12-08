---
title: Начать список тегов каталога TaggedCache::startTagCache
description: Метод TaggedCache::startTagCache добавляет каталог кеша в начало списка начатых каталогов, чтобы registerTag привязал к нему теги.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaggedCache::startTagCache` начинает список тегов для каталога кеша. Каталог встает в начало списка начатых каталогов. Метод [registerTag](register-tag.md) привязывает к нему теги, а [endTagCache](end-tag-cache.md) сохраняет их в базу данных.

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function startTagCache($relativePath) : void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| relativePath\* | `string` | Задает каталог кеша, например `/vendor/units`. Передайте тот же каталог, что в `initDir` методов `Cache::initCache` и `Cache::startDataCache` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод не проверяет каталог и ничего не пишет в базу данных. Записи появляются при вызове [endTagCache](end-tag-cache.md).
- Метод принимает пустую строку вместо каталога, но [endTagCache](end-tag-cache.md) не сохраняет для нее теги. Метод `Cache::initCache` без каталога пишет кеш в каталог `default`, поэтому передавайте каталог в оба метода.
- Вызовы можно вкладывать. Тег из [registerTag](register-tag.md) получают все начатые каталоги, а [endTagCache](end-tag-cache.md) и [abortTagCache](abort-tag-cache.md) закрывают последний начатый каталог.

## Примеры

**Пример.** Код помечает кеш каталога `/vendor/units` тегом `vendor_units` и проверяет, что сброс тега удаляет кеш:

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

$taggedCache->clearByTag('vendor_units');

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));
```

Код выведет `bool(false)`.

## Смотрите также

- [TaggedCache::registerTag](register-tag.md)
- [TaggedCache::endTagCache](end-tag-cache.md)
- [Cache::startDataCache](../cache/start-data-cache.md)
