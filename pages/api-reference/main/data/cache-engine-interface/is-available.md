---
title: Проверить, доступно ли хранилище CacheEngineInterface::isAvailable
description: Метод CacheEngineInterface::isAvailable проверяет, может ли механизм читать и записывать кеш. Если не может, ядро заменяет механизм на CacheEngineNone.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::isAvailable` проверяет, может ли механизм читать и записывать кеш. Метод [Cache::createCacheEngine](../cache/create-cache-engine.md) вызывает `isAvailable` один раз — сразу после создания механизма.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineInterface`:

```php
public function isAvailable();
```

## Возвращаемое значение

Метод возвращает `true`, если хранилище доступно, и `false`, если нет.

Если результат — `false`, метод `createCacheEngine` создает `CacheEngineNone` вместо этого механизма и выдает предупреждение PHP `Cache engine is not available`. Сайт продолжает работать без кеша.

## Реализации

| Класс | Что возвращает метод |
| --- | --- |
| `CacheEngineFiles` | Всегда `true`. Метод не проверяет права на каталог кеша |
| `CacheEngineNone` | Всегда `true` |
| [KeyValueEngine](../cache/key-value-engine/is-available.md) и его наследники | `true`, если механизм соединился с хранилищем |
| `CacheEngineApc` | `true`, если есть функция `apcu_fetch` и скрипт запущен не из консоли |
| `CacheEngineValKeyLight` | `true`, если механизм соединился с хранилищем и соединение использует сериализатор PHP, igbinary или MessagePack |

## Особенности

Класс [Cache](../cache/index.md) не повторяет проверку перед чтением и записью. Если соединение оборвалось позже, методы [read](read.md) и [write](write.md) механизма должны сами обработать обрыв.

## Примеры

**Пример.** Механизм `DemoStorageCacheEngine` работает, только если загружено расширение PHP `demo_api_storage`. Для краткости класс наследует `CacheEngineNone` и переопределяет один метод:

```php
<?php
use Bitrix\Main\Data\CacheEngineNone;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoStorageCacheEngine extends CacheEngineNone
{
    public function isAvailable()
    {
        return extension_loaded('demo_api_storage');
    }
}

var_dump((new DemoStorageCacheEngine())->isAvailable());
```

Код выведет `bool(false)`.

Расширения с таким именем нет, поэтому механизм недоступен.

## Смотрите также

- [Cache::createCacheEngine](../cache/create-cache-engine.md)
- [Как подключить механизм](index.md#settings)
