---
title: Получить размер записанных данных CacheEngineStatInterface::getWrittenBytes
description: Метод CacheEngineStatInterface::getWrittenBytes возвращает в байтах размер данных, которые механизм хранения кеша записал последними.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineStatInterface::getWrittenBytes` возвращает размер данных последней записи. Если включен сбор статистики, метод [Cache::endDataCache](../cache/end-data-cache.md) вызывает `getWrittenBytes` после записи и добавляет размер к статистике кеша.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineStatInterface`:

```php
public function getWrittenBytes();
```

## Возвращаемое значение

Метод возвращает целое число — размер в байтах. Если создать объект через `new`, готовые механизмы возвращают `0` до первой записи. Метод [Cache::createCacheEngine](../cache/create-cache-engine.md) может вернуть копию объекта, который уже работал с кешем. Копия сохраняет прежнее значение этого объекта.

## Особенности

- Механизм `CacheEngineFiles` возвращает размер файла вместе со служебным заголовком, поэтому число больше размера самих данных.
- Механизмы [KeyValueEngine](../cache/key-value-engine/get-written-bytes.md) возвращают длину строки `serialize` от данных и запоминают ее, только если включен сбор статистики.

## Примеры

**Пример.** Код записывает массив файловым механизмом и сравнивает размер файла с размером сериализованных данных. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineFiles;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = ['kg', 'm'];

$engine = new CacheEngineFiles();
$engine->write($units, '/bitrix/cache/', '/demo_api', '/units.php', 3600);
$path = $engine->getCachePath();

try
{
    echo strlen(serialize($units)) . "\n";
    echo $engine->getWrittenBytes() . "\n";
}
finally
{
    Directory::deleteDirectory(dirname($path));
}
```

Код выведет:

```text
31
174
```

## Смотрите также

- [CacheEngineStatInterface::getReadBytes](get-read-bytes.md)
- [CacheEngineStatInterface::getCachePath](get-cache-path.md)
