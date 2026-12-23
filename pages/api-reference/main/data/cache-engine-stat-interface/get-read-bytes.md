---
title: Получить размер прочитанных данных CacheEngineStatInterface::getReadBytes
description: Метод CacheEngineStatInterface::getReadBytes возвращает в байтах размер данных, которые механизм хранения кеша прочитал последними.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineStatInterface::getReadBytes` возвращает размер данных последнего чтения. Если включен сбор статистики, метод [Cache::initCache](../cache/init-cache.md) вызывает `getReadBytes` после успешного чтения и добавляет размер к статистике кеша.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineStatInterface`:

```php
public function getReadBytes();
```

## Возвращаемое значение

Метод возвращает целое число — размер в байтах. Если создать объект через `new`, готовые механизмы возвращают `0` до первого чтения. Метод [Cache::createCacheEngine](../cache/create-cache-engine.md) может вернуть копию объекта, который уже работал с кешем. Копия сохраняет прежнее значение этого объекта.

## Особенности

- Значение относится к одному объекту механизма, а не ко всему запросу. Класс `Bitrix\Main\Diag\CacheTracker` накапливает общий размер.
- Механизм `CacheEngineFiles` возвращает размер файла на диске. Механизм запоминает этот размер, даже если срок жизни кеша истек. Если файла нет, прежнее значение не меняется.
- Механизмы [KeyValueEngine](../cache/key-value-engine/get-read-bytes.md) запоминают размер, только если включен сбор статистики.

## Примеры

**Пример.** Код записывает кеш файловым механизмом, читает его и сравнивает результат метода с размером файла. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineFiles;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineFiles();
echo $engine->getReadBytes() . "\n";

$engine->write(['kg', 'm'], '/bitrix/cache/', '/demo_api', '/units.php', 3600);
$path = $engine->getCachePath();

try
{
    $units = [];
    $engine->read($units, '/bitrix/cache/', '/demo_api', '/units.php', 3600);

    var_dump($engine->getReadBytes() === filesize($path));
}
finally
{
    Directory::deleteDirectory(dirname($path));
}
```

Код выведет:

```text
0
bool(true)
```

## Смотрите также

- [CacheEngineStatInterface::getWrittenBytes](get-written-bytes.md)
- [CacheEngineStatInterface::getCachePath](get-cache-path.md)
