---
title: Прочитать кеш KeyValueEngine::read
description: Метод KeyValueEngine::read читает данные кеша по базовому каталогу, каталогу кеша и имени файла из хранилища «ключ — значение».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::read` читает данные кеша и записывает их в переменную по ссылке. Метод [Cache::initCache](../init-cache.md) вызывает `read`. Интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md) объявляет этот метод.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function read(&$vars, $baseDir, $initDir, $filename, $ttl)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает переменную, в которую метод запишет данные. Метод получает ее по ссылке |
| baseDir\* | `string` | Задает базовый каталог, например `/bitrix/cache/` |
| initDir\* | `string` или `false` | Задает каталог кеша внутри базового каталога |
| filename\* | `string` | Задает имя файла кеша |
| ttl\* | `int` | Задает срок жизни в секундах. Метод использует его как срок блокировки в блокирующем режиме |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если нашел данные, и `false`, если не нашел. Если метод вернул `false`, переменная `vars` содержит `false`, а в блокирующем режиме может остаться без изменений.

Метод не отличает записанное значение `false` от отсутствующего ключа.

## Особенности

- Если версии каталога кеша нет, метод не обращается к ключу данных и сразу возвращает `false`. Версии каталога нет, если в каталог ничего не записывали или его очистил метод [clean](clean.md).
- В блокирующем режиме метод ставит блокировку и возвращает `false`, если срок истек или данные — старая копия. Этот запрос пересчитывает данные, а остальные запросы получают старые данные, пока не выйдет срок хранения. Так же метод обрабатывает копию с суффиксом `|old`, которую оставил метод [clean](clean.md).
- Если код включил сбор статистики методом [Cache::setShowCacheStat](../set-show-cache-stat.md), метод запоминает размер данных и путь. Их возвращают [getReadBytes](get-read-bytes.md) и [getCachePath](get-cache-path.md).

Механизм `CacheEngineValKeyLight` переопределяет метод. Он читает поле хеша каталога и не использует блокировки.

## Примеры

**Пример.** Код читает кеш до и после записи. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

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
    var_dump($engine->read($units, '/bitrix/cache', '/demo_api', '/units.php', 60));

    $engine->write(['kg', 'm'], '/bitrix/cache', '/demo_api', '/units.php', 60);

    var_dump($engine->read($units, '/bitrix/cache', '/demo_api', '/units.php', 60));
    echo implode(', ', $units);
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

Код выведет:

```text
bool(false)
bool(true)
kg, m
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Почему пример удаляет ключи командой `SCAN`, а не методом `clean`, — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::write](write.md)
- [Cache::initCache](../init-cache.md)
