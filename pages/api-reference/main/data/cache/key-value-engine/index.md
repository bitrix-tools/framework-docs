---
title: 'Data\Cache\KeyValueEngine — механизм хранения кеша «ключ — значение»'
description: 'Абстрактный класс Bitrix\Main\Data\Cache\KeyValueEngine — основа механизмов хранения кеша в Redis, Memcached и APCu. Класс раскладывает кеш Cache по ключам хранилища и очищает каталоги кеша сменой версии.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\Cache`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `KeyValueEngine` — основа механизмов хранения кеша, которые держат данные в хранилище «ключ — значение» — Redis, Memcached или APCu. Класс [Cache](../index.md) создает объект механизма по секции `cache` файла `.settings.php`. Код приложения работает с кешем через `Cache`, а не через механизм.

Класс нужен в двух случаях.

1. Нужна атомарная операция в общем хранилище, например блокировка на время пересчета. Метод [Cache::createCacheEngine](../create-cache-engine.md) возвращает механизм сайта. Если объект — наследник `KeyValueEngine`, используйте его методы [setNotExists](set-not-exists.md), [set](set.md), [get](get.md) и [del](del.md). Например, так делают классы модуля `call`.
2. Нужен свой механизм хранения для другого хранилища. Наследник реализует десять абстрактных методов работы с ключами и множествами. Запись, чтение и очистку кеша наследник берет у базового класса. Подробнее — в разделе [Как объявить свой механизм хранения](#extend).

Файловый механизм хранения `CacheEngineFiles` и механизм без хранения `CacheEngineNone` не наследуют `KeyValueEngine`. Они сразу реализуют интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md).

Подробнее о настройке хранилища кеша — в разделе «Конфигурация кеша» статьи [Кеширование](../../../../../performance/caching.md#cache-config).

## Готовые механизмы хранения {#implementations}

Классы находятся в пространстве имен `Bitrix\Main\Data`.

| Класс | Значение `type` в `.settings.php` | Хранилище | Собственные методы |
| --- | --- | --- | --- |
| `CacheEngineRedis` | `redis` | Redis через расширение PHP `redis` | `hget`, `hdel`, `rawCommand` |
| `CacheEngineMemcache` | `memcache` | Memcached через расширение PHP `memcache` | — |
| `CacheEngineMemcached` | `memcached` | Memcached через расширение PHP `memcached`. Класс наследует `CacheEngineMemcache` | — |
| `CacheEngineApc` | `apc` или `apcu` | APCu через расширение PHP `apcu`. В консольных скриптах механизм недоступен | — |
| `CacheEngineValKeyLight` | Только массив с ключом `class_name` | Redis через расширение `redis`. Файлы кеша одного каталога механизм хранит в одном хеше. Класс наследует `CacheEngineRedis` и не использует блокирующий режим | — |

Чтобы подключить механизм, задайте ключ `type` в секции `cache` файла `/bitrix/.settings.php` строкой или массивом с ключом `class_name`:

```php
'cache' => [
    'value' => [
        'type' => [
            'class_name' => '\\Bitrix\\Main\\Data\\CacheEngineRedis',
            'extension' => 'redis',
        ],
        'redis' => [
            'host' => '127.0.0.1',
            'port' => '6379',
        ],
        'sid' => $_SERVER['DOCUMENT_ROOT'] . '#01',
    ],
],
```

Секция с адресом сервера называется так же, как значение `type`. Если `type` — массив, секция называется так же, как значение `extension`. Ключ `servers` секции `cache` добавляет серверы списком. Ключ `sid` задает префикс ключей, которые механизм строит для кеша, по умолчанию — `BX`. К префиксу механизм дописывает `|v1.1`.

## Как создать объект {#create}

Метод [Cache::createCacheEngine](../create-cache-engine.md) создает объект механизма по настройкам сайта. Если механизм недоступен, этот метод заменяет его на `CacheEngineNone`. У конструктора нет своей страницы, потому что код приложения не создает механизм конструктором.

Конструктор публичный, поэтому код может создать свой объект механизма, например с отдельным префиксом ключей. Сигнатура конструктора:

```php
public function __construct(array $options = [])
```

Ключи `options`:

- `type` — имя секции с адресом сервера, например `redis`. По умолчанию — значение `type` из `.settings.php`.
- `servers` — список серверов, каждый сервер — массив с ключами `host`, `port` и `password`. Механизм добавляет эти серверы к серверам из `.settings.php`.
- `sid` — префикс ключей вместо `sid` из `.settings.php`.
- `actual_data` — если равен `false`, механизм включает блокирующий режим.

Конструктор работает при трех условиях:

- В `.settings.php` есть секция `cache` с массивом. Без нее механизм не получает параметров соединения, и конструктор завершается ошибкой `Error`.
- Сервер доступен. Если соединиться не удалось, расширение `redis` выбрасывает `RedisException`. Если расширение не загружено, ядро выбрасывает `Bitrix\Main\NotSupportedException`.
- В процессе еще нет соединения другого механизма.

Класс `KeyValueEngine` хранит соединение и признак соединения в статических свойствах. Эти свойства общие для всех наследников, поэтому новый объект `CacheEngineRedis` ведет себя по-разному в зависимости от хранилища, с которым уже работает сайт:

- Redis — объект получит соединение сайта, и механизм не использует серверы из `options`.
- Memcached — объект получит соединение Memcached. Уже конструктор или первый вызов метода завершится ошибкой, например `TypeError` от метода `Memcached::set`.
- APCu в веб-запросе — у механизма нет соединения, и вызовы завершатся ошибкой `Error`.

Механизм добавляет серверы из `options` к серверу из секции с адресом сервера. Если в секции уже задан сервер Redis, механизм получит два сервера и соединится с ними как с кластером `RedisCluster`.

После соединения конструктор ставит блокировку `<sid>|cacheClean~` на десять секунд. Если блокировку поставил этот процесс, конструктор добавляет метод [delayedDelete](delayed-delete.md) в фоновые задания приложения. Задание удаляет старые ключи очищенных каталогов и снимает блокировку.

Приложение выполняет фоновые задания в эпилоге страницы. Скрипт только с `prolog_before.php` их не выполняет, и блокировка остается в хранилище до конца срока.

Примеры на страницах класса создают свой объект `CacheEngineRedis` с префиксом `demo_api`. Такой объект не затрагивает ключи кеша сайта. Примеры удаляют за собой все свои ключи в блоке `finally`:

- Примеры с отдельными ключами удаляют их методом [del](del.md) и вызывают метод [delayedDelete](delayed-delete.md), чтобы снять блокировку конструктора.
- Примеры, которые записывают кеш или очередь очистки, удаляют все ключи с префиксом `demo_api` командой Redis `SCAN` через метод `rawCommand` класса `CacheEngineRedis`. Почему так — в разделе «Особенности» метода [clean](clean.md#features).

Запускайте примеры на сайте с файловым кешем или кешем в Redis. Замените адрес `127.0.0.1` и порт `6379` адресом своего сервера Redis.

## Как механизм хранит кеш {#storage}

Метод [write](write.md) получает от `Cache` базовый каталог, каталог кеша и имя файла. Из них метод строит ключи хранилища.

- Базовый каталог и каталог кеша получают версии — случайные строки. Механизм хранит версии в отдельных ключах без срока жизни.
- Ключ данных — префикс `sid`, хеш двух версий и имя файла.
- Механизм добавляет ключ данных в множество своего каталога и делит множество на части по хешу имени файла.

Метод [clean](clean.md) удаляет каталог сменой версии. Для этого метод удаляет ключ версии каталога, и при следующей записи механизм создает новую версию. Старые ключи данных остаются в хранилище, а префикс каталога попадает в очередь очистки. Позже метод [delayedDelete](delayed-delete.md) удаляет ключи из очереди по множествам каталога. Так очистка большого каталога не задерживает запрос.

Если в секции `cache` задан ключ `use_lock` со значением `true` или `actual_data` со значением `false`, механизм работает в блокирующем режиме. В этом режиме механизм хранит данные со сроком, умноженным на `ttl_multiplier`, по умолчанию — на 2. После очистки механизм еще `ttlOld` секунд отдает старое значение. Подробнее — в разделе «Блокирующий режим кеширования» статьи [Кеширование](../../../../../performance/caching.md).

## Как объявить свой механизм хранения {#extend}

Наследник реализует абстрактные методы работы с ключами. На этих методах базовый класс строит запись, чтение и очистку кеша.

| Метод | Что делает в наследнике |
| --- | --- |
| [getConnectionName](get-connection-name.md) | Возвращает имя соединения в пуле соединений приложения |
| [getConnectionClass](get-connection-class.md) | Возвращает класс соединения |
| [set](set.md), [get](get.md), [del](del.md) | Записывают, читают и удаляют значение по ключу |
| [setNotExists](set-not-exists.md) | Записывает значение, только если ключа нет. На этом методе механизм строит блокировки |
| [checkInSet](check-in-set.md), [addToSet](add-to-set.md), [getSet](get-set.md), [delFromSet](del-from-set.md), [deleteBySet](delete-by-set.md) | Работают с множеством значений по ключу |

Наследник может переопределить защищенные методы.

| Метод | Назначение |
| --- | --- |
| `connect($config)` | Соединяется с хранилищем через пул соединений приложения по имени из `getConnectionName`. Записывает ресурс соединения в статическое свойство `$engine`, а признак соединения — в `$isConnected`. Например, `CacheEngineApc` не создает соединение и только проверяет, что функция `apcu_fetch` есть и скрипт запущен не из консоли |
| `configure($options = []): array` | Собирает параметры соединения из секции `cache` и аргумента конструктора. Заполняет префикс `sid`, признаки блокирующего режима и полной очистки, множитель срока хранения. Наследники Redis и Memcache дописывают в параметры свои ключи, например `persistent` и `serializer` |
| `lock(string $key = '', int $ttl = 0): bool` | Ставит блокировку методом `setNotExists` на ключ с суффиксом `~`. Возвращает `true`, если блокировку поставил этот процесс |
| `unlock(string $key = ''): void` | Снимает блокировку методом `del` |
| `getPartition($key): string` | Возвращает номер части множества — первые четыре символа хеша `sha1` ключа |
| `getBaseDirKey($baseDir): string` | Возвращает ключ версии базового каталога |
| `getInitDirKey($baseDirVersion, $baseDir, $initDir): string` | Возвращает ключ версии каталога кеша |
| `getKeyPrefix($baseDirVersion, $initDirVersion): string` | Возвращает префикс ключей данных каталога |
| `getBaseDirVersion($baseDir): string` | Возвращает версию базового каталога. Если версии нет, создает ее |
| `getInitDirVersion($baseDir, $initDir = false, bool $create = true): string` | Возвращает версию каталога кеша. Если версии нет и `create` равен `true`, создает ее |
| `chunkCleanPaths(iterable $items): \Generator` | Делит список префиксов очереди очистки на пачки по `CLEAN_PATH_CHUNK` записей |
| `collectCleanPaths(string $baseListKey): \Generator` | Возвращает префиксы всех каталогов базового каталога для очереди очистки |

Защищенные константы `CLEAN_PATH_CHUNK` и `DELETE_BATCH_SIZE` равны `1000`. Они задают размер пачки при записи в очередь очистки и при удалении из нее.

Базовый класс хранит очередь очистки в таблице базы данных через ORM-класс `CacheCleanPathTable`. Чтобы хранить очередь в самом хранилище, переопределите методы [addCleanPath](add-clean-path.md), [addCleanPaths](add-clean-paths.md) и [delayedDelete](delayed-delete.md). Так делает класс `CacheEngineRedis`.

**Пример.** Механизм `DemoArrayCacheEngine` хранит ключи в массиве PHP. Метод `connect` не создает соединение, а только отмечает механизм доступным. Механизм переопределяет методы очереди очистки, чтобы не обращаться к таблице очереди в базе данных. Код записывает кеш через один объект `Cache` и читает его через другой:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Data\Cache\KeyValueEngine;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoArrayCacheEngine extends KeyValueEngine
{
    private static array $storage = [];

    public function getConnectionName(): string
    {
        return '';
    }

    public static function getConnectionClass()
    {
        return self::class;
    }

    protected function connect($config)
    {
        self::$isConnected = true;
    }

    public function set($key, $ttl, $value)
    {
        self::$storage[$key] = $value;

        return true;
    }

    public function get($key)
    {
        return self::$storage[$key] ?? false;
    }

    public function del($key)
    {
        foreach ((array)$key as $item)
        {
            unset(self::$storage[$item]);
        }
    }

    public function setNotExists($key, $ttl, $value)
    {
        if (isset(self::$storage[$key]))
        {
            return false;
        }

        return $this->set($key, $ttl, $value);
    }

    public function checkInSet($key, $value): bool
    {
        return isset(self::$storage[$key][$value]);
    }

    public function addToSet($key, $value)
    {
        self::$storage[$key][$value] = true;
    }

    public function getSet($key): array
    {
        return array_keys(self::$storage[$key] ?? []);
    }

    public function delFromSet($key, $member)
    {
        foreach ((array)$member as $item)
        {
            unset(self::$storage[$key][$item]);
        }
    }

    public function deleteBySet($key, $prefix = '')
    {
        $this->del($this->getSet($key));
        $this->del($key);
    }

    public function addCleanPath(array $data): void
    {
    }

    public function addCleanPaths(iterable $items): void
    {
    }

    public function delayedDelete(): void
    {
    }
}

$cache = new Cache(new DemoArrayCacheEngine(['sid' => 'demo_api']));

if ($cache->startDataCache(3600, 'demo_api_units', '/demo_api'))
{
    $cache->endDataCache(['kg', 'm']);
}

$reader = new Cache(new DemoArrayCacheEngine(['sid' => 'demo_api']));
$reader->initCache(3600, 'demo_api_units', '/demo_api');

echo implode(', ', $reader->getVars());
```

Код выведет `kg, m`.

Второй объект `Cache` прочитал данные, потому что оба механизма работают с одним статическим массивом.

Пример не меняет механизм сайта. При этом метод `connect` ставит признак `$isConnected`, общий для всех наследников `KeyValueEngine`. Поэтому механизм Redis или Memcached, который код создаст после примера в том же процессе, не соединится с сервером. Запускайте пример отдельным скриптом.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getConnectionName](get-connection-name.md) | Возвращает имя соединения механизма | |
| [getConnectionClass](get-connection-class.md) | Возвращает класс соединения механизма | |
| [set](set.md) | Записывает значение по ключу | |
| [get](get.md) | Возвращает значение по ключу | |
| [del](del.md) | Удаляет ключ | |
| [setNotExists](set-not-exists.md) | Записывает значение, если ключа еще нет | |
| [checkInSet](check-in-set.md) | Проверяет, есть ли значение в множестве | |
| [addToSet](add-to-set.md) | Добавляет значение в множество | |
| [getSet](get-set.md) | Возвращает значения множества | |
| [delFromSet](del-from-set.md) | Удаляет значения из множества | |
| [deleteBySet](delete-by-set.md) | Удаляет множество и ключи из него | |
| [getReadBytes](get-read-bytes.md) | Возвращает размер последних прочитанных данных | |
| [getWrittenBytes](get-written-bytes.md) | Возвращает размер последних записанных данных | |
| [getCachePath](get-cache-path.md) | Возвращает путь последнего прочитанного или записанного кеша | |
| [close](close.md) | Закрывает соединение с хранилищем | |
| [isAvailable](is-available.md) | Проверяет, доступно ли хранилище | |
| [isCacheExpired](is-cache-expired.md) | Всегда возвращает `false` | |
| [read](read.md) | Читает кеш по каталогу и имени файла | |
| [write](write.md) | Записывает кеш по каталогу и имени файла | |
| [clean](clean.md) | Удаляет кеш файла, каталога или базового каталога | |
| [addCleanPath](add-clean-path.md) | Добавляет каталог в очередь очистки | |
| [addCleanPaths](add-clean-paths.md) | Добавляет каталоги в очередь очистки списком | |
| [delayedDelete](delayed-delete.md) | Удаляет старые ключи каталогов из очереди очистки | |

## Константы {#constants}

| Константа | Значение | Описание |
| --- | --- | --- |
| `BX_BASE_LIST` | `BL:` | Часть ключа списка каталогов базового каталога. Механизм ведет список, если в секции `cache` ключ `full_clean` равен `true` |
| `BX_INIT_DIR_LIST` | `IL:` | Часть ключа множества ключей каталога кеша |

## Примеры {#examples}

**Пример.** Код создает свой объект `CacheEngineRedis`, записывает значение со сроком жизни и читает его. В блоке `finally` код удаляет ключ и снимает блокировку конструктора:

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
    $engine->set('demo_api_units', 60, ['kg', 'm']);

    echo implode(', ', $engine->get('demo_api_units'));
}
finally
{
    $engine->del('demo_api_units');
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет `kg, m`.

## Наследование {#inheritance}

Класс абстрактный и не наследует другие классы. Класс реализует интерфейсы `Bitrix\Main\Data\CacheEngineInterface` и [Bitrix\Main\Data\CacheEngineStatInterface](../../cache-engine-stat-interface/index.md). Первый интерфейс объявляет методы [isAvailable](is-available.md), [clean](clean.md), [read](read.md), [write](write.md) и [isCacheExpired](is-cache-expired.md), второй — методы [getReadBytes](get-read-bytes.md), [getWrittenBytes](get-written-bytes.md) и [getCachePath](get-cache-path.md).

Готовые механизмы `CacheEngineRedis`, `CacheEngineMemcache` и `CacheEngineApc` дополнительно реализуют интерфейс [Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface](../../local-storage/storage/cache-engine-interface/index.md).

## Смотрите также

- [Cache](../index.md)
- [Cache::createCacheEngine](../create-cache-engine.md)
- [Кеширование](../../../../../performance/caching.md)
