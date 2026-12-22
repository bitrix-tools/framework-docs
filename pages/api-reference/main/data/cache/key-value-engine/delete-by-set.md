---
title: Удалить множество и его ключи KeyValueEngine::deleteBySet
description: Метод KeyValueEngine::deleteBySet удаляет множество по ключу и все ключи хранилища кеша, которые записаны в нем значениями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `KeyValueEngine::deleteBySet` удаляет множество и ключи, которые записаны в нем значениями. Так метод [delayedDelete](delayed-delete.md) удаляет ключи данных очищенного каталога кеша. Каждый ключ данных записан в множество каталога.

Сигнатура метода в классе `Bitrix\Main\Data\Cache\KeyValueEngine`:

```php
abstract public function deleteBySet($key, $prefix = '');
```

Метод абстрактный, наследник обязан его реализовать.

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ множества |
| prefix | `string` | Задает префикс ключей. Базовый метод [delayedDelete](delayed-delete.md) передает префикс каталога, но готовые механизмы не используют параметр. По умолчанию — пустая строка |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

| Механизм хранения | Как удаляет ключи |
| --- | --- |
| `CacheEngineRedis` | Читает множество командой `SMEMBERS` и удаляет множество и ключи из него командой `UNLINK` |
| `CacheEngineMemcache`, `CacheEngineApc` | Читает массив по ключу, удаляет его и затем каждый ключ из массива |
| `CacheEngineMemcached` | Читает массив по ключу, удаляет его и затем ключи из массива методом `deleteMulti` |

## Особенности

Метод удаляет ключи, имена которых записаны в множестве, без проверки префикса. Записывайте в такое множество только имена своих ключей.

## Примеры

**Пример.** Код записывает два ключа, запоминает их имена в множестве и удаляет все одним вызовом. В блоке `finally` код снимает блокировку конструктора:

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
    foreach (['demo_api_kg' => 'Kilogram', 'demo_api_m' => 'Meter'] as $key => $title)
    {
        $engine->set($key, 60, $title);
        $engine->addToSet('demo_api_unit_keys', $key);
    }

    $engine->deleteBySet('demo_api_unit_keys');

    var_dump($engine->get('demo_api_kg'), $engine->getSet('demo_api_unit_keys'));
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
array(0) {
}
```

Требования к сайту для примера — в разделе [Как создать объект](index.md#create).

## Смотрите также

- [KeyValueEngine::addToSet](add-to-set.md)
- [KeyValueEngine::delFromSet](del-from-set.md)
- [KeyValueEngine::delayedDelete](delayed-delete.md)
