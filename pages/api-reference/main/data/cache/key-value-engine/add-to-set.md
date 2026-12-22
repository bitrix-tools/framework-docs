---
title: Добавить значение в множество KeyValueEngine::addToSet
description: Метод KeyValueEngine::addToSet добавляет значение в множество по ключу в хранилище кеша. Множество не дублирует повторное значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::addToSet` добавляет значение в множество по ключу. Если множества нет, метод создает его. Если значение уже есть, множество не меняется. Так метод [write](write.md) записывает ключи данных в множество каталога кеша.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function addToSet($key, $value);
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ множества |
| value\* | `string` | Задает значение |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

| Механизм хранения | Как добавляет значение |
| --- | --- |
| `CacheEngineRedis` | Командой `SADD`. Множество хранится без срока жизни |
| `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | Читает массив по ключу, добавляет значение ключом массива и записывает массив обратно без срока жизни |

## Особенности

В Memcached и APCu метод читает и записывает массив двумя операциями. Если два запроса добавляют значения одновременно, одно значение может пропасть. В Redis метод добавляет значение одной операцией — командой `SADD`.

## Примеры

**Пример.** Код добавляет в множество три значения, одно из них дважды, и выводит множество. В блоке `finally` код удаляет множество и снимает блокировку конструктора:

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
    $engine->addToSet('demo_api_units', 'kg');

    $units = $engine->getSet('demo_api_units');
    sort($units);

    echo implode(', ', $units);
}
finally
{
    $engine->del('demo_api_units');
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет `kg, m`.

Код сортирует результат, потому что метод [getSet](get-set.md) не упорядочивает значения.

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::checkInSet](check-in-set.md)
- [KeyValueEngine::getSet](get-set.md)
- [KeyValueEngine::delFromSet](del-from-set.md)
