---
title: Создать объект тегированного кеша TaggedCache::__construct
description: Конструктор TaggedCache создает отдельный объект тегированного кеша со своим списком начатых каталогов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `TaggedCache::__construct` создает отдельный объект тегированного кеша. Объект получает [пул соединений](../connection-pool/index.md) с базой данных из `Application::getInstance()->getConnectionPool()`.

В коде модуля используйте общий объект из [Application::getTaggedCache](../../application/get-tagged-cache.md). Конструктор нужен, когда список начатых каталогов не должен смешиваться с общим объектом.

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function __construct()
```

## Особенности

У каждого объекта свой список начатых каталогов и свой список тегов, уже прочитанных из базы данных. Теги в базе данных общие. Метод [clearByTag](clear-by-tag.md) любого объекта удаляет кеш с тегом, который сохранил другой объект. Если тег сбросил другой объект, этот объект до конца запроса считает тег сохраненным и повторно его не запишет.

## Примеры

**Пример.** Код создает отдельный объект, помечает им кеш тегом и сбрасывает тег через общий объект приложения:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\TaggedCache;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$application = Application::getInstance();
$taggedCache = new TaggedCache();
$cacheDir = '/vendor/units';

$cache = $application->getCache();
if ($cache->startDataCache(3600, 'units_list', $cacheDir))
{
    $taggedCache->startTagCache($cacheDir);
    $taggedCache->registerTag('vendor_units');
    $taggedCache->endTagCache();
    $cache->endDataCache(['kg', 'g']);
}

var_dump($taggedCache === $application->getTaggedCache());

$application->getTaggedCache()->clearByTag('vendor_units');

var_dump($application->getCache()->initCache(3600, 'units_list', $cacheDir));
```

Код выведет `bool(false)` и `bool(false)`. Объекты разные, но сброс тега через общий объект удалил кеш.

## Смотрите также

- [Application::getTaggedCache](../../application/get-tagged-cache.md)
- [TaggedCache::clearByTag](clear-by-tag.md)
