---
title: Записать кеш KeyValueEngine::write
description: Метод KeyValueEngine::write записывает данные кеша по базовому каталогу, каталогу кеша и имени файла в хранилище «ключ — значение».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::write` записывает данные кеша. Метод [Cache::endDataCache](../end-data-cache.md) вызывает `write`. Интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md) объявляет этот метод. Метод строит ключ хранилища из каталогов и имени файла. Подробнее — в разделе [Как механизм хранит кеш](index.md#storage).

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function write($vars, $baseDir, $initDir, $filename, $ttl)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает данные кеша. `Cache` передает массив с ключами `CONTENT` и `VARS` |
| baseDir\* | `string` | Задает базовый каталог, например `/bitrix/cache/` |
| initDir\* | `string` или `false` | Задает каталог кеша внутри базового каталога |
| filename\* | `string` | Задает имя файла кеша, например `/ab/abcdef.php` |
| ttl\* | `int` | Задает срок жизни в секундах |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод создает версии базового каталога и каталога кеша, если их еще нет. Механизм хранит версии без срока жизни.
- Срок хранения ключа данных — `ttl`, умноженный на `ttl_multiplier`. Множитель действует в блокирующем режиме, без него он равен единице.
- В блокирующем режиме метод хранит данные вместе со временем окончания срока, удаляет старую копию с суффиксом `|old` и снимает блокировку, которую поставил [read](read.md).
- Метод добавляет ключ данных в множество своего каталога. По этому множеству метод [delayedDelete](delayed-delete.md) потом удаляет данные очищенного каталога.
- Если в секции `cache` ключ `full_clean` равен `true`, метод добавляет префикс каталога и в список каталогов базового каталога. Тогда метод [clean](clean.md) без каталога удаляет и данные.
- Если код включил сбор статистики методом [Cache::setShowCacheStat](../set-show-cache-stat.md), метод запоминает размер данных и путь. Их возвращают [getWrittenBytes](get-written-bytes.md) и [getCachePath](get-cache-path.md).

Механизм `CacheEngineValKeyLight` переопределяет метод. Он хранит файлы одного каталога полями одного хеша Redis.

## Примеры

**Пример.** Код записывает кеш и читает его. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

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

try
{
    $engine->write(['kg' => 'Kilogram'], '/bitrix/cache', '/demo_api', '/units.php', 60);

    $engine->read($units, '/bitrix/cache', '/demo_api', '/units.php', 60);
    echo $units['kg'];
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
}
```

Код выведет `Kilogram`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN`, а не методом `clean`, — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::read](read.md)
- [KeyValueEngine::clean](clean.md)
- [Cache::endDataCache](../end-data-cache.md)
