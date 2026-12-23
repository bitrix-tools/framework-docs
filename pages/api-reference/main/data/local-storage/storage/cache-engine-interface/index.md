---
title: CacheEngineInterface — механизм кеша для локальных хранилищ сессии
description: 'Интерфейс Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface отмечает механизм кеша, в котором ядро может хранить данные локальных хранилищ сессии.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\LocalStorage\Storage`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `CacheEngineInterface` описывает механизм кеша, в котором ядро хранит данные [SessionLocalStorage](../../session-local-storage/index.md). По этому интерфейсу приложение определяет, где держать данные — в кеше или в сессии.

Реализуйте интерфейс в своем механизме кеша, если данные локальных хранилищ сессии должны лежать в нем. Механизмы из раздела [Реализации](#implementations) уже реализуют интерфейс.

{% note warning "" %}

Не путайте этот интерфейс с интерфейсом [Bitrix\Main\Data\CacheEngineInterface](../../../cache-engine-interface/index.md). Второй интерфейс описывает любой механизм кеша и кроме `read` и `write` объявляет методы `isAvailable`, `clean` и `isCacheExpired`. Интерфейсы не наследуют друг друга, но сигнатуры `read` и `write` у них одинаковые.

{% endnote %}

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [read](read.md) | Читает данные в переменную и возвращает признак успеха | |
| [write](write.md) | Записывает данные на заданный срок | |

Класс `Bitrix\Main\Data\LocalStorage\Storage\CacheStorage` вызывает оба метода. Он реализует [StorageInterface](../storage-interface/index.md) и принимает механизм кеша в конструкторе. Менеджер `SessionLocalStorageManager` обращается к `CacheStorage`, когда открывает и сохраняет хранилища.

## Реализации {#implementations}

| Класс | Где хранит данные |
| --- | --- |
| `Bitrix\Main\Data\CacheEngineRedis` | Redis |
| `Bitrix\Main\Data\CacheEngineMemcache` | Memcached через расширение PHP `memcache` |
| `Bitrix\Main\Data\CacheEngineMemcached` | Memcached через расширение PHP `memcached`. Наследует `CacheEngineMemcache` |
| `Bitrix\Main\Data\CacheEngineApc` | APCu |
| `Bitrix\Main\Data\CacheEngineValKeyLight` | Redis. Хранит все файлы одного каталога кеша в одном хеше. Наследует `CacheEngineRedis` |

Все эти классы наследуют [KeyValueEngine](../../../cache/key-value-engine/index.md) и получают от него методы [read](../../../cache/key-value-engine/read.md) и [write](../../../cache/key-value-engine/write.md). Класс `CacheEngineValKeyLight` переопределяет оба метода.

Классы `CPHPCacheRedisCluster`, `CPHPCacheMemcacheCluster` и `Bitrix\Cluster\MemcachedClusterCache` модуля `cluster` тоже реализуют интерфейс, потому что наследуют `CacheEngineRedis`, `CacheEngineMemcache` и `CacheEngineMemcached`.

Файловый механизм `CacheEngineFiles` и механизм без хранения `CacheEngineNone` не реализуют интерфейс. С ними приложение хранит данные в сессии через класс `NativeSessionStorage`.

## Как подключить свой механизм {#custom}

1. Создайте класс, который реализует оба интерфейса — `Bitrix\Main\Data\CacheEngineInterface` и `Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface`. Первый интерфейс нужен всему кешу сайта, второй — локальным хранилищам сессии. Методы `read` и `write` у интерфейсов общие.
2. Укажите класс в ключе `class_name` параметра `type` секции `cache` файла `.settings.php`. Если автозагрузка не находит класс, укажите путь к файлу класса в ключе `required_file`. Подробнее — в разделе [Конфигурация кеша](../../../../../../performance/caching.md#cache-config).

Метод [Cache::createCacheEngine](../../../cache/create-cache-engine.md) создает объект класса и передает в конструктор массив параметров. Затем приложение передает объект в `CacheStorage`. Если класс не реализует `Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface`, данные локальных хранилищ остаются в сессии.

Метод `createCacheEngine` выдает предупреждение PHP и создает `CacheEngineNone`, если не нашел класс или если метод `isAvailable` этого класса вернул `false`. Тогда кеш сайта отключается, а данные локальных хранилищ остаются в сессии.

## Примеры

**Пример.** Класс `DemoMemoryCacheEngine` реализует оба интерфейса и хранит данные в массиве до конца запроса. Код передает механизм в `CacheStorage`, записывает данные и читает их:

```php
<?php
use Bitrix\Main\Data\CacheEngineInterface;
use Bitrix\Main\Data\LocalStorage\Storage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoMemoryCacheEngine implements CacheEngineInterface, Storage\CacheEngineInterface
{
    private array $items = [];

    public function isAvailable()
    {
        return true;
    }

    public function read(&$vars, $baseDir, $initDir, $filename, $ttl)
    {
        $item = $this->items[$baseDir][$initDir][$filename] ?? null;

        if ($item === null || $item['expire'] < time())
        {
            return false;
        }

        $vars = $item['content'];

        return true;
    }

    public function write($vars, $baseDir, $initDir, $filename, $ttl)
    {
        $this->items[$baseDir][$initDir][$filename] = [
            'content' => $vars,
            'expire' => time() + (int)$ttl,
        ];
    }

    public function clean($baseDir, $initDir = false, $filename = false)
    {
        if ($initDir === false)
        {
            unset($this->items[$baseDir]);
        }
        elseif ($filename === false)
        {
            unset($this->items[$baseDir][$initDir]);
        }
        else
        {
            unset($this->items[$baseDir][$initDir][$filename]);
        }
    }

    public function isCacheExpired($path)
    {
        return false;
    }
}

$storage = new Storage\CacheStorage(new DemoMemoryCacheEngine());
$storage->write('demo_api_units', ['code' => 'kg'], 600);

echo $storage->read('demo_api_units', 600)['code'] . "\n";
var_dump($storage->read('demo_api_missing', 600));
```

Код выведет:

```text
kg
NULL
```

Класс из примера показывает только устройство механизма. Он не подходит для кеша сайта, потому что теряет данные в конце запроса.

## Смотрите также

- [StorageInterface](../storage-interface/index.md)
- [KeyValueEngine](../../../cache/key-value-engine/index.md)
- [Cache::createCacheEngine](../../../cache/create-cache-engine.md)
- [Кеширование](../../../../../../performance/caching.md)
