---
title: Проверить, доступно ли хранилище KeyValueEngine::isAvailable
description: Метод KeyValueEngine::isAvailable проверяет, соединился ли механизм хранения кеша с хранилищем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::isAvailable` проверяет, соединился ли механизм с хранилищем. Интерфейс [Bitrix\Main\Data\CacheEngineInterface](../../cache-engine-interface/index.md) объявляет этот метод. Метод [Cache::createCacheEngine](../create-cache-engine.md) вызывает его после создания механизма. Если `isAvailable` вернул `false`, метод `createCacheEngine` заменяет механизм на `CacheEngineNone` и выдает предупреждение `Cache engine is not available`.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
public function isAvailable()
```

## Возвращаемое значение

Метод возвращает `true`, если соединение с хранилищем есть, и `false`, если нет.

| Механизм хранения | Когда возвращает `true` |
| --- | --- |
| `CacheEngineRedis`, `CacheEngineMemcache`, `CacheEngineMemcached` | Соединение из пула соединений приложения установлено |
| `CacheEngineApc` | Функция `apcu_fetch` доступна и скрипт запущен не из консоли |
| `CacheEngineValKeyLight` | Соединение установлено, и механизм поддерживает сериализатор соединения Redis — PHP, `igbinary` или `msgpack`. Сигнатура объявляет тип возврата `bool` |

## Особенности

Класс `KeyValueEngine` хранит признак соединения в статическом свойстве, общем для всех механизмов процесса. Метод [close](close.md) не сбрасывает этот признак.

## Примеры

**Пример.** Код создает свой объект `CacheEngineRedis`, проверяет хранилище и снимает блокировку конструктора:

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

var_dump($engine->isAvailable());

// Снимает блокировку, которую поставил конструктор
$engine->delayedDelete();
```

Код выведет `bool(true)`.

Если сервер Redis не отвечает, конструктор не доходит до проверки — расширение `redis` выбрасывает `RedisException`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::close](close.md)
- [Cache::createCacheEngine](../create-cache-engine.md)
