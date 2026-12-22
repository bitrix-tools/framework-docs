---
title: Удалить значения из множества KeyValueEngine::delFromSet
description: Метод KeyValueEngine::delFromSet удаляет одно значение или список значений из множества по ключу в хранилище кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::delFromSet` удаляет значения из множества по ключу. Метод не удаляет ключи, которые записаны в множестве, — это делает метод [deleteBySet](delete-by-set.md).

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function delFromSet($key, $member);
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ множества |
| member\* | `string` или `array` | Задает значение или массив значений, которые нужно удалить |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

| Механизм хранения | Как удаляет значения |
| --- | --- |
| `CacheEngineRedis` | Командой `SREM`. Пустой массив `member` метод не передает в Redis |
| `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | Читает массив по ключу, удаляет значения и записывает массив обратно. Если множество стало пустым, метод удаляет ключ |

## Примеры

**Пример.** Код добавляет в множество три значения и удаляет два из них. В блоке `finally` код удаляет множество и снимает блокировку конструктора:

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
    $engine->addToSet('demo_api_units', 'm');
    $engine->addToSet('demo_api_units', 'l');

    $engine->delFromSet('demo_api_units', ['kg', 'l']);

    echo implode(', ', $engine->getSet('demo_api_units'));
}
finally
{
    $engine->del('demo_api_units');
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет `m`.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::addToSet](add-to-set.md)
- [KeyValueEngine::deleteBySet](delete-by-set.md)
