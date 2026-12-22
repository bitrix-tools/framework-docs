---
title: Удалить ключ KeyValueEngine::del
description: Метод KeyValueEngine::del удаляет из хранилища кеша один ключ или список ключей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::del` удаляет ключ из хранилища. Готовые механизмы принимают и массив ключей.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function del($key);
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` или `array` | Задает ключ или массив ключей |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает. Если ключа нет, метод не сообщает об этом.

| Механизм хранения | Как удаляет ключ |
| --- | --- |
| `CacheEngineRedis` | Командой `UNLINK` |
| `CacheEngineMemcache` | Методом `delete` расширения, массив — по одному ключу |
| `CacheEngineMemcached` | Методом `deleteMulti` расширения |
| `CacheEngineApc` | Функцией `apcu_delete` |

## Примеры

**Пример.** Код записывает два ключа и удаляет их одним вызовом. В блоке `finally` код снимает блокировку конструктора:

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
    $engine->set('demo_api_kg', 60, 'Kilogram');
    $engine->set('demo_api_m', 60, 'Meter');

    $engine->del(['demo_api_kg', 'demo_api_m']);

    var_dump($engine->get('demo_api_kg'), $engine->get('demo_api_m'));
}
finally
{
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет:

```text
bool(false)
bool(false)
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::set](set.md)
- [KeyValueEngine::deleteBySet](delete-by-set.md)
