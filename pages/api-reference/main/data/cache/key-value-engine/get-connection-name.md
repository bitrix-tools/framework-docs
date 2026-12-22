---
title: Получить имя соединения KeyValueEngine::getConnectionName
description: Метод KeyValueEngine::getConnectionName возвращает имя, под которым механизм хранения кеша регистрирует соединение в пуле соединений приложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::getConnectionName` возвращает имя соединения механизма хранения. Под этим именем конструктор механизма передает параметры соединения в пул соединений приложения и получает из него соединение.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function getConnectionName(): string;
```

Метод абстрактный, наследник обязан его реализовать.

## Возвращаемое значение

Метод возвращает строку с именем соединения.

| Механизм хранения | Имя соединения |
| --- | --- |
| `CacheEngineRedis`, `CacheEngineValKeyLight` | `cache.redis` |
| `CacheEngineMemcache` | `cache.memcache` |
| `CacheEngineMemcached` | `cache.memcached` |
| `CacheEngineApc` | Пустая строка. Механизм не создает соединение |

## Примеры

**Пример.** Код создает свой объект `CacheEngineRedis`, выводит имя соединения и снимает блокировку конструктора:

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

echo $engine->getConnectionName();

// Снимает блокировку, которую поставил конструктор
$engine->delayedDelete();
```

Код выведет `cache.redis`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::getConnectionClass](get-connection-class.md)
- [Application::getConnectionPool](../../../application/get-connection-pool.md)
