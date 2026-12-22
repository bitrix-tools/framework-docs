---
title: Получить значения множества KeyValueEngine::getSet
description: Метод KeyValueEngine::getSet возвращает массив значений множества, которое хранится по ключу в хранилище кеша.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::getSet` возвращает все значения множества по ключу.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function getSet($key): array;
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ множества |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив значений, ключи — номера от нуля. Если множества нет, метод возвращает пустой массив. Порядок значений метод не задает.

| Механизм хранения | Как читает множество |
| --- | --- |
| `CacheEngineRedis` | Командой `SMEMBERS` |
| `CacheEngineMemcache`, `CacheEngineMemcached`, `CacheEngineApc` | Читает массив по ключу и возвращает его ключи функцией `array_keys`. Значение из цифр, например `'10'`, PHP хранит ключом-числом, поэтому метод вернет `int` |

## Примеры

**Пример.** Код читает множество до и после добавления значения. В блоке `finally` код удаляет множество и снимает блокировку конструктора:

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
    var_dump($engine->getSet('demo_api_units'));

    $engine->addToSet('demo_api_units', 'kg');
    var_dump($engine->getSet('demo_api_units'));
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
array(0) {
}
array(1) {
  [0]=>
  string(2) "kg"
}
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::addToSet](add-to-set.md)
- [KeyValueEngine::delFromSet](del-from-set.md)
