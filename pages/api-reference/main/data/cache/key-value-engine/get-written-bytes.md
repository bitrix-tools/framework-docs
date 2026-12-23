---
title: Получить размер записанных данных KeyValueEngine::getWrittenBytes
description: Метод KeyValueEngine::getWrittenBytes возвращает размер данных последней записи кеша в байтах, если включен сбор статистики кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::getWrittenBytes` возвращает размер данных, которые объект механизма записал последним вызовом [write](write.md). Интерфейс [Bitrix\Main\Data\CacheEngineStatInterface](../../cache-engine-stat-interface/index.md) объявляет этот метод. Класс [Cache](../index.md) вызывает его после записи и передает размер в статистику кеша.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function getWrittenBytes()
```

## Возвращаемое значение

Метод возвращает целое число — длину сериализованных данных в байтах. Если объект еще ничего не записал, метод возвращает `0`. Метод [Cache::createCacheEngine](../create-cache-engine.md) может вернуть копию объекта, который уже работал с кешем. Копия сохраняет прежнее значение этого объекта.

## Особенности

Метод [write](write.md) запоминает размер, только если код включил сбор статистики методом [Cache::setShowCacheStat](../set-show-cache-stat.md). Без сбора статистики `getWrittenBytes` возвращает `0` или размер, который объект запомнил раньше.

Метод `write` считает размер как длину строки `serialize` от данных. Метод не показывает, сколько байтов заняли данные в хранилище после сжатия.

## Примеры

**Пример.** Код включает сбор статистики, записывает кеш и выводит размер данных. В блоке `finally` код удаляет все ключи с префиксом `demo_api` и возвращает прежнюю настройку статистики:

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

    echo $engine->getWrittenBytes();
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

Код выведет `31`.

Это длина строки `a:2:{i:0;s:2:"kg";i:1;s:1:"m";}`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN`, а не методом `clean`, — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::getReadBytes](get-read-bytes.md)
- [KeyValueEngine::getCachePath](get-cache-path.md)
- [Cache::setShowCacheStat](../set-show-cache-stat.md)
