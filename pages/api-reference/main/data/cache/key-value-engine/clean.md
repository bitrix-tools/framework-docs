---
title: Удалить кеш KeyValueEngine::clean
description: Метод KeyValueEngine::clean удаляет кеш файла, каталога или всего базового каталога в хранилище «ключ — значение». Метод удаляет каталог сменой версии.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::clean` удаляет кеш файла, каталога кеша или всего базового каталога — в зависимости от переданных аргументов. Методы [Cache::clean](../clean.md) и [Cache::cleanDir](../clean-dir.md) вызывают `clean`. Интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md) объявляет этот метод.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function clean($baseDir, $initDir = false, $filename = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| baseDir\* | `string` | Задает базовый каталог, например `/bitrix/cache/` |
| initDir | `string` или `false` | Задает каталог кеша. По умолчанию — `false` |
| filename | `string` или `false` | Задает имя файла кеша. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает. Если хранилище недоступно, метод ничего не делает.

| Аргументы | Что удаляет метод |
| --- | --- |
| `filename` задан | Ключ данных файла и его запись в множестве каталога. В блокирующем режиме метод перед удалением сохраняет копию данных на `ttlOld` секунд |
| `initDir` задан, `filename` пуст | Ключ версии каталога. Следующая запись создаст новую версию, и старые ключи данных станут недоступны. Метод добавляет префикс старой версии в очередь очистки методом [addCleanPath](add-clean-path.md). Сами ключи удалит метод [delayedDelete](delayed-delete.md) |
| Задан только `baseDir` | Ключ версии базового каталога. Все каталоги кеша внутри него становятся недоступны. Если в секции `cache` ключ `full_clean` равен `true`, метод добавляет префиксы всех каталогов в очередь очистки методом [addCleanPaths](add-clean-paths.md) |

{% note warning "" %}

Вызов только с `baseDir`, например `/bitrix/cache/`, сбрасывает весь кеш сайта в этом базовом каталоге. Не делайте так на рабочем сайте — страницы будут строить кеш заново.

{% endnote %}

## Особенности {#features}

- Если версии каталога кеша нет, вызов с `initDir` ничего не делает, потому что удалять нечего.
- После очистки каталога метод ставит ключ `<sid>|needClean` на час. По этому ключу метод [delayedDelete](delayed-delete.md) определяет, что очередь очистки не пуста.
- В блокирующем режиме метод сохраняет прежнюю версию каталога на `ttlOld` секунд, и метод [read](read.md) пока отдает старые данные. Базовый метод [addCleanPath](add-clean-path.md) отмечает в таблице очереди, что каталог можно очищать только после этого срока. Механизм `CacheEngineRedis` хранит очередь в Redis без времени, поэтому метод [delayedDelete](delayed-delete.md) может удалить старые данные раньше.
- Механизм хранит ключ версии базового каталога без срока жизни. После очистки каталога и вызова [delayedDelete](delayed-delete.md) в хранилище остается и множество частей каталога — ключ с префиксом каталога и окончанием `|IL:`. Ни `clean`, ни `delayedDelete` не удаляют этот ключ, и срока жизни у него нет. Еще на час остается ключ `<sid>|needClean`.
- Из-за этих ключей примеры на страницах класса, которые записывают кеш, удаляют в блоке `finally` все ключи с префиксом `demo_api`. Примеры перебирают ключи командой Redis `SCAN` через метод `rawCommand` класса `CacheEngineRedis` и удаляют методом [del](del.md). В отличие от `KEYS`, команда `SCAN` перебирает ключи частями и не блокирует сервер.

Механизм `CacheEngineValKeyLight` переопределяет метод. Он удаляет файл из хеша каталога, а каталог — вместе с хешем.

## Примеры

**Пример.** Код записывает два файла в каталог кеша, удаляет один файл, затем весь каталог. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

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
    $engine->write(['kg'], '/bitrix/cache', '/demo_api', '/weight.php', 60);
    $engine->write(['m'], '/bitrix/cache', '/demo_api', '/length.php', 60);

    $engine->clean('/bitrix/cache', '/demo_api', '/weight.php');
    var_dump($engine->read($units, '/bitrix/cache', '/demo_api', '/weight.php', 60));
    var_dump($engine->read($units, '/bitrix/cache', '/demo_api', '/length.php', 60));

    $engine->clean('/bitrix/cache', '/demo_api');
    var_dump($engine->read($units, '/bitrix/cache', '/demo_api', '/length.php', 60));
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
bool(false)
```

Первый вызов `read` не нашел удаленный файл, второй нашел соседний файл. После очистки каталога соседний файл тоже недоступен.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::delayedDelete](delayed-delete.md)
- [KeyValueEngine::addCleanPath](add-clean-path.md)
- [Cache::cleanDir](../clean-dir.md)
