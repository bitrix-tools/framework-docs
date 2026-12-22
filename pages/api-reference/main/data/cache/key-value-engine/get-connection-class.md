---
title: Получить класс соединения KeyValueEngine::getConnectionClass
description: Статический метод KeyValueEngine::getConnectionClass возвращает имя класса, который соединяет механизм хранения кеша с хранилищем.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `KeyValueEngine::getConnectionClass` возвращает имя класса соединения механизма хранения. Метод `configure` записывает это имя в ключ `className` параметров соединения, и пул соединений приложения создает объект этого класса.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public static function getConnectionClass();
```

Метод абстрактный, наследник обязан его реализовать.

## Возвращаемое значение

Метод возвращает полное имя класса строкой.

| Механизм хранения | Класс соединения |
| --- | --- |
| `CacheEngineRedis`, `CacheEngineValKeyLight` | `Bitrix\Main\Data\RedisConnection` |
| `CacheEngineMemcache` | `Bitrix\Main\Data\MemcacheConnection` |
| `CacheEngineMemcached` | `Bitrix\Main\Data\MemcachedConnection` |
| `CacheEngineApc` | `Bitrix\Main\Data\CacheEngineApc`. Механизм переопределяет метод `connect` и не создает соединение, поэтому не использует этот класс |

## Примеры

**Пример.** Код выводит класс соединения механизма Redis. Объект механизма для вызова не нужен:

```php
<?php
use Bitrix\Main\Data\CacheEngineRedis;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo CacheEngineRedis::getConnectionClass();
```

Код выведет `Bitrix\Main\Data\RedisConnection`.

## Смотрите также

- [KeyValueEngine::getConnectionName](get-connection-name.md)
- [Application::getConnectionPool](../../../application/get-connection-pool.md)
