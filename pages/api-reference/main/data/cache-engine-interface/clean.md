---
title: Удалить кеш CacheEngineInterface::clean
description: Метод CacheEngineInterface::clean удаляет один файл кеша, каталог кеша или весь базовый каталог.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::clean` удаляет кеш. Аргументы определяют, что удалит метод — один файл, каталог или весь базовый каталог.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineInterface`:

```php
public function clean($baseDir, $initDir = false, $filename = false);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| baseDir\* | `string` | Задает базовый каталог от корня сайта, например `/bitrix/cache/` |
| initDir | `string` или `false` | Задает каталог кеша внутри базового. По умолчанию — `false` |
| filename | `string` или `false` | Задает имя файла кеша со слешем в начале. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Интерфейс не требует возвращать результат. Методы [Cache::clean](../cache/clean.md) и `CPageCache::Clean` возвращают результат механизма. Механизмы `CacheEngineFiles` и [KeyValueEngine](../cache/key-value-engine/clean.md) ничего не возвращают.

## Когда ядро вызывает метод {#calls}

| Вызов | Аргументы | Что удаляет механизм |
| --- | --- | --- |
| [Cache::clean](../cache/clean.md) | `baseDir`, `initDir`, `filename` | Один файл кеша |
| [Cache::cleanDir](../cache/clean-dir.md) с каталогом | `baseDir`, `initDir` | Каталог кеша |
| `Cache::cleanDir` без каталога | `baseDir`, `initDir` со значением `false` | Весь базовый каталог |

Классы [ManagedCache](../managed-cache/index.md) и [TaggedCache](../tagged-cache/index.md) тоже удаляют кеш через методы класса `Cache`.

{% note warning "" %}

Вызов только с `baseDir`, например `/bitrix/cache/`, сбрасывает весь кеш сайта в этом базовом каталоге. После этого страницы строят кеш заново, и нагрузка на сервер растет. Передавайте `initDir`, чтобы удалить только нужный каталог.

{% endnote %}

## Особенности

- Механизм `CacheEngineFiles` удаляет каталог вместе с вложенными каталогами. Для этого он переименовывает каталог, и старый кеш сразу перестает читаться. Сами файлы механизм удаляет позже в фоновой задаче.
- Механизмы [KeyValueEngine](../cache/key-value-engine/clean.md) удаляют только каталог, имя которого совпадает с `initDir`. Кеш вложенных каталогов остается. Чтобы код работал одинаково с любым механизмом, очищайте каждый каталог отдельным вызовом.

## Примеры

**Пример.** Код записывает два файла механизмом хранения сайта, удаляет один из них и проверяет оба. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\Cache;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = Cache::createCacheEngine();

try
{
    $engine->write(['kg'], '/bitrix/cache/', '/demo_api', '/weight.php', 3600);
    $engine->write(['m'], '/bitrix/cache/', '/demo_api', '/length.php', 3600);

    $engine->clean('/bitrix/cache/', '/demo_api', '/weight.php');

    $data = [];
    var_dump($engine->read($data, '/bitrix/cache/', '/demo_api', '/weight.php', 3600));

    $data = [];
    var_dump($engine->read($data, '/bitrix/cache/', '/demo_api', '/length.php', 3600));
}
finally
{
    $engine->clean('/bitrix/cache/', '/demo_api');
}
```

Код выведет:

```text
bool(false)
bool(true)
```

Если сайт работает без кеша, то есть с механизмом `CacheEngineNone`, обе проверки вернут `false`.

## Смотрите также

- [Cache::clean](../cache/clean.md)
- [Cache::cleanDir](../cache/clean-dir.md)
- [Как очистить неуправляемый кеш](../../../../performance/caching.md#clean-cache)
