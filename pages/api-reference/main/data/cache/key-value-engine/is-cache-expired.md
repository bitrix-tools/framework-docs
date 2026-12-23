---
title: Проверить, истек ли кеш KeyValueEngine::isCacheExpired
description: Метод KeyValueEngine::isCacheExpired в механизмах «ключ — значение» всегда возвращает false — срок жизни ключей отслеживает само хранилище.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::isCacheExpired` всегда возвращает `false`, потому что механизм «ключ — значение» ставит срок жизни самим ключам. Интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md) объявляет этот метод. Метод нужен файловому механизму `CacheEngineFiles`, который проверяет срок жизни по файлу кеша.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function isCacheExpired($path)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает путь к файлу кеша. Метод не использует параметр |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод всегда возвращает `false`. Чтобы проверить, есть ли действующий кеш, используйте [read](read.md) или [Cache::initCache](../init-cache.md).

## Примеры

**Пример.** Код проверяет путь, по которому кеша нет, и снимает блокировку конструктора:

```php
<?php
use Bitrix\Main\Data\CacheEngineRedis;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineRedis([
    'type' => 'redis',
    'sid' => 'demo_api',
    'servers' => [
        ['host' => '127.0.0.1', 'port' => 6379],
    ],
]);

var_dump($engine->isCacheExpired('/bitrix/cache/demo_api/units.php'));

// Снимает блокировку, которую поставил конструктор
$engine->delayedDelete();
```

Код выведет `bool(false)`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [Cache::isCacheExpired](../is-cache-expired.md)
- [KeyValueEngine::read](read.md)
