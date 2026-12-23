---
title: Проверить, есть ли значение ConnectionBasedPersistentStorage::has
description: 'Метод ConnectionBasedPersistentStorage::has проверяет, есть ли в постоянном хранилище значение, срок хранения которого не истек.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::has` проверяет, есть ли значение по ключу. Для этого `has` вызывает метод [get](get.md) и сравнивает результат с `null`, поэтому учитывает срок хранения.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function has(string $key): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ длиной до 255 символов |

## Возвращаемое значение

Метод возвращает `true`, если ключ есть и срок хранения не истек. Иначе метод возвращает `false`.

Для сохраненного значения `null` метод тоже возвращает `true`, потому что хранилище превращает `null` в пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В таблице лежит некорректный JSON. Подробнее — в разделе [Размер значения](set.md#size) |

## Особенности

Метод читает из базы данных само значение. Если значение нужно дальше в коде, сразу вызовите [get](get.md) и сравните результат с `null`. Так код выполнит один запрос вместо двух.

## Примеры

**Пример.** Код сохраняет `false` и `null`, затем проверяет три ключа. Блок `finally` удаляет ключи:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_false', false, 3600);
    $storage->set('demo_api_null', null, 3600);

    var_dump($storage->has('demo_api_false'));
    var_dump($storage->has('demo_api_null'));
    var_dump($storage->has('demo_api_missing'));
}
finally
{
    $storage->deleteMultiple(['demo_api_false', 'demo_api_null']);
}
```

Код выведет:

```text
bool(true)
bool(true)
bool(false)
```

## Смотрите также

- [ConnectionBasedPersistentStorage::get](get.md)
- [ConnectionBasedPersistentStorage::set](set.md)
