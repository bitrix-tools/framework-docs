---
title: Прочитать кеш CacheEngineInterface::read
description: Метод CacheEngineInterface::read читает кеш в переменную по ссылке и возвращает true, если кеш есть и срок жизни не истек.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::read` читает кеш и записывает его в переменную по ссылке. Метод [Cache::initCache](../cache/init-cache.md) вызывает `read`, когда проверяет кеш.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineInterface`:

```php
public function read(&$vars, $baseDir, $initDir, $filename, $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает переменную, в которую метод запишет кеш. Метод получает ее по ссылке |
| baseDir\* | `string` | Задает базовый каталог от корня сайта, например `/bitrix/cache/`. Класс `Cache` передает его со слешем в конце |
| initDir\* | `string` | Задает каталог кеша внутри базового. Если код не передал каталог в `initCache`, класс `Cache` передает `default` |
| filename\* | `string` | Задает имя файла кеша со слешем в начале. Класс `Cache` строит имя методом [getPath](../cache/get-path.md) |
| ttl\* | `int` | Задает время жизни кеша в секундах |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если прочитал кеш и срок его жизни не истек. Иначе метод возвращает `false`, и код приложения строит данные заново.

## Когда ядро вызывает метод {#calls}

Класс `Cache` вызывает `read`, только если время жизни больше нуля и чтение кеша не отключено [сбросом кеша](../cache/should-clear-cache.md) или режимом [forceRewriting](../cache/force-rewriting.md).

Класс `Cache` передает в `vars` массив с ключами `CONTENT` и `VARS`. После чтения в `vars` должен быть такой же массив. Если механизм вернул `true`, но записал в `vars` не массив или в массиве нет одного из ключей, `initCache` возвращает `false`.

Класс `CPageCache` классического API хранит в кеше строку. При первом чтении он передает в `vars` значение `null`.

## Особенности

- Механизм `CacheEngineFiles` выбирает формат файла по типу значения, которое было в `vars` до вызова. Чтобы прочитать массив, передайте массив, хотя бы пустой. Если передать `null`, механизм не распознает файл с массивом и возвращает `false`.
- Файловый механизм сравнивает возраст файла с `ttl` из аргумента `read`. Поэтому кеш, который записали на час, можно прочитать с меньшим временем жизни.
- Механизмы [KeyValueEngine](../cache/key-value-engine/read.md) проверяют срок, который задали при записи. Они используют значение `ttl` из `read` только как срок блокировки.

## Примеры

**Пример.** Код записывает массив механизмом хранения сайта и читает его. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\Cache;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = Cache::createCacheEngine();

try
{
    $engine->write(['kg', 'm'], '/bitrix/cache/', '/demo_api', '/units.php', 3600);

    // Массив нужен файловому механизму, чтобы выбрать формат файла
    $units = [];

    if ($engine->read($units, '/bitrix/cache/', '/demo_api', '/units.php', 3600))
    {
        echo implode(', ', $units);
    }
}
finally
{
    $engine->clean('/bitrix/cache/', '/demo_api');
}
```

Код выведет `kg, m`.

Если сайт работает без кеша, то есть с механизмом `CacheEngineNone`, код ничего не выведет.

## Смотрите также

- [CacheEngineInterface::write](write.md)
- [Cache::initCache](../cache/init-cache.md)
