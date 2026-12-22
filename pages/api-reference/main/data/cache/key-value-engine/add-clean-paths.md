---
title: Добавить каталоги в очередь очистки списком KeyValueEngine::addCleanPaths
description: Метод KeyValueEngine::addCleanPaths добавляет в очередь очистки кеша список каталогов пачками по тысяче записей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::addCleanPaths` добавляет в очередь очистки список каталогов. Метод [clean](clean.md) вызывает его, когда удаляет весь базовый каталог и ключ `full_clean` равен `true`. Формат записи тот же, что у метода [addCleanPath](add-clean-path.md).

Код приложения не вызывает этот метод. Если механизм хранит очередь не в таблице, переопределите оба метода.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function addCleanPaths(iterable $items): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| items\* | `iterable` | Задает записи очереди — массив или генератор. Каждая запись — массив с ключами `PREFIX`, `CLEAN_FROM` и `CLUSTER_GROUP` |

## Возвращаемое значение

Метод ничего не возвращает.

| Механизм хранения | Куда записывает каталоги |
| --- | --- |
| Базовый класс, `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | В таблицу очереди в базе данных методом `CacheCleanPathTable::addMulti` |
| `CacheEngineRedis`, `CacheEngineValKeyLight` | В множество Redis с ключом `<sid>/cacheCleanPath_v1`, одной командой `SADD` на пачку. Метод записывает только `PREFIX` |

## Особенности

Метод читает записи по одной и отправляет их пачками по 1000 — значение защищенной константы `CLEAN_PATH_CHUNK`. Последняя пачка может быть меньше. Через генератор код передает много каталогов и не собирает их в массив целиком.

## Примеры

**Пример.** Генератор выводит префикс каждой записи, которую читает метод. Код добавляет каталоги в очередь и выводит префиксы. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineRedis;
use Bitrix\Main\Type\DateTime;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineRedis([
    'type' => 'redis',
    'sid' => 'demo_api',
    'servers' => [
        ['host' => '127.0.0.1', 'port' => 6379],
    ],
]);

$paths = (function ()
{
    foreach (['demo_api|weight', 'demo_api|length'] as $prefix)
    {
        echo $prefix . PHP_EOL;

        yield [
            'PREFIX' => $prefix,
            'CLEAN_FROM' => new DateTime(),
            'CLUSTER_GROUP' => 0,
        ];
    }
})();

try
{
    $engine->addCleanPaths($paths);
}
finally
{
    // Удаляет все ключи примера, в том числе очередь очистки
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

Код выведет:

```text
demo_api|weight
demo_api|length
```

Префиксы в примере вымышленные, поэтому пример не вызывает метод [delayedDelete](delayed-delete.md). Код удаляет очередь `demo_api|v1.1/cacheCleanPath_v1` в блоке `finally` вместе с блокировкой конструктора.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN` — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::addCleanPath](add-clean-path.md)
- [KeyValueEngine::delayedDelete](delayed-delete.md)
