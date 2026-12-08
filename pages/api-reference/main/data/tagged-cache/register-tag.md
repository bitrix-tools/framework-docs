---
title: Добавить тег TaggedCache::registerTag
description: Метод TaggedCache::registerTag добавляет тег ко всем каталогам, для которых вызван startTagCache и еще не вызван endTagCache.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `TaggedCache::registerTag` добавляет тег ко всем начатым каталогам кеша. Начатый каталог — каталог, для которого вызван [startTagCache](start-tag-cache.md) и еще не вызван [endTagCache](end-tag-cache.md) или [abortTagCache](abort-tag-cache.md). В базу данных тег попадает при вызове `endTagCache`.

Сигнатура метода в классе `Bitrix\Main\Data\TaggedCache`:

```php
public function registerTag($tag): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tag\* | `string` | Задает тег, например `vendor_units` или `iblock_id_5` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Если начатых каталогов нет, метод ничего не делает.
- Метод не дублирует повторный тег для того же каталога.
- При вложенных вызовах [startTagCache](start-tag-cache.md) тег получают и внутренний, и внешний каталог. Сброс тега удаляет кеш обоих каталогов.

## Примеры

**Пример.** Код кеширует каталог `/vendor/catalog`, внутри него кеширует `/vendor/units` с тегом `vendor_units` и сбрасывает тег. Кеш обоих каталогов перестает читаться:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$application = Application::getInstance();
$taggedCache = $application->getTaggedCache();

$catalogCache = $application->getCache();
if ($catalogCache->startDataCache(3600, 'catalog', '/vendor/catalog'))
{
    $taggedCache->startTagCache('/vendor/catalog');

    $unitsCache = $application->getCache();
    if ($unitsCache->startDataCache(3600, 'units_list', '/vendor/units'))
    {
        $taggedCache->startTagCache('/vendor/units');
        $taggedCache->registerTag('vendor_units');
        $taggedCache->endTagCache();
        $unitsCache->endDataCache(['kg', 'g']);
    }

    $taggedCache->endTagCache();
    $catalogCache->endDataCache(['units' => ['kg', 'g']]);
}

$taggedCache->clearByTag('vendor_units');

var_dump($application->getCache()->initCache(3600, 'catalog', '/vendor/catalog'));
var_dump($application->getCache()->initCache(3600, 'units_list', '/vendor/units'));
```

Код выведет `bool(false)` и `bool(false)`.

## Смотрите также

- [TaggedCache::startTagCache](start-tag-cache.md)
- [TaggedCache::endTagCache](end-tag-cache.md)
- [TaggedCache::clearByTag](clear-by-tag.md)
