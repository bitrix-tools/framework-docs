---
title: CacheEngineStatInterface — статистика механизма кеша
description: 'Интерфейс Bitrix\Main\Data\CacheEngineStatInterface описывает механизм хранения кеша, который сообщает размер и путь последнего чтения или записи.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `CacheEngineStatInterface` дополняет [CacheEngineInterface](../cache-engine-interface/index.md). Он описывает механизм хранения, который запоминает размер и путь последней операции с кешем. Отладочная информация страницы показывает эти данные.

Реализуйте интерфейс в своем механизме, если размер кеша нужен в статистике. Интерфейс необязателен. Если механизм его не реализует, кеш работает, а в статистику попадают размер `0` и пустой путь.

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getReadBytes](get-read-bytes.md) | Возвращает размер последнего чтения в байтах | |
| [getWrittenBytes](get-written-bytes.md) | Возвращает размер последней записи в байтах | |
| [getCachePath](get-cache-path.md) | Возвращает путь кеша, который механизм прочитал или записал последним | |

## Кто читает статистику {#readers}

Класс [Cache](../cache/index.md) и класс `CPageCache` классического API вызывают методы интерфейса, только если включен сбор статистики. Метод [Cache::setShowCacheStat](../cache/set-show-cache-stat.md) включает его для текущего запроса.

1. После успешного чтения класс вызывает `getReadBytes` и `getCachePath`.
2. После записи класс вызывает `getWrittenBytes` и `getCachePath`.
3. Класс передает размер и путь в `Bitrix\Main\Diag\CacheTracker`. Метод `getCacheStatBytes` этого класса возвращает общий размер, а метод `getCacheTracking` — список операций.

Панель отладочной информации и отладка компонентов берут данные из `CacheTracker`.

## Реализации {#implementations}

| Класс | Когда запоминает размер и путь | Что считает размером |
| --- | --- | --- |
| `CacheEngineFiles` | Всегда | Размер файла кеша вместе со служебным заголовком |
| [KeyValueEngine](../cache/key-value-engine/index.md) и его наследники — механизмы Redis, Memcached и APCu | Только если включен сбор статистики | Длину строки `serialize` от данных |
| `CacheEngineNone` | Никогда. Методы возвращают `0` и пустую строку | — |

## Примеры

**Пример.** Механизм `DemoStatCacheEngine` хранит кеш в памяти и считает размер данных. Для краткости класс наследует `CacheEngineNone`, который уже реализует оба интерфейса. Код включает сбор статистики, записывает кеш и выводит, насколько вырос общий размер. Блок `finally` возвращает прежнюю настройку статистики:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Data\CacheEngineNone;
use Bitrix\Main\Diag\CacheTracker;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoStatCacheEngine extends CacheEngineNone
{
    private array $items = [];
    private int $written = 0;
    private string $path = '';

    public function write($vars, $baseDir, $initDir, $filename, $ttl)
    {
        $content = serialize($vars);

        $this->path = $baseDir . $initDir . $filename;
        $this->written = strlen($content);
        $this->items[$this->path] = $content;
    }

    public function getWrittenBytes()
    {
        return $this->written;
    }

    public function getCachePath()
    {
        return $this->path;
    }
}

$engine = new DemoStatCacheEngine();
$showCacheStat = Cache::getShowCacheStat();
$bytesBefore = CacheTracker::getCacheStatBytes();

Cache::setShowCacheStat(true);

try
{
    $cache = new Cache($engine);
    $cache->noOutput();

    if ($cache->startDataCache(3600, 'demo_api_units', '/demo_api'))
    {
        $cache->endDataCache(['kg', 'm']);
    }

    echo $engine->getWrittenBytes() . "\n";
    echo CacheTracker::getCacheStatBytes() - $bytesBefore . "\n";
}
finally
{
    Cache::setShowCacheStat($showCacheStat);
}
```

Код выведет:

```text
69
69
```

## Смотрите также

- [CacheEngineInterface](../cache-engine-interface/index.md)
- [Cache::setShowCacheStat](../cache/set-show-cache-stat.md)
- [Cache::getShowCacheStat](../cache/get-show-cache-stat.md)
