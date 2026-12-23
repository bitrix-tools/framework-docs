---
title: Получить путь последнего кеша CacheEngineStatInterface::getCachePath
description: Метод CacheEngineStatInterface::getCachePath возвращает путь кеша, который механизм хранения прочитал или записал последним.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineStatInterface::getCachePath` возвращает путь кеша, который механизм прочитал или записал последним. Если включен сбор статистики, класс [Cache](../cache/index.md) вызывает метод после чтения и записи и сохраняет путь в списке операций с кешем.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineStatInterface`:

```php
public function getCachePath();
```

## Возвращаемое значение

Метод возвращает строку. Формат зависит от механизма.

| Класс | Что возвращает метод |
| --- | --- |
| `CacheEngineFiles` | Абсолютный путь к файлу кеша на диске |
| [KeyValueEngine](../cache/key-value-engine/get-cache-path.md) и его наследники | Базовый каталог, каталог кеша и имя файла подряд. Файла с таким путем на диске нет |
| `CacheEngineNone` | Пустую строку |

Если создать объект через `new`, готовые механизмы возвращают пустую строку до первого чтения или записи. Метод [Cache::createCacheEngine](../cache/create-cache-engine.md) может вернуть копию объекта, который уже работал с кешем. Копия сохраняет прежнее значение этого объекта.

## Особенности

Абсолютный путь раскрывает расположение сайта на сервере. Не выводите его посетителям.

## Примеры

**Пример.** Код записывает кеш файловым механизмом и выводит путь без корневого каталога сайта. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineFiles;
use Bitrix\Main\IO\Directory;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineFiles();
$engine->write(['kg', 'm'], '/bitrix/cache/', 'demo_api', '/units.php', 3600);
$path = $engine->getCachePath();

try
{
    echo substr($path, strlen(Loader::getDocumentRoot()));
}
finally
{
    Directory::deleteDirectory(dirname($path));
}
```

Код выведет `/bitrix/cache/demo_api/units.php`.

Если в секции `cache` файла `.settings.php` задан ключ `root_directory`, файлы кеша лежат в другом каталоге и результат отличается.

## Смотрите также

- [CacheEngineStatInterface::getReadBytes](get-read-bytes.md)
- [CacheEngineStatInterface::getWrittenBytes](get-written-bytes.md)
