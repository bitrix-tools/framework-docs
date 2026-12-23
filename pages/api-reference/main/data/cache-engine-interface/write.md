---
title: Записать кеш CacheEngineInterface::write
description: Метод CacheEngineInterface::write записывает кеш в хранилище по базовому каталогу, каталогу и имени файла на заданное время.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::write` записывает кеш в хранилище. Метод [Cache::endDataCache](../cache/end-data-cache.md) вызывает `write`, когда сохраняет данные и HTML-вывод.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\CacheEngineInterface`:

```php
public function write($vars, $baseDir, $initDir, $filename, $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает данные кеша. Класс `Cache` передает массив с ключами `CONTENT` и `VARS`, класс `CPageCache` классического API — строку |
| baseDir\* | `string` | Задает базовый каталог от корня сайта, например `/bitrix/cache/` |
| initDir\* | `string` | Задает каталог кеша внутри базового |
| filename\* | `string` | Задает имя файла кеша со слешем в начале |
| ttl\* | `int` | Задает время жизни кеша в секундах |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает, поэтому класс `Cache` не может проверить, удалась ли запись. Если запись не удалась, следующий вызов [read](read.md) возвращает `false`, и код приложения строит данные заново.

## Что должна сделать реализация {#contract}

- Сохранить данные так, чтобы метод [read](read.md) с теми же `baseDir`, `initDir` и `filename` вернул их без изменений. В массиве `VARS` код приложения может передать вложенные массивы и объекты, поэтому механизму нужна сериализация.
- Заменить прежний кеш с тем же ключом.
- Ограничить срок жизни значением `ttl`. Если хранилище само не удаляет данные по времени, сохранять время записи и проверять срок в методе `read`.
- Связать запись с каталогом `initDir`, чтобы метод [clean](clean.md) мог удалить весь каталог.

Механизм `CacheEngineFiles` сначала пишет данные во временный файл, а затем переименовывает его. Поэтому другой запрос не прочитает кеш, который механизм записал не полностью. Если записать файл целиком не удалось, механизм не создает кеш.

## Примеры

**Пример.** Код дважды записывает кеш с одним ключом механизмом хранения сайта и читает последнее значение. Блок `finally` удаляет каталог примера `demo_api`:

```php
<?php
use Bitrix\Main\Data\Cache;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$engine = Cache::createCacheEngine();

try
{
    $engine->write(['status' => 'draft'], '/bitrix/cache/', '/demo_api', '/status.php', 3600);
    $engine->write(['status' => 'published'], '/bitrix/cache/', '/demo_api', '/status.php', 3600);

    $data = [];

    if ($engine->read($data, '/bitrix/cache/', '/demo_api', '/status.php', 3600))
    {
        echo $data['status'];
    }
}
finally
{
    $engine->clean('/bitrix/cache/', '/demo_api');
}
```

Код выведет `published`.

Если сайт работает без кеша, то есть с механизмом `CacheEngineNone`, код ничего не выведет.

## Смотрите также

- [CacheEngineInterface::read](read.md)
- [Cache::endDataCache](../cache/end-data-cache.md)
