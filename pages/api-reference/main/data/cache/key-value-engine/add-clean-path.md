---
title: Добавить каталог в очередь очистки KeyValueEngine::addCleanPath
description: Метод KeyValueEngine::addCleanPath добавляет префикс очищенного каталога кеша в очередь, по которой delayedDelete удаляет старые ключи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::addCleanPath` добавляет каталог в очередь очистки. Метод [clean](clean.md) вызывает его, когда удаляет каталог кеша. Ключи старой версии остаются в хранилище, и метод [delayedDelete](delayed-delete.md) позже удаляет их по очереди.

Код приложения не вызывает этот метод. Переопределите его, если механизм хранит очередь не в таблице, а в самом хранилище.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function addCleanPath(array $data): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `array` | Задает запись очереди с ключами `PREFIX`, `CLEAN_FROM` и `CLUSTER_GROUP` |

Ключи записи:

- `PREFIX` — префикс ключей данных каталога;
- `CLEAN_FROM` — объект `Bitrix\Main\Type\DateTime`, время, с которого каталог можно очищать;
- `CLUSTER_GROUP` — номер группы кластера из константы `BX_CLUSTER_GROUP`, без нее — `0`.

## Возвращаемое значение

Метод ничего не возвращает.

| Механизм хранения | Куда записывает каталог |
| --- | --- |
| Базовый класс, `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | В таблицу очереди в базе данных методом `CacheCleanPathTable::add` |
| `CacheEngineRedis`, `CacheEngineValKeyLight` | В множество Redis с ключом `<sid>/cacheCleanPath_v1`. Метод записывает только `PREFIX` |

## Примеры

**Пример.** Наследник `DemoQueueRedisEngine` запоминает записи очереди и передает их базовому методу. Код записывает кеш, очищает каталог и выводит ключи записи. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineRedis;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoQueueRedisEngine extends CacheEngineRedis
{
    public array $queued = [];

    public function addCleanPath(array $data): void
    {
        $this->queued[] = $data;

        parent::addCleanPath($data);
    }
}

$engine = new DemoQueueRedisEngine([
    'type' => 'redis',
    'sid' => 'demo_api',
    'servers' => [
        ['host' => '127.0.0.1', 'port' => 6379],
    ],
]);

try
{
    $engine->write(['kg'], '/bitrix/cache', '/demo_api', '/units.php', 60);
    $engine->clean('/bitrix/cache', '/demo_api');

    echo implode(', ', array_keys($engine->queued[0]));
}
finally
{
    // Удаляет все ключи примера, в том числе очередь очистки, версии каталогов и множества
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

Код выведет `PREFIX, CLEAN_FROM, CLUSTER_GROUP`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN` — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::addCleanPaths](add-clean-paths.md)
- [KeyValueEngine::delayedDelete](delayed-delete.md)
- [KeyValueEngine::clean](clean.md)
