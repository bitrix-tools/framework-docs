---
title: Получить путь последнего кеша KeyValueEngine::getCachePath
description: Метод KeyValueEngine::getCachePath возвращает путь кеша последнего чтения или записи, если включен сбор статистики кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::getCachePath` возвращает путь кеша, который объект механизма прочитал или записал последним. Интерфейс [Bitrix\Main\Data\CacheEngineStatInterface](../../cache-engine-stat-interface/index.md) объявляет этот метод. Класс [Cache](../index.md) передает путь в статистику кеша.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function getCachePath()
```

## Возвращаемое значение

Метод возвращает строку — базовый каталог, каталог кеша и имя файла подряд, без разделителей. Если объект еще ничего не прочитал и не записал, метод возвращает пустую строку. Метод [Cache::createCacheEngine](../create-cache-engine.md) может вернуть копию объекта, который уже работал с кешем. Копия сохраняет прежнее значение этого объекта.

Путь не связан с файлом на диске. Механизм «ключ — значение» не создает файлов. Путь только показывает, к какому кешу обращался объект.

## Особенности

Методы [read](read.md) и [write](write.md) запоминают путь, только если код включил сбор статистики методом [Cache::setShowCacheStat](../set-show-cache-stat.md).

## Примеры

**Пример.** Код записывает кеш со сбором статистики и выводит путь. В блоке `finally` код удаляет все ключи с префиксом `demo_api` и возвращает прежнюю настройку статистики:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Data\CacheEngineRedis;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineRedis([
    'type' => 'redis',
    'sid' => 'demo_api',
    'servers' => [
        ['host' => '127.0.0.1', 'port' => 6379],
    ],
]);

$showCacheStat = Cache::getShowCacheStat();
Cache::setShowCacheStat(true);

try
{
    $engine->write(['kg', 'm'], '/bitrix/cache', '/demo_api', '/units.php', 60);

    echo $engine->getCachePath();
}
finally
{
    // Удаляет все ключи примера, в том числе версии каталогов и множества
    $cursor = '0';

    do
    {
        [$cursor, $keys] = $engine->rawCommand('SCAN', $cursor, 'MATCH', 'demo_api*', 'COUNT', 1000);

        if ($keys)
        {
            $engine->del($keys);
        }
    }
    while ($cursor !== '0');

    Cache::setShowCacheStat($showCacheStat);
}
```

Код выведет `/bitrix/cache/demo_api/units.php`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN`, а не методом `clean`, — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::getReadBytes](get-read-bytes.md)
- [KeyValueEngine::getWrittenBytes](get-written-bytes.md)
