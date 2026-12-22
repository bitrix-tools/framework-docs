---
title: Удалить старые ключи из очереди очистки KeyValueEngine::delayedDelete
description: Метод KeyValueEngine::delayedDelete удаляет ключи данных очищенных каталогов кеша по очереди очистки. Ядро вызывает его фоновым заданием.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::delayedDelete` удаляет из хранилища старые ключи данных каталогов, которые очистил метод [clean](clean.md). Конструктор механизма добавляет метод в фоновые задания приложения. Метод [Application::terminate](../../../application/terminate.md) выполняет фоновые задания в конце запроса. Если скрипт завершается без вызова `terminate`, например консольный скрипт только с `prolog_before.php`, вызовите `delayedDelete` вручную.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function delayedDelete(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод работает, только если ключ `<sid>|needClean` равен `Y`. Ключ ставит метод [clean](clean.md) при очистке каталога. Если ключ не равен `Y`, метод снимает блокировку `<sid>|cacheClean` и завершается.
- За один вызов метод берет из очереди на десять каталогов больше, чем число в ключе `<sid>|delCount`, по умолчанию — один. Если метод успел обработать больше каталогов, он запоминает новое число на семь дней. Если время вышло, а метод обработал меньше, он уменьшает число на единицу.
- По каждому каталогу метод читает множество частей и удаляет каждую часть методом [deleteBySet](delete-by-set.md) вместе с ключами данных.
- На работу у метода есть пять секунд. Каталог, который метод не успел обработать, остается в очереди до следующего вызова.
- Если очередь пуста, метод ставит `<sid>|needClean` в `N` на час.
- В конце метод снимает блокировку `<sid>|cacheClean`, которую поставил конструктор.
- Базовый метод выбирает записи таблицы очереди без учета префикса `sid`. Все механизмы с этой очередью и той же группой кластера обрабатывают общие записи. Свой механизм с другим хранилищем удалит из таблицы записи кеша сайта, а ключи сайта останутся. Поэтому механизм из примера на [странице класса](index.md#extend) переопределяет методы очереди очистки.

Реализации отличаются источником очереди.

| Механизм хранения | Откуда берет каталоги |
| --- | --- |
| Базовый класс, `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | Из таблицы очереди в базе данных — записи с наступившим `CLEAN_FROM` и группой кластера процесса. Обработанные записи метод удаляет пачками по 1000 |
| `CacheEngineRedis` | Из множества `<sid>/cacheCleanPath_v1` — случайные записи. Обработанные префиксы метод удаляет из множества по имени |
| `CacheEngineValKeyLight` | Из того же множества. Каталог — один хеш, поэтому метод удаляет хеши одной командой. Число по умолчанию — десять |

## Примеры

**Пример.** Наследник `DemoSweepRedisEngine` считает ключи, которые удаляет [deleteBySet](delete-by-set.md). Код записывает два файла, очищает каталог и обрабатывает очередь. В блоке `finally` код удаляет все ключи с префиксом `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineRedis;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoSweepRedisEngine extends CacheEngineRedis
{
    public int $deleted = 0;

    public function deleteBySet($key, $prefix = '')
    {
        $this->deleted += count($this->getSet($key));

        parent::deleteBySet($key, $prefix);
    }
}

$engine = new DemoSweepRedisEngine([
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
    $engine->clean('/bitrix/cache', '/demo_api');

    $engine->delayedDelete();

    echo $engine->deleted;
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

Код выведет `2`.

После вызова [clean](clean.md) файлы уже недоступны для чтения, а метод `delayedDelete` удалил их ключи из хранилища.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create). Что остается в хранилище после `delayedDelete` и почему пример удаляет ключи командой `SCAN` — в разделе «Особенности» метода [clean](clean.md#features).

## Смотрите также

- [KeyValueEngine::clean](clean.md)
- [KeyValueEngine::addCleanPath](add-clean-path.md)
- [KeyValueEngine::deleteBySet](delete-by-set.md)
- [Application::addBackgroundJob](../../../application/add-background-job.md)
