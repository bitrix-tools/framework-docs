---
title: Записать значение по ключу KeyValueEngine::set
description: Метод KeyValueEngine::set записывает значение в хранилище кеша по ключу со сроком жизни в секундах.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::set` записывает значение в хранилище по ключу. Если ключ уже есть, метод заменяет значение.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function set($key, $ttl, $value);
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ. Метод не добавляет к ключу префикс `sid` — задайте префикс сами |
| ttl\* | `int` | Задает срок жизни в секундах. Значение `0` — ключ хранится без срока |
| value\* | `mixed` | Задает значение. Массивы и объекты механизм сериализует сам |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает результат записи от расширения PHP — `true`, если расширение записало значение, и `false`, если нет.

| Механизм хранения | Как записывает значение |
| --- | --- |
| `CacheEngineRedis` | Если `ttl` больше нуля — командой `SETEX`, иначе командой `SET` без срока. Сигнатура объявляет тип возврата `bool` |
| `CacheEngineMemcache`, `CacheEngineMemcached` | Методом `set` расширения. Срок больше 30 дней (2 592 000 секунд) метод переводит в метку времени окончания |
| `CacheEngineApc` | Функцией `apcu_store` |

## Примеры

**Пример.** Код записывает значение на 60 секунд и читает его. В блоке `finally` код удаляет ключ и снимает блокировку конструктора:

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
    var_dump($engine->set('demo_api_rate', 60, 1000));
    var_dump($engine->get('demo_api_rate'));
}
finally
{
    $engine->del('demo_api_rate');
    // Снимает блокировку, которую поставил конструктор
    $engine->delayedDelete();
}
```

Код выведет:

```text
bool(true)
int(1000)
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::get](get.md)
- [KeyValueEngine::setNotExists](set-not-exists.md)
- [KeyValueEngine::del](del.md)
