---
title: Получить значение по ключу KeyValueEngine::get
description: Метод KeyValueEngine::get возвращает значение из хранилища кеша по ключу или false, если ключа нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::get` возвращает значение из хранилища по ключу.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function get($key);
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает значение в том виде, в котором его записали, например массив. Если ключа нет или срок жизни истек, метод возвращает `false`.

Метод не отличает записанное значение `false` от отсутствующего ключа. Если в кеше нужно хранить `false`, оберните его в массив.

Готовые механизмы читают значение командой `GET` в Redis, методом `get` расширения в Memcached и функцией `apcu_fetch` в APCu.

## Примеры

**Пример.** Код читает ключ до и после записи. В блоке `finally` код удаляет ключ и снимает блокировку конструктора:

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
    var_dump($engine->get('demo_api_units'));

    $engine->set('demo_api_units', 60, ['kg' => 'Kilogram']);
    var_dump($engine->get('demo_api_units')['kg']);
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
bool(false)
string(8) "Kilogram"
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::set](set.md)
- [KeyValueEngine::del](del.md)
