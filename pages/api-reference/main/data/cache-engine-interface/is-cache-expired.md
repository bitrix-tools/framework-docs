---
title: Проверить, истек ли кеш CacheEngineInterface::isCacheExpired
description: Метод CacheEngineInterface::isCacheExpired проверяет по абсолютному пути, истек ли срок жизни файла кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::isCacheExpired` проверяет, истек ли срок жизни файла кеша. Метод [Cache::isCacheExpired](../cache/is-cache-expired.md) передает путь механизму и возвращает его результат.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineInterface`:

```php
public function isCacheExpired($path);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Задает абсолютный путь к файлу кеша на диске |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если срок жизни кеша истек, и `false`, если нет.

| Класс | Что возвращает метод |
| --- | --- |
| `CacheEngineFiles` | `true`, если файла нет, файл не удалось открыть или срок в начале файла уже прошел. Если метод не нашел в файле срока, он возвращает `false` |
| [KeyValueEngine](../cache/key-value-engine/is-cache-expired.md) и его наследники | Всегда `false`. У таких механизмов нет файлов на диске |
| `CacheEngineNone` | Всегда `true` |

Метод [read](read.md) не вызывает `isCacheExpired` и проверяет срок сам. Если ваш механизм не хранит кеш в файлах, верните постоянное значение.

## Примеры

**Пример.** Код записывает кеш файловым механизмом и проверяет файл, который есть, и файл, которого нет. Метод [getCachePath](../cache-engine-stat-interface/get-cache-path.md) возвращает путь к файлу. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\CacheEngineFiles;
use Bitrix\Main\IO\Directory;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = new CacheEngineFiles();
$engine->write(['kg', 'm'], '/bitrix/cache/', '/demo_api', '/units.php', 3600);
$path = $engine->getCachePath();

try
{
    var_dump($engine->isCacheExpired($path));
    var_dump($engine->isCacheExpired($path . '.missing'));
}
finally
{
    Directory::deleteDirectory(dirname($path));
}
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [CacheEngineInterface::read](read.md)
- [Cache::isCacheExpired](../cache/is-cache-expired.md)
