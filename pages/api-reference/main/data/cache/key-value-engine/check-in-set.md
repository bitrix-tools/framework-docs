---
title: Проверить, есть ли значение в множестве KeyValueEngine::checkInSet
description: Метод KeyValueEngine::checkInSet проверяет, есть ли значение в множестве, которое хранится по ключу в хранилище кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::checkInSet` проверяет, есть ли значение в множестве по ключу. Множество — список уникальных строк, его наполняет метод [addToSet](add-to-set.md).

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function checkInSet($key, $value): bool;
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ множества |
| value\* | `string` | Задает значение, которое нужно найти |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если значение есть в множестве, и `false`, если значения или множества нет.

| Механизм хранения | Как проверяет значение |
| --- | --- |
| `CacheEngineRedis` | Командой `SISMEMBER` |
| `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | Читает массив по ключу и ищет значение среди ключей массива |

## Примеры

**Пример.** Код добавляет в множество код единицы измерения и проверяет два кода. В блоке `finally` код удаляет множество и снимает блокировку конструктора:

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

try
{
    $engine->addToSet('demo_api_units', 'kg');

    var_dump($engine->checkInSet('demo_api_units', 'kg'));
    var_dump($engine->checkInSet('demo_api_units', 'm'));
}
finally
{
    $engine->del('demo_api_units');
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет:

```text
bool(true)
bool(false)
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::addToSet](add-to-set.md)
- [KeyValueEngine::getSet](get-set.md)
