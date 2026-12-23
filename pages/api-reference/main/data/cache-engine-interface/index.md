---
title: CacheEngineInterface — механизм хранения кеша
description: 'Интерфейс Bitrix\Main\Data\CacheEngineInterface описывает механизм, который хранит кеш класса Cache. Свой механизм подключают в секции cache файла .settings.php.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `CacheEngineInterface` описывает механизм хранения кеша. Класс [Cache](../cache/index.md) определяет, когда читать, записывать и удалять кеш. Механизм выполняет эти операции в хранилище, например в файлах или Redis.

Реализуйте интерфейс, если готовые механизмы не подходят и кеш нужно держать в другом хранилище. Если хранилище работает по принципу «ключ — значение», наследуйте класс [KeyValueEngine](../cache/key-value-engine/index.md). В нем уже есть чтение, запись, очистка каталогов и блокирующий режим.

Код приложения работает с кешем через класс `Cache` и не вызывает методы механизма напрямую.

{% note info "" %}

В пространстве имен `Bitrix\Main\Data\LocalStorage\Storage` есть другой интерфейс с тем же именем — [CacheEngineInterface](../local-storage/storage/cache-engine-interface/index.md). Он объявляет только методы `read` и `write` и относится к данным [SessionLocalStorage](../local-storage/session-local-storage/index.md). Подробнее — в разделе [Как написать свой механизм](#extend).

{% endnote %}

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [isAvailable](is-available.md) | Проверяет, доступно ли хранилище | |
| [read](read.md) | Читает кеш и проверяет срок жизни | |
| [write](write.md) | Записывает кеш | |
| [clean](clean.md) | Удаляет файл кеша, каталог или весь базовый каталог | |
| [isCacheExpired](is-cache-expired.md) | Проверяет, истек ли кеш по пути к файлу | |

## Готовые механизмы {#implementations}

Классы без ссылок находятся в пространстве имен `Bitrix\Main\Data`, если в таблице не указано другое.

| Класс | Значение `type` | Где хранит кеш |
| --- | --- | --- |
| `CacheEngineFiles` | `files` или не задано | В файлах на диске |
| `CacheEngineRedis` | `redis` | В Redis через расширение PHP `redis` |
| `CacheEngineMemcache` | `memcache` | В Memcached через расширение PHP `memcache` |
| `CacheEngineMemcached` | `memcached` | В Memcached через расширение PHP `memcached` |
| `CacheEngineApc` | `apc` или `apcu` | В памяти APCu через расширение PHP `apcu`. В консольных скриптах механизм недоступен |
| `CacheEngineValKeyLight` | Только массив с ключом `class_name` | В Redis через расширение PHP `redis`. Файлы кеша одного каталога механизм хранит в одном хеше |
| `CacheEngineNone` | Любая другая строка, например `none` | Не хранит кеш. Ядро включает этот механизм и вместо недоступного |
| [KeyValueEngine](../cache/key-value-engine/index.md) | — | Абстрактная основа механизмов Redis, Memcached и APCu |
| `CPHPCacheRedisCluster`, `CPHPCacheMemcacheCluster` | Только массив с ключом `class_name` | На серверах Redis или Memcached веб-кластера. Модуль `cluster` объявляет эти классы в глобальном пространстве имен |
| `Bitrix\Cluster\MemcachedClusterCache` | Только массив с ключом `class_name` | На серверах Memcached веб-кластера через расширение PHP `memcached`. Модуль `cluster` объявляет этот класс |

## Как написать свой механизм {#extend}

1. Реализуйте в классе пять методов интерфейса.
2. Объявите конструктор с одним необязательным параметром-массивом или не объявляйте конструктор. Метод [Cache::createCacheEngine](../cache/create-cache-engine.md) передает в конструктор массив параметров, например `['actual_data' => false]` для кеша компонентов.
3. Храните соединение и общее состояние так, чтобы копии объекта работали с одним хранилищем. При повторном вызове с теми же параметрами `createCacheEngine` возвращает не сам объект, а его копию — `clone`.
4. Не вызывайте в механизме класс `Cache` и события. Ядро читает обработчики событий из кеша, поэтому такой вызов снова обратится к механизму.
5. Чтобы кеш попал в статистику, дополнительно реализуйте интерфейс [CacheEngineStatInterface](../cache-engine-stat-interface/index.md).

Если механизм реализует и интерфейс `Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface`, ядро хранит в нем данные [SessionLocalStorage](../local-storage/session-local-storage/index.md). Без этого интерфейса ядро хранит их в сессии. Методы `read` и `write` в обоих интерфейсах совпадают, поэтому достаточно указать второй интерфейс в объявлении класса.

### Как подключить механизм {#settings}

Задайте ключ `type` секции `cache` файла `/bitrix/.settings.php` массивом:

```php
'cache' => [
    'value' => [
        'type' => [
            'class_name' => '\\Vendor\\Demo\\MemoryCacheEngine',
            'extension' => 'demo_extension',
            'required_file' => 'php_interface/lib/memorycacheengine.php',
        ],
    ],
],
```

- `class_name` — обязательное полное имя класса.
- `extension` — имя расширения PHP. Если расширение не загружено, ядро не создает механизм.
- `required_file` — путь к файлу класса от каталога `/local/` или `/bitrix/`. Ядро сначала ищет файл в `/local/`. Если файла нет, ядро не учитывает ключ и проверяет, доступен ли класс.
- `required_remote_file` — путь к файлу класса, который ядро передает в `require_once` без изменений. Указывайте абсолютный путь. Если файла нет, PHP остановит работу сайта с ошибкой.

{% note warning "" %}

Задайте `required_file` или `required_remote_file`, даже если ваш модуль или файл `init.php` регистрирует класс. Ядро обращается к кешу раньше, чем подключает `init.php` и модули, поэтому без пути к файлу не найдет класс.

{% endnote %}

Сайт работает с механизмом `CacheEngineNone`, то есть без кеша, в трех случаях:

- расширение не загружено,
- ядро не нашло класс,
- метод [isAvailable](is-available.md) вернул `false`.

Если ядро не создало механизм, оно выдает предупреждение PHP `Cache engine is not found`. Если механизм недоступен, ядро выдает предупреждение `Cache engine is not available`.

Подробнее о настройках — в разделе [Конфигурация кеша](../../../../performance/caching.md#cache-config) статьи «Кеширование».

## Примеры

**Пример.** Механизм `DemoMemoryCacheEngine` хранит кеш в памяти до конца работы скрипта. Код не меняет настройки сайта и передает механизм в конструктор `Cache`. Один объект записывает кеш, другой читает его и удаляет каталог:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Data\CacheEngineInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoMemoryCacheEngine implements CacheEngineInterface
{
    // Общий массив для всех объектов механизма
    private static array $items = [];

    public function isAvailable()
    {
        return true;
    }

    public function read(&$vars, $baseDir, $initDir, $filename, $ttl)
    {
        $item = self::$items[$baseDir][(string)$initDir][$filename] ?? null;
        if ($item === null || $item['expires'] < time())
        {
            return false;
        }

        $vars = $item['vars'];

        return true;
    }

    public function write($vars, $baseDir, $initDir, $filename, $ttl)
    {
        self::$items[$baseDir][(string)$initDir][$filename] = [
            'vars' => $vars,
            'expires' => time() + (int)$ttl,
        ];
    }

    public function clean($baseDir, $initDir = false, $filename = false)
    {
        if ((string)$filename !== '')
        {
            unset(self::$items[$baseDir][(string)$initDir][$filename]);
        }
        elseif ((string)$initDir !== '')
        {
            unset(self::$items[$baseDir][$initDir]);
        }
        else
        {
            unset(self::$items[$baseDir]);
        }
    }

    public function isCacheExpired($path)
    {
        return false;
    }
}

$cache = new Cache(new DemoMemoryCacheEngine());

if ($cache->startDataCache(3600, 'demo_api_units', '/demo_api'))
{
    $cache->endDataCache(['kg', 'm']);
}

$reader = new Cache(new DemoMemoryCacheEngine());

if ($reader->initCache(3600, 'demo_api_units', '/demo_api'))
{
    echo implode(', ', $reader->getVars()) . "\n";
}

$reader->cleanDir('/demo_api');
var_dump($reader->initCache(3600, 'demo_api_units', '/demo_api'));
```

Код выведет:

```text
kg, m
bool(false)
```

Второй объект прочитал данные, потому что все объекты механизма работают с одним статическим массивом. После очистки каталога метод `initCache` вернул `false`.

## Смотрите также

- [Cache](../cache/index.md)
- [KeyValueEngine](../cache/key-value-engine/index.md)
- [CacheEngineStatInterface](../cache-engine-stat-interface/index.md)
- [Кеширование](../../../../performance/caching.md)
